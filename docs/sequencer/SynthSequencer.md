[仕様トップ](../index.md) > [sequencer](./index.md) > SynthSequencer ｜ [この型のコード例一覧へ](../../examples/sequencer/SynthSequencer.md)

# SynthSequencer

最大 `MAX_SYNTH_SEQ_SLOTS`（`8`）スロットの汎用 [`SynthVoice`](../synth/SynthVoice.md) を Q32.32 固定小数点 tick 累積でサンプル精度駆動するマルチトラックシーケンサです。各スロットには定電力パン（`pan = 0` で `FRAC_1_SQRT_2`、`±100` で完全振り切り）と内部ヘッドルーム係数 `0.35` を適用し、`SetSynthWaveform` / `SetSynthAdsr` / `SetSynthFilter` などの汎用シンセ制御イベントをリアルタイム反映します。

* **再エクスポート：** `dotrs_audio::SynthSequencer`, `dotrs_audio::MAX_SYNTH_SEQ_SLOTS` / `dotrs_audio_synth::SynthSequencer`, `dotrs_audio_synth::MAX_SYNTH_SEQ_SLOTS`
* **定義元：** `crates/dotrs-audio-synth/src/seq/synth_seq.rs`（`SynthSequencer`）、`crates/dotrs-audio-synth/src/seq/score.rs`（`MAX_SYNTH_SEQ_SLOTS`）
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> `ChiptunePulse1`〜`ChiptuneDpcm` ターゲットを含むスコアが渡された場合はスロット `0`〜`4` へマッピングされます。`SetChiptuneEnvelope` および `SetNoiseShortMode` は無視されます。波形番号は `0`: Sine、`1`/`2`: VariablePulse（`1` はデューティ `0.5` を設定）、`3`: Triangle、`4`: Saw、`5` 以上: WhiteNoise に変換されます。

## 公開定数

```rust
pub const MAX_SYNTH_SEQ_SLOTS: usize = 8;
```

`SynthSequencer` が同時に保持・駆動する汎用 [`SynthVoice`](../synth/SynthVoice.md) スロット数です。

## 定義とトレイト実装

```rust
pub struct SynthSequencer { /* 内部フィールド非公開 */ }
```

* **実装トレイト：** [`SynthSource`](../synth/types/SynthSource.md)（常時 2 チャンネル・ステレオ）

## 関連する補助型

* [`SongScore`](./SongScore.md) — 駆動対象のコンパイル済みマルチトラック中間表現
* [`SequencerQuota`](./types/SequencerQuota.md) — MML コンパイル時のリソース上限設定
* [`SequencerLoopMode`](./types/SequencerLoopMode.md) — ループ動作モード
* [`SequencerState`](./types/SequencerState.md) — 再生状態
* [`SynthVoice`](../synth/SynthVoice.md) / [`SynthPatch`](../synth/SynthPatch.md) / [`GeneralSynth`](../synth/GeneralSynth.md) — 汎用シンセ音源群
* [`SynthError`](../synth/types/SynthError.md) — 初期化・MML 解析・バッファ整合エラー
* [`AudioMixer`](../mixer/AudioMixer.md) — BGM 統合先

