[仕様トップ](../index.md) > [synth](./index.md) > SynthVoice ｜ [この型のコード例一覧へ](../../examples/synth/SynthVoice.md)

# SynthVoice

[`SynthOscillator`](./SynthOscillator.md)、[`AdsrEnvelope`](./AdsrEnvelope.md)、[`PitchEnvelope`](./types/LfoAndPitchEnvTypes.md)、4 系統 [`Lfo`](./Lfo.md)（Vibrato / Tremolo / PWM / Filter）、および [`BiquadFilter`](./BiquadFilter.md) を統合した単一汎用シンセボイスです。

* **再公開パス：** `dotrs_audio::SynthVoice` / `dotrs_audio::synth::SynthVoice` / `dotrs_audio_synth::SynthVoice`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・内部仕様

```rust
pub struct SynthVoice { /* 内部フィールド非公開 */ }
```

* 動的フィルタカットオフ更新は 16 サンプル周期（コントロールレート間引き）で実行し、全サンプルで Biquad フィルタを処理します。
* `next_sample` / `render_mono` はヒープ確保ゼロで動作します。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | サンプルレートを指定して構築 | [例](../../examples/synth/SynthVoice.md#new) |
| `sample_rate` | `u32` | サンプルレート（Hz）を取得 | [例](../../examples/synth/SynthVoice.md#sample_rate) |
| `set_sample_rate` | `()` | サンプルレートを変更 | [例](../../examples/synth/SynthVoice.md#set_sample_rate) |
| `patch` | `&SynthPatch` | 現在のパッチ参照を取得 | [例](../../examples/synth/SynthVoice.md#patch) |
| `configure_patch` | `()` | パッチ設定を適用 | [例](../../examples/synth/SynthVoice.md#configure_patch) |
| `trigger_hz` | `()` | 周波数・ベロシティ指定で発音開始 | [例](../../examples/synth/SynthVoice.md#trigger_hz) |
| `trigger_midi_note` | `()` | MIDI ノート・ベロシティ指定で発音開始 | [例](../../examples/synth/SynthVoice.md#trigger_midi_note) |
| `trigger_oneshot` | `()` | パッチ設定でワンショット発音 | [例](../../examples/synth/SynthVoice.md#trigger_oneshot) |
| `set_pitch_scale` | `()` | ピッチ倍率を設定 | [例](../../examples/synth/SynthVoice.md#set_pitch_scale) |
| `pitch_scale` | `f32` | 現在のピッチ倍率を取得 | [例](../../examples/synth/SynthVoice.md#pitch_scale) |
| `set_pitch_bend_semitones` | `()` | 半音単位のピッチベンドを設定 | [例](../../examples/synth/SynthVoice.md#set_pitch_bend_semitones) |
| `pitch_bend_semitones` | `f32` | 現在のピッチベンド（半音）を取得 | [例](../../examples/synth/SynthVoice.md#pitch_bend_semitones) |
| `set_pitch_wheel` | `()` | 正規化ピッチホイール入力を設定 | [例](../../examples/synth/SynthVoice.md#set_pitch_wheel) |
| `note_off` | `()` | リリースフェーズへ移行 | [例](../../examples/synth/SynthVoice.md#note_off) |
| `reset` | `()` | 内部状態を初期化 | [例](../../examples/synth/SynthVoice.md#reset) |
| `is_active` | `bool` | 発音中か判定 | [例](../../examples/synth/SynthVoice.md#is_active) |
| `current_envelope_level` | `f32` | 現在の ADSR レベルを取得 | [例](../../examples/synth/SynthVoice.md#current_envelope_level) |
| `elapsed_samples` | `u64` | トリガからの経過サンプル数を取得 | [例](../../examples/synth/SynthVoice.md#elapsed_samples) |
| `current_frequency_hz` | `f32` | 現在の基本周波数（Hz）を取得 | [例](../../examples/synth/SynthVoice.md#current_frequency_hz) |
| `next_sample` | `f32` | 次の 1 サンプルを生成 | [例](../../examples/synth/SynthVoice.md#next_sample) |
| `render_mono` | `()` | モノラルバッファへ描画 | [例](../../examples/synth/SynthVoice.md#render_mono) |

## メソッド詳細

### new

```rust
pub fn new(sample_rate: u32) -> Self
```

汎用ボイスを構築します。`sample_rate == 0` の場合は内部で `1` 以上に保護されます。

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

現在のサンプルレート（Hz）を返します。

### set_sample_rate

```rust
pub fn set_sample_rate(&mut self, sample_rate: u32)
```

サンプルレートを変更し、内蔵モジュールへ伝播します。

### patch

```rust
pub const fn patch(&self) -> &SynthPatch
```

現在適用されている [`SynthPatch`](./SynthPatch.md) への不変参照を返します。

### configure_patch

```rust
pub fn configure_patch(&mut self, patch: &SynthPatch)
```

[`SynthPatch`](./SynthPatch.md) をボイス内のオシレータ・ADSR・ピッチエンベロープ・LFO・フィルタへ適用します。

### trigger_hz

```rust
pub fn trigger_hz(&mut self, freq_hz: f32, velocity: f32)
```

指定周波数（Hz）およびベロシティで発音を開始します。

### trigger_midi_note

```rust
pub fn trigger_midi_note(&mut self, midi_note: u8, velocity: f32)
```

MIDI ノート番号（`127` 以下へクランプ）およびベロシティで発音を開始します。

### trigger_oneshot

```rust
pub fn trigger_oneshot(&mut self, patch: &SynthPatch)
```

`pitch_bend_semitones = 0.0`・`pitch_scale = 1.0` に初期化したうえでパッチを適用し、`patch.base_freq_hz()` / velocity `1.0` でワンショット発音します。

### set_pitch_scale

```rust
pub fn set_pitch_scale(&mut self, scale: f32)
```

ピッチ倍率を `[0.03125, 16.0]` にクランプして設定します（非有限値・非正値は `1.0`）。

### pitch_scale

```rust
pub const fn pitch_scale(&self) -> f32
```

現在のピッチ倍率を返します。

### set_pitch_bend_semitones

```rust
pub fn set_pitch_bend_semitones(&mut self, semitones: f32)
```

ピッチベンド量を `[-48.0, 48.0]` 半音にクランプして設定します。

### pitch_bend_semitones

```rust
pub const fn pitch_bend_semitones(&self) -> f32
```

現在のピッチベンド量（半音）を返します。

### set_pitch_wheel

```rust
pub fn set_pitch_wheel(&mut self, bipolar: f32, range_semitones: f32)
```

`bipolar`（`[-1.0, 1.0]` クランプ）と `range_semitones`（`[0.0, 48.0]` クランプ）の積をピッチベンド量として設定します。

### note_off

```rust
pub fn note_off(&mut self)
```

内蔵 ADSR エンベロープをリリースフェーズへ移行します。

### reset

```rust
pub fn reset(&mut self)
```

オシレータ・エンベロープ・LFO・フィルタ状態・経過カウンタを初期化します。

### is_active

```rust
pub const fn is_active(&self) -> bool
```

発音中（ADSR が `Idle` 以外）であれば `true` を返します。

### current_envelope_level

```rust
pub const fn current_envelope_level(&self) -> f32
```

現在の ADSR エンベロープ出力レベルを返します。

### elapsed_samples

```rust
pub const fn elapsed_samples(&self) -> u64
```

直近のトリガからの経過サンプル数を返します。

### current_frequency_hz

```rust
pub const fn current_frequency_hz(&self) -> f32
```

現在の基本発音周波数（Hz）を返します。

### next_sample

```rust
pub fn next_sample(&mut self) -> f32
```

ヒープ確保ゼロで次の 1 サンプル（`[-1.0, 1.0]`）を生成して返します。

### render_mono

```rust
pub fn render_mono(&mut self, out: &mut [f32])
```

ヒープ確保ゼロでモノラルバッファ `out` へサンプル列を描画します。

## 関連項目

* [`GeneralSynth`](./GeneralSynth.md) / [`SynthPatch`](./SynthPatch.md) / [`SynthOscillator`](./SynthOscillator.md) / [`AdsrEnvelope`](./AdsrEnvelope.md) / [`Lfo`](./Lfo.md) / [`BiquadFilter`](./BiquadFilter.md)
