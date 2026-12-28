[仕様トップ](../index.md) > [sequencer](./index.md) > SongBuilder ｜ [この型のコード例一覧へ](../../examples/sequencer/SongBuilder.md)

# SongBuilder / TrackBuilder

MML 文字列を介さず、Rust コードから型安全かつメソッドチェーン形式で [`SongScore`](./SongScore.md) および [`CompiledTrack`](./types/CompiledTrack.md) を構築するビルダ API です。`SongBuilder::compile` を呼ぶと、クォータ検証・全トラック終端 tick 整列・マスターループ開始点整列が自動的に実行されます。

* **再エクスポート：** `dotrs_audio::{SongBuilder, TrackBuilder}` / `dotrs_audio_synth::{SongBuilder, TrackBuilder}`
* **定義元：** `crates/dotrs-audio-synth/src/seq/score.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Debug)]
pub struct SongBuilder { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug)]
pub struct TrackBuilder { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `SongBuilder` / `TrackBuilder` ともに `Clone`, `Debug`
* **追加トレイト：** `SongBuilder` は `Default`（`SongBuilder::new()` を返却）を実装

## 関連する補助型

* [`SongScore`](./SongScore.md) — `compile` の出力型および BPM/PPQN 定数
* [`CompiledTrack`](./types/CompiledTrack.md) — `TrackBuilder::build` の出力型と `TrackTarget`
* [`NotePitch`](./types/NotePitch.md) — `step_note` 系メソッドに渡す音高・トリガ表現
* [`SeqEvent`](./types/SeqEvent.md) — ビルダが内部生成するイベント型
* [`SequencerQuota`](./types/SequencerQuota.md) — `compile` 時に適用する上限設定
* [`MmlParseError`](./types/MmlParseError.md) — `compile` が返す検証エラー型

## `SongBuilder` 公開メソッド

### songbuilder_new

[コード例を見る](../../examples/sequencer/SongBuilder.md#songbuilder_new)

```rust
pub fn new() -> Self
```

既定値（`ppqn = DEFAULT_PPQN (96)`、`initial_bpm = DEFAULT_BPM (120)`、空トラック一覧）で `SongBuilder` を生成します。

### with_ppqn

[コード例を見る](../../examples/sequencer/SongBuilder.md#with_ppqn)

```rust
pub fn with_ppqn(mut self, ppqn: u32) -> Self
```

4 分音符あたりの分解能（PPQN）を設定します。範囲外（`24..=960` 外）は `compile` 時に `MmlErrorKind::InvalidParameter` となります。

### with_initial_bpm

[コード例を見る](../../examples/sequencer/SongBuilder.md#with_initial_bpm)

```rust
pub fn with_initial_bpm(mut self, bpm: u16) -> Self
```

初期テンポ（BPM）を設定します。範囲外（`20..=600` 外）は `compile` 時に `MmlErrorKind::InvalidTempo` となります。

### add_track

[コード例を見る](../../examples/sequencer/SongBuilder.md#add_track)

```rust
pub fn add_track(mut self, track: TrackBuilder) -> Self
```

`TrackBuilder` を `build()` で確定し、トラック一覧へ追加します。

### add_compiled_track

[コード例を見る](../../examples/sequencer/SongBuilder.md#add_compiled_track)

```rust
pub fn add_compiled_track(mut self, track: CompiledTrack) -> Self
```

[`parse_mml_track`](./MmlCompiler.md#parse_mml_track) や `CompiledTrack::from_parts` で作成した既存の `CompiledTrack` をそのまま追加します。

### compile

[コード例を見る](../../examples/sequencer/SongBuilder.md#compile)

```rust
pub fn compile(self, quota: &SequencerQuota) -> Result<SongScore, MmlParseError>
```

PPQN・BPM・トラック数・各トラックイベント数を `quota` で検証し、全トラックの `total_ticks` とマスターループ開始点を整列した [`SongScore`](./SongScore.md) を生成します。

* **エラー条件：**
  * `ppqn` が `24..=960` 外：`InvalidParameter`
  * `initial_bpm` が `20..=600` 外：`InvalidTempo`
  * トラックが空、または全イベント空かつ総 tick `0`：`EmptySource`
  * トラック数またはイベント数がクォータ超過：`TooManyTracks` / `TooManyEvents`

## `TrackBuilder` 公開メソッド

### trackbuilder_new

[コード例を見る](../../examples/sequencer/SongBuilder.md#trackbuilder_new)

```rust
pub fn new(target: TrackTarget) -> Self
```

指定 [`TrackTarget`](./types/CompiledTrack.md) 向けの `TrackBuilder` を生成します。初期カーソルは `0`、初期ベロシティは `12` です。

### tempo_bpm

[コード例を見る](../../examples/sequencer/SongBuilder.md#tempo_bpm)

```rust
pub fn tempo_bpm(mut self, bpm: u16) -> Self
```

現在 tick に曲中テンポ変更（`20..=600` BPM にクランプ）を記録します。

### duty

[コード例を見る](../../examples/sequencer/SongBuilder.md#duty)

```rust
pub fn duty(mut self, duty: u8) -> Self
```

パルス波デューティ比（`0..=3` にクランプ）を記録します。

### volume

[コード例を見る](../../examples/sequencer/SongBuilder.md#volume)

```rust
pub fn volume(mut self, volume: u8) -> Self
```

音量（`0..=15` にクランプ）を記録し、後続の `step_note` / `step_tied_note` の既定ベロシティも更新します。

### synth_waveform

[コード例を見る](../../examples/sequencer/SongBuilder.md#synth_waveform)

```rust
pub fn synth_waveform(mut self, waveform: u8) -> Self
```

汎用シンセ波形（`0..=5` にクランプ）を記録します。

### chiptune_envelope

[コード例を見る](../../examples/sequencer/SongBuilder.md#chiptune_envelope)

```rust
pub fn chiptune_envelope(mut self, constant_volume: bool, period_or_vol: u8) -> Self
```

ハードウェアエンベロープ設定を記録します。`period_or_vol` は `0..=15` にクランプされます。

### synth_adsr

[コード例を見る](../../examples/sequencer/SongBuilder.md#synth_adsr)

```rust
pub fn synth_adsr(
    mut self,
    attack_ms: u16,
    decay_ms: u16,
    sustain_pct: u8,
    release_ms: u16,
) -> Self
```

汎用シンセ ADSR エンベロープ設定を記録します。`sustain_pct` は `0..=100` にクランプされます。

### synth_filter

[コード例を見る](../../examples/sequencer/SongBuilder.md#synth_filter)

```rust
pub fn synth_filter(mut self, mode: u8, cutoff_hz: u16, q_x100: u16) -> Self
```

汎用シンセ Biquad フィルタ設定を記録します。`mode` は `0..=3` にクランプされます。

### pan

[コード例を見る](../../examples/sequencer/SongBuilder.md#pan)

```rust
pub fn pan(mut self, pan: i8) -> Self
```

ステレオパン（`-100..=100` にクランプ）を記録します。

### arpeggio

[コード例を見る](../../examples/sequencer/SongBuilder.md#arpeggio)

```rust
pub fn arpeggio(mut self, semitone_1: i8, semitone_2: i8, step_ticks: u16) -> Self
```

高速アルペジオ設定を記録します。`semitone_1` および `semitone_2` は `-48..=48` にクランプされます。

### vibrato

[コード例を見る](../../examples/sequencer/SongBuilder.md#vibrato)

```rust
pub fn vibrato(mut self, delay_ticks: u16, period_ticks: u16, depth_cents: u16) -> Self
```

ビブラート LFO 設定（開始遅延 tick・周期 tick・深さセント）を記録します。

### detune_cents

[コード例を見る](../../examples/sequencer/SongBuilder.md#detune_cents)

```rust
pub fn detune_cents(mut self, cents: i16) -> Self
```

デチューン（`-200..=200` セントにクランプ）を記録します。

### pitch_slide

[コード例を見る](../../examples/sequencer/SongBuilder.md#pitch_slide)

```rust
pub fn pitch_slide(mut self, cents_per_tick: i16) -> Self
```

1 tick あたりのピッチスライド量（`-200..=200` セントにクランプ）を記録します。

### noise_short_mode

[コード例を見る](../../examples/sequencer/SongBuilder.md#noise_short_mode)

```rust
pub fn noise_short_mode(mut self, short_mode: bool) -> Self
```

ノイズチャンネルの短周期モード切替を記録します。

### mark_loop_point

[コード例を見る](../../examples/sequencer/SongBuilder.md#mark_loop_point)

```rust
pub fn mark_loop_point(mut self) -> Self
```

現在カーソル位置をこのトラックのマスターループ開始 tick として設定します。

### note_off

[コード例を見る](../../examples/sequencer/SongBuilder.md#note_off)

```rust
pub fn note_off(mut self) -> Self
```

保留中のタイ連結を解除し、明示的な `SeqEvent::NoteOff` を現在位置に記録します。

### step_note

[コード例を見る](../../examples/sequencer/SongBuilder.md#step_note)

```rust
pub fn step_note(self, pitch: NotePitch, step_ticks: u64, gate_ticks: u64) -> Self
```

現在のベロシティでノートを追加し、`step_ticks` 分カーソルを進めます（内部で `step_note_vel` を呼び出します）。

### step_note_vel

[コード例を見る](../../examples/sequencer/SongBuilder.md#step_note_vel)

```rust
pub fn step_note_vel(
    mut self,
    pitch: NotePitch,
    step_ticks: u64,
    gate_ticks: u64,
    velocity: u8,
) -> Self
```

ベロシティ（`0..=15` クランプ）指定付きでノートを追加し、`step_ticks` 分カーソルを進めます。実効ゲート長は `gate_ticks.min(step_ticks).max(1)` です。直前が `step_tied_note` の場合、同音ならゲート長を延長し、異音なら `legato: true` で連結します。

### step_tied_note

[コード例を見る](../../examples/sequencer/SongBuilder.md#step_tied_note)

```rust
pub fn step_tied_note(mut self, pitch: NotePitch, step_ticks: u64) -> Self
```

100% ゲートで次ノートへ連結するタイ／スラー付きノートを追加し、`step_ticks` 分カーソルを進めます。直前も同音のタイノートだった場合は 1 つの `NoteOn` のゲート長へ統合されます。

### step_rest

[コード例を見る](../../examples/sequencer/SongBuilder.md#step_rest)

```rust
pub fn step_rest(mut self, step_ticks: u64) -> Self
```

保留中のタイ連結を解除し、`step_ticks` 分カーソルを進めます。

### build

[コード例を見る](../../examples/sequencer/SongBuilder.md#build)

```rust
pub fn build(self) -> CompiledTrack
```

構築したイベント列・カーソル位置（`total_ticks`）・ループ開始点を [`CompiledTrack`](./types/CompiledTrack.md) として確定します。