## 公開メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | `SongScore` から構築し 8 スロットの `SynthVoice` を確保 | [例](../../examples/sequencer/SynthSequencer.md#create) |
| `create_from_mml` | `Result<Self, SynthError>` | MML をコンパイルして構築 | [例](../../examples/sequencer/SynthSequencer.md#create_from_mml) |
| `render_mono` | `usize` | モノラル `f32`（`0.5 * (L + R)`）を描画 | [例](../../examples/sequencer/SynthSequencer.md#render_mono) |
| `render_stereo` | `usize` | インターリーブ 2ch `f32` を描画しフレーム数を返却 | [例](../../examples/sequencer/SynthSequencer.md#render_stereo) |
| `set_tempo_scale` | `()` | リアルタイムテンポ倍率を設定（`[0.25, 4.0]` クランプ） | [例](../../examples/sequencer/SynthSequencer.md#set_tempo_scale) |
| `tempo_scale` | `f32` | 現在のテンポ倍率を取得 | [例](../../examples/sequencer/SynthSequencer.md#tempo_scale) |
| `base_bpm` | `u16` | 現在の基準 BPM を取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#base_bpm) |
| `effective_bpm` | `f32` | 実効 BPM を取得 | [例](../../examples/sequencer/SynthSequencer.md#effective_bpm) |
| `set_loop_mode` | `()` | ループモードを変更 | [例](../../examples/sequencer/SynthSequencer.md#set_loop_mode) |
| `loop_mode` | `SequencerLoopMode` | 現在のループモードを取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#loop_mode) |
| `set_track_muted` | `()` | 指定トラックのミュート状態を切り替え | [例](../../examples/sequencer/SynthSequencer.md#set_track_muted) |
| `is_track_muted` | `bool` | 指定トラックがミュート中か判定 | [例](../../examples/sequencer/SynthSequencer.md#is_track_muted) |
| `set_master_gain` | `()` | マスターゲインを `clamp_gain_f32` で設定 | [例](../../examples/sequencer/SynthSequencer.md#set_master_gain) |
| `master_gain` | `f32` | 現在のマスターゲインを取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#master_gain) |
| `pause` | `()` | `Playing` から `Paused` へ遷移 | [例](../../examples/sequencer/SynthSequencer.md#pause) |
| `resume` | `()` | `Paused` から `Playing` へ復帰 | [例](../../examples/sequencer/SynthSequencer.md#resume) |
| `stop` | `()` | `Stopped` へ遷移し全ボイスをリセット | [例](../../examples/sequencer/SynthSequencer.md#stop) |
| `restart` | `()` | ループ完了回数と全ボイスをリセットし tick `0` から再生 | [例](../../examples/sequencer/SynthSequencer.md#restart) |
| `seek_to_tick` | `()` | 指定 tick へ移動（非ノート状態イベントを再構築） | [例](../../examples/sequencer/SynthSequencer.md#seek_to_tick) |
| `current_tick` | `u64` | 現在の再生 tick 位置を取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#current_tick) |
| `total_ticks` | `u64` | 総 tick 数を取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#total_ticks) |
| `completed_loops` | `u32` | 累計ループ完了回数を取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#completed_loops) |
| `state` | `SequencerState` | 現在の再生状態を取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#state) |
| `is_finished` | `bool` | `SequencerState::Finished` か判定（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#is_finished) |
| `voice` | `Option<&SynthVoice>` | 指定スロットの `SynthVoice` 不変参照を取得 | [例](../../examples/sequencer/SynthSequencer.md#voice) |
| `voice_mut` | `Option<&mut SynthVoice>` | 指定スロットの `SynthVoice` 可変参照を取得 | [例](../../examples/sequencer/SynthSequencer.md#voice_mut) |
| `score` | `&SongScore` | 保持する `SongScore` の不変参照を取得（`const fn`） | [例](../../examples/sequencer/SynthSequencer.md#score) |

## 公開メソッド

### create

[コード例を見る](../../examples/sequencer/SynthSequencer.md#create)

```rust
pub fn create(
    score: SongScore,
    sample_rate: u32,
    loop_mode: SequencerLoopMode,
) -> Result<Self, SynthError>
```

サンプルレートを `validate_synth_sample_rate` で検証し、`MAX_SYNTH_SEQ_SLOTS`（8）スロット分の [`SynthVoice`](../synth/SynthVoice.md) を確保して構築します。構築時に `Playing` 状態で tick `0` の到達イベントをディスパッチします。

* **エラー条件：** サンプルレートが許容範囲外の場合に `SynthError` を返します。

### create_from_mml

[コード例を見る](../../examples/sequencer/SynthSequencer.md#create_from_mml)

```rust
pub fn create_from_mml(
    mml: &str,
    sample_rate: u32,
    loop_mode: SequencerLoopMode,
    quota: &SequencerQuota,
) -> Result<Self, SynthError>
```

MML 文字列をコンパイルして `SynthSequencer` を構築します。MML 解析エラーは `MmlParseError::to_synth_error` で変換されます。

### render_mono

[コード例を見る](../../examples/sequencer/SynthSequencer.md#render_mono)

```rust
pub fn render_mono(&mut self, out: &mut [f32]) -> usize
```

ステレオ出力を `0.5 * (L + R)` でモノラル合成し、`sanitize_unit_f32` で正規化して `out` へ書き込みます。戻り値は `out.len()` です。

### render_stereo

[コード例を見る](../../examples/sequencer/SynthSequencer.md#render_stereo)

```rust
pub fn render_stereo(&mut self, out_interleaved: &mut [f32]) -> usize
```

インターリーブ 2ch `f32` バッファへステレオ描画し、書き込みフレーム数（`out_interleaved.len() / 2`）を返します。

### set_tempo_scale

[コード例を見る](../../examples/sequencer/SynthSequencer.md#set_tempo_scale)

```rust
pub fn set_tempo_scale(&mut self, scale: f32)
```

リアルタイムテンポ倍率を `[0.25, 4.0]` にクランプし、Q16.16 固定小数点値で適用します（音高不変）。非有限または `0.0` 以下は `1.0` になります。

### tempo_scale

[コード例を見る](../../examples/sequencer/SynthSequencer.md#tempo_scale)

```rust
pub fn tempo_scale(&self) -> f32
```

現在のテンポ倍率を返します。

### base_bpm

[コード例を見る](../../examples/sequencer/SynthSequencer.md#base_bpm)

```rust
pub const fn base_bpm(&self) -> u16
```

現在の基準 BPM を返します。

### effective_bpm

[コード例を見る](../../examples/sequencer/SynthSequencer.md#effective_bpm)

```rust
pub fn effective_bpm(&self) -> f32
```

`base_bpm * tempo_scale` による実効 BPM を返します。

### set_loop_mode

[コード例を見る](../../examples/sequencer/SynthSequencer.md#set_loop_mode)

```rust
pub fn set_loop_mode(&mut self, mode: SequencerLoopMode)
```

ループ動作モードを変更します。

### loop_mode

[コード例を見る](../../examples/sequencer/SynthSequencer.md#loop_mode)

```rust
pub const fn loop_mode(&self) -> SequencerLoopMode
```

現在のループ動作モードを返します。

### set_track_muted

[コード例を見る](../../examples/sequencer/SynthSequencer.md#set_track_muted)

```rust
pub fn set_track_muted(&mut self, track_index: usize, muted: bool)
```

指定トラックのミュート状態を切り替えます。ミュート中のトラックも内部の `SynthVoice` は進行しますが、ミックス出力への加算が抑止されます。範囲外のインデックスは無視されます。

### is_track_muted

[コード例を見る](../../examples/sequencer/SynthSequencer.md#is_track_muted)

```rust
pub fn is_track_muted(&self, track_index: usize) -> bool
```

指定トラックがミュート中かどうかを返します（範囲外は `false`）。

### set_master_gain

[コード例を見る](../../examples/sequencer/SynthSequencer.md#set_master_gain)

```rust
pub fn set_master_gain(&mut self, gain: f32)
```

出力段のマスターゲインを `clamp_gain_f32` で正規化して設定します（初期値 `1.0`）。実出力には `SYNTH_HEADROOM`（`0.35`）との積が適用されます。

### master_gain

[コード例を見る](../../examples/sequencer/SynthSequencer.md#master_gain)

```rust
pub const fn master_gain(&self) -> f32
```

現在のマスターゲインを返します。

### pause

[コード例を見る](../../examples/sequencer/SynthSequencer.md#pause)

```rust
pub fn pause(&mut self)
```

`Playing` 状態の場合に `Paused` へ遷移します。

### resume

[コード例を見る](../../examples/sequencer/SynthSequencer.md#resume)

```rust
pub fn resume(&mut self)
```

`Paused` 状態の場合に `Playing` へ復帰します。

### stop

[コード例を見る](../../examples/sequencer/SynthSequencer.md#stop)

```rust
pub fn stop(&mut self)
```

`Stopped` 状態へ遷移し、全 8 スロットの `SynthVoice` を `reset` します。再生位置（`current_tick`）は保持されます。

### restart

[コード例を見る](../../examples/sequencer/SynthSequencer.md#restart)

```rust
pub fn restart(&mut self)
```

累計ループ完了回数を `0` に戻し、全ボイスを `reset` したうえで tick `0` へシークして再生を再開します。

### seek_to_tick

[コード例を見る](../../examples/sequencer/SynthSequencer.md#seek_to_tick)

```rust
pub fn seek_to_tick(&mut self, tick: u64)
```

指定 tick（`total_ticks` にクランプ）へシークし、全ボイスを `note_off` したうえで先頭から `ev.tick < clamped_tick` の非ノート状態イベントを再構築します。ミュート状態と再生状態を保持します。

### current_tick

[コード例を見る](../../examples/sequencer/SynthSequencer.md#current_tick)

```rust
pub const fn current_tick(&self) -> u64
```

現在の再生 tick 位置を返します。

### total_ticks

[コード例を見る](../../examples/sequencer/SynthSequencer.md#total_ticks)

```rust
pub const fn total_ticks(&self) -> u64
```

スコアの総 tick 数を返します。

### completed_loops

[コード例を見る](../../examples/sequencer/SynthSequencer.md#completed_loops)

```rust
pub const fn completed_loops(&self) -> u32
```

累計ループ完了回数を返します。

### state

[コード例を見る](../../examples/sequencer/SynthSequencer.md#state)

```rust
pub const fn state(&self) -> SequencerState
```

現在の再生状態を返します。

### is_finished

[コード例を見る](../../examples/sequencer/SynthSequencer.md#is_finished)

```rust
pub const fn is_finished(&self) -> bool
```

`SequencerState::Finished` かどうかを返します。

### voice

[コード例を見る](../../examples/sequencer/SynthSequencer.md#voice)

```rust
pub fn voice(&self, slot: usize) -> Option<&SynthVoice>
```

指定スロット番号（`0..8`）の [`SynthVoice`](../synth/SynthVoice.md) 不変参照を返します。範囲外は `None` を返します。

### voice_mut

[コード例を見る](../../examples/sequencer/SynthSequencer.md#voice_mut)

```rust
pub fn voice_mut(&mut self, slot: usize) -> Option<&mut SynthVoice>
```

指定スロット番号（`0..8`）の [`SynthVoice`](../synth/SynthVoice.md) 可変参照を返します。範囲外は `None` を返します。

### score

[コード例を見る](../../examples/sequencer/SynthSequencer.md#score)

```rust
pub const fn score(&self) -> &SongScore
```

保持する [`SongScore`](./SongScore.md) の不変参照を返します。

## `SynthSource` トレイト実装

### sample_rate

[コード例を見る](../../examples/sequencer/SynthSequencer.md#sample_rate)

```rust
fn sample_rate(&self) -> u32
```

出力サンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/sequencer/SynthSequencer.md#channels)

```rust
fn channels(&self) -> u16
```

常に `2`（ステレオ）を返します。

### render_frames_f32

[コード例を見る](../../examples/sequencer/SynthSequencer.md#render_frames_f32)

```rust
fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>
```

インターリーブ 2ch `f32` バッファへ描画します。奇数長は `SynthErrorKind::BufferAlignment` を返します。

### render_frames_i16

[コード例を見る](../../examples/sequencer/SynthSequencer.md#render_frames_i16)

```rust
fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>
```

`f32_to_i16_deterministic` で決定論変換したインターリーブ 2ch `i16` バッファへ描画します。奇数長は `SynthErrorKind::BufferAlignment` を返します。
