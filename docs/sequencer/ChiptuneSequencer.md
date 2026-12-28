[仕様トップ](../index.md) > [sequencer](./index.md) > ChiptuneSequencer ｜ [この型のコード例一覧へ](../../examples/sequencer/ChiptuneSequencer.md)

# ChiptuneSequencer

レトロゲーム音源風の 5 チャンネル [`ChiptuneSynth`](../synth/ChiptuneSynth.md)（`Pulse1` / `Pulse2` / `Triangle` / `Noise` / `Dpcm`）を Q32.32 固定小数点 tick 累積でサンプル精度駆動するシーケンサです。初期化時にアセットレスの 1-bit DPCM プリセット 4 種（キック・スネア・タム・ハイハット相当、各 128 サンプルを 16 バイトへエンコード）を内部生成し、先頭プリセットを DPCM チャンネルへロードします。

* **再エクスポート：** `dotrs_audio::ChiptuneSequencer` / `dotrs_audio_synth::ChiptuneSequencer`
* **定義元：** `crates/dotrs-audio-synth/src/seq/chiptune_seq.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> `TrackTarget::SynthSlot(slot)` を含むスコアが渡された場合、`sync_mutes` およびパン設定は `slot % 3` で `Pulse1` / `Pulse2` / `Triangle` へ決定論的に割り当てられます。発音・消音・ピッチ更新・エンベロープ適用時は `Pulse1` / `Pulse2`（`slot % 2` 判定、エンベロープは `Pulse1`）へフォールバックします。汎用シンセ制御イベント（`SetSynthWaveform` / `SetSynthAdsr` / `SetSynthFilter`）は無視されます。

## 定義とトレイト実装

```rust
pub struct ChiptuneSequencer { /* 内部フィールド非公開 */ }
```

* **実装トレイト：** [`SynthSource`](../synth/types/SynthSource.md)（常時 2 チャンネル・ステレオ）

## 関連する補助型

* [`SongScore`](./SongScore.md) — 駆動対象のコンパイル済みマルチトラック中間表現
* [`SequencerQuota`](./types/SequencerQuota.md) — MML コンパイル時のリソース上限設定
* [`SequencerLoopMode`](./types/SequencerLoopMode.md) — ループ動作モード（`OneShot` / `LoopCount` / `Infinite`）
* [`SequencerState`](./types/SequencerState.md) — 再生状態（`Playing` / `Paused` / `Stopped` / `Finished`）
* [`ChiptuneSynth`](../synth/ChiptuneSynth.md) / [`ChiptuneChannelMask`](../synth/types/ChiptuneChannelMask.md) — 内蔵音源とダッキングマスク
* [`SynthError`](../synth/types/SynthError.md) — 初期化・MML 解析・バッファ整合エラー
* [`AudioMixer`](../mixer/AudioMixer.md) / [`SfxArchetype`](../synth/types/SfxArchetype.md) — BGM 統合と効果音ダッキング併用先

## 公開メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | `SongScore` から構築し tick `0` の到達イベントを発火 | [例](../../examples/sequencer/ChiptuneSequencer.md#create) |
| `create_from_mml` | `Result<Self, SynthError>` | MML をコンパイルして構築 | [例](../../examples/sequencer/ChiptuneSequencer.md#create_from_mml) |
| `render_mono` | `usize` | モノラル `f32`（`0.5 * (L + R)`）を描画 | [例](../../examples/sequencer/ChiptuneSequencer.md#render_mono) |
| `render_stereo` | `usize` | インターリーブ 2ch `f32` を描画しフレーム数を返却 | [例](../../examples/sequencer/ChiptuneSequencer.md#render_stereo) |
| `set_tempo_scale` | `()` | リアルタイムテンポ倍率を設定（`[0.25, 4.0]` クランプ） | [例](../../examples/sequencer/ChiptuneSequencer.md#set_tempo_scale) |
| `tempo_scale` | `f32` | 現在のテンポ倍率を取得 | [例](../../examples/sequencer/ChiptuneSequencer.md#tempo_scale) |
| `base_bpm` | `u16` | 現在の基準 BPM を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#base_bpm) |
| `effective_bpm` | `f32` | 実効 BPM（`base_bpm * tempo_scale`）を取得 | [例](../../examples/sequencer/ChiptuneSequencer.md#effective_bpm) |
| `set_loop_mode` | `()` | ループモードを変更 | [例](../../examples/sequencer/ChiptuneSequencer.md#set_loop_mode) |
| `loop_mode` | `SequencerLoopMode` | 現在のループモードを取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#loop_mode) |
| `set_track_muted` | `()` | 指定トラックのミュート状態を切り替え | [例](../../examples/sequencer/ChiptuneSequencer.md#set_track_muted) |
| `is_track_muted` | `bool` | 指定トラックがミュート中か判定 | [例](../../examples/sequencer/ChiptuneSequencer.md#is_track_muted) |
| `set_master_gain` | `()` | マスターゲインを `clamp_gain_f32` で設定 | [例](../../examples/sequencer/ChiptuneSequencer.md#set_master_gain) |
| `master_gain` | `f32` | 現在のマスターゲインを取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#master_gain) |
| `set_ducking_mask` | `()` | 効果音ダッキングマスクを設定し内蔵音源へ反映 | [例](../../examples/sequencer/ChiptuneSequencer.md#set_ducking_mask) |
| `ducking_mask` | `ChiptuneChannelMask` | 現在のダッキングマスクを取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#ducking_mask) |
| `pause` | `()` | `Playing` から `Paused` へ遷移 | [例](../../examples/sequencer/ChiptuneSequencer.md#pause) |
| `resume` | `()` | `Paused` から `Playing` へ復帰 | [例](../../examples/sequencer/ChiptuneSequencer.md#resume) |
| `stop` | `()` | `Stopped` へ遷移し全チャンネルを消音 | [例](../../examples/sequencer/ChiptuneSequencer.md#stop) |
| `restart` | `()` | ループ回数とシンセをリセットし tick `0` から再生 | [例](../../examples/sequencer/ChiptuneSequencer.md#restart) |
| `seek_to_tick` | `()` | 指定 tick へ移動（非ノート状態を再構築） | [例](../../examples/sequencer/ChiptuneSequencer.md#seek_to_tick) |
| `current_tick` | `u64` | 現在の再生 tick 位置を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#current_tick) |
| `total_ticks` | `u64` | スコアの総 tick 数を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#total_ticks) |
| `completed_loops` | `u32` | 累計ループ完了回数を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#completed_loops) |
| `state` | `SequencerState` | 現在の再生状態を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#state) |
| `is_finished` | `bool` | `SequencerState::Finished` か判定（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#is_finished) |
| `synth` | `&ChiptuneSynth` | 内蔵 `ChiptuneSynth` の不変参照を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#synth) |
| `synth_mut` | `&mut ChiptuneSynth` | 内蔵 `ChiptuneSynth` の可変参照を取得 | [例](../../examples/sequencer/ChiptuneSequencer.md#synth_mut) |
| `score` | `&SongScore` | 保持する `SongScore` の不変参照を取得（`const fn`） | [例](../../examples/sequencer/ChiptuneSequencer.md#score) |

## 公開メソッド

### create

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#create)

```rust
pub fn create(
    score: SongScore,
    sample_rate: u32,
    loop_mode: SequencerLoopMode,
) -> Result<Self, SynthError>
```

コンパイル済み `SongScore` から `ChiptuneSequencer` を構築し、初期状態 `SequencerState::Playing` で tick `0` の到達イベントを即座にディスパッチします。

* **引数：**
  * `score: SongScore` — 整列済みのマルチトラックスコア
  * `sample_rate: u32` — 出力サンプルレート（Hz）
  * `loop_mode: SequencerLoopMode` — 終端到達時のループ動作
* **戻り値：** 初期化済みの `ChiptuneSequencer`
* **エラー条件：** `ChiptuneSynth::create(sample_rate, 2)` がサンプルレート検証に失敗した場合に [`SynthError`](../synth/types/SynthError.md) を返します。

### create_from_mml

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#create_from_mml)

```rust
pub fn create_from_mml(
    mml: &str,
    sample_rate: u32,
    loop_mode: SequencerLoopMode,
    quota: &SequencerQuota,
) -> Result<Self, SynthError>
```

MML 文字列を [`parse_mml_song`](./MmlCompiler.md#parse_mml_song) でコンパイルし、`create` を呼び出してシーケンサを構築します。

* **引数：**
  * `mml: &str` — MML テキスト
  * `sample_rate: u32` — 出力サンプルレート（Hz）
  * `loop_mode: SequencerLoopMode` — ループ動作モード
  * `quota: &SequencerQuota` — パース時の上限設定
* **戻り値：** 初期化済みの `ChiptuneSequencer`
* **エラー条件：** MML 構文エラー・上限超過エラーは [`MmlParseError::to_synth_error`](./types/MmlParseError.md#to_synth_error) 経由で `SynthError` へ変換されます。サンプルレート不正時も `SynthError` を返します。

### render_mono

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#render_mono)

```rust
pub fn render_mono(&mut self, out: &mut [f32]) -> usize
```

ステレオ生成した左右サンプルを `0.5 * (L + R)` でモノラル化し、`sanitize_unit_f32` で `[-1.0, 1.0]` 正規化したうえで `out` へ書き込みます。

* **引数：** `out: &mut [f32]` — 出力先スライス
* **戻り値：** 書き込んだサンプル数（常に `out.len()`）
* **境界挙動：** 再生状態が `Playing` 以外の場合は無音（`0.0f32`）を出力します。

### render_stereo

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#render_stereo)

```rust
pub fn render_stereo(&mut self, out_interleaved: &mut [f32]) -> usize
```

インターリーブ 2 チャンネル（`L, R, L, R` の順）で `f32` サンプルを描画し、書き込んだフレーム数を返します。

* **引数：** `out_interleaved: &mut [f32]` — インターリーブ 2ch 出力バッファ
* **戻り値：** 書き込んだフレーム数（`out_interleaved.len() / 2`）
* **境界挙動：** バッファ長が奇数の場合、末尾 1 要素は書き込まれません（`chunks_exact_mut(2)` 動作）。厳密な偶数長検査が必要な場合は [`SynthSource::render_frames_f32`](#render_frames_f32) を使用してください。

### set_tempo_scale

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#set_tempo_scale)

```rust
pub fn set_tempo_scale(&mut self, scale: f32)
```

音高を変えずに再生速度を変更するリアルタイムテンポ倍率を設定します。値は `[0.25, 4.0]` にクランプされ、Q16.16 固定小数点整数へ決定論変換されます。

* **引数：** `scale: f32` — テンポ倍率（`NaN` / 無限大 / `0.0` 以下は `1.0` に正規化）

### tempo_scale

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#tempo_scale)

```rust
pub fn tempo_scale(&self) -> f32
```

現在適用されているテンポ倍率（Q16.16 整数からの換算値）を返します。

### base_bpm

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#base_bpm)

```rust
pub const fn base_bpm(&self) -> u16
```

現在の基準 BPM（スコア初期値または曲中 `SetTempoBpm` 適用値）を返します。

### effective_bpm

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#effective_bpm)

```rust
pub fn effective_bpm(&self) -> f32
```

`base_bpm * tempo_scale` による実効 BPM を返します。

### set_loop_mode

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#set_loop_mode)

```rust
pub fn set_loop_mode(&mut self, mode: SequencerLoopMode)
```

スコア終端到達時のループ動作モードを動的に変更します。

### loop_mode

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#loop_mode)

```rust
pub const fn loop_mode(&self) -> SequencerLoopMode
```

現在のループ動作モードを返します。

### set_track_muted

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#set_track_muted)

```rust
pub fn set_track_muted(&mut self, track_index: usize, muted: bool)
```

指定インデックスのトラックのミュート状態を設定します。範囲外の `track_index` は無視されます。ミュート設定は次回描画時の `sync_mutes` で内蔵 `ChiptuneSynth` のチャンネルミュートへ反映されます。

### is_track_muted

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#is_track_muted)

```rust
pub fn is_track_muted(&self, track_index: usize) -> bool
```

指定インデックスのトラックがミュート中かどうかを返します。範囲外は `false` を返します。

### set_master_gain

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#set_master_gain)

```rust
pub fn set_master_gain(&mut self, gain: f32)
```

出力段のマスターゲインを `clamp_gain_f32` で正規化して設定します（初期値 `1.0`）。

### master_gain

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#master_gain)

```rust
pub const fn master_gain(&self) -> f32
```

現在のマスターゲインを返します。

### set_ducking_mask

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#set_ducking_mask)

```rust
pub fn set_ducking_mask(&mut self, mask: ChiptuneChannelMask)
```

効果音再生中に BGM 側チャンネルを一時抑制する [`ChiptuneChannelMask`](../synth/types/ChiptuneChannelMask.md) を設定し、内蔵 `ChiptuneSynth` へ即座に反映します。

### ducking_mask

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#ducking_mask)

```rust
pub const fn ducking_mask(&self) -> ChiptuneChannelMask
```

現在設定されているダッキングマスクを返します。

### pause

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#pause)

```rust
pub fn pause(&mut self)
```

現在の状態が `SequencerState::Playing` の場合のみ `SequencerState::Paused` へ遷移します。

### resume

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#resume)

```rust
pub fn resume(&mut self)
```

現在の状態が `SequencerState::Paused` の場合のみ `SequencerState::Playing` へ復帰します。

### stop

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#stop)

```rust
pub fn stop(&mut self)
```

再生状態を `SequencerState::Stopped` へ遷移させ、内蔵 `ChiptuneSynth` の全チャンネルを消音（`silence_all`）します。現在の tick 位置は保持されます。

### restart

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#restart)

```rust
pub fn restart(&mut self)
```

累計ループ完了回数を `0` に戻し、内蔵 `ChiptuneSynth` を `reset` したうえで tick `0` へシークし、`Playing` 状態で先頭から再生を再開します。

### seek_to_tick

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#seek_to_tick)

```rust
pub fn seek_to_tick(&mut self, tick: u64)
```

指定 tick（スコアの `total_ticks` にクランプ）へシークします。全チャンネルを消音して小数 tick 位相を `0` に戻し、先頭から `ev.tick < clamped_tick` の非ノート状態イベント（テンポ・音量・デューティ・エンベロープ・モジュレーション・ノイズ短周期・パン）を再構築します。各トラックのミュート状態および現在の再生状態（`Playing` なら到達イベントを即発火、`Paused` / `Stopped` / `Finished` ならその状態を維持）を保持します。

### current_tick

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#current_tick)

```rust
pub const fn current_tick(&self) -> u64
```

現在の再生 tick 位置を返します。

### total_ticks

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#total_ticks)

```rust
pub const fn total_ticks(&self) -> u64
```

保持する `SongScore` の総 tick 数を返します。

### completed_loops

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#completed_loops)

```rust
pub const fn completed_loops(&self) -> u32
```

終端到達によって累計で完了したループ回数を返します。

### state

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#state)

```rust
pub const fn state(&self) -> SequencerState
```

現在の再生状態（[`SequencerState`](./types/SequencerState.md)）を返します。

### is_finished

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#is_finished)

```rust
pub const fn is_finished(&self) -> bool
```

現在の状態が `SequencerState::Finished` かどうかを返します。

### synth

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#synth)

```rust
pub const fn synth(&self) -> &ChiptuneSynth
```

内蔵 [`ChiptuneSynth`](../synth/ChiptuneSynth.md) の不変参照を返します。

### synth_mut

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#synth_mut)

```rust
pub fn synth_mut(&mut self) -> &mut ChiptuneSynth
```

内蔵 [`ChiptuneSynth`](../synth/ChiptuneSynth.md) の可変参照を返します。外部から波形・エンベロープ・チャンネル設定やカスタム DPCM サンプルを直接操作できます。

### score

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#score)

```rust
pub const fn score(&self) -> &SongScore
```

保持している [`SongScore`](./SongScore.md) の不変参照を返します。

## `SynthSource` トレイト実装

### sample_rate

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#sample_rate)

```rust
fn sample_rate(&self) -> u32
```

初期化時に指定した出力サンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#channels)

```rust
fn channels(&self) -> u16
```

常に `2`（ステレオ）を返します。

### render_frames_f32

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#render_frames_f32)

```rust
fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>
```

インターリーブ 2ch `f32` バッファへ描画し、書き込みフレーム数を返します。

* **エラー条件：** `out_interleaved.len() % 2 != 0` の場合、`SynthErrorKind::BufferAlignment` を返します。

### render_frames_i16

[コード例を見る](../../examples/sequencer/ChiptuneSequencer.md#render_frames_i16)

```rust
fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>
```

`f32_to_i16_deterministic` で決定論的に変換したインターリーブ 2ch `i16` PCM を描画し、書き込みフレーム数を返します。

* **エラー条件：** `out_interleaved.len() % 2 != 0` の場合、`SynthErrorKind::BufferAlignment` を返します。
