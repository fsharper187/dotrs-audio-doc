[仕様トップ](../index.md) > [synth](./index.md) > SynthOscillator ｜ [この型のコード例一覧へ](../../examples/synth/SynthOscillator.md)

# SynthOscillator

6 種波形（[`SynthWaveform`](./types/SynthWaveform.md)）、連続可変デューティ比 PWM（`[0.01, 0.99]`）、PolyBLEP バンド制限、決定論 SplitMix64 ホワイトノイズ、および Paul Kellet 7 段 IIR ピンクノイズ（出力ゲイン `0.18`）を内蔵したオシレータです。

* **再公開パス：** `dotrs_audio::SynthOscillator` / `dotrs_audio::synth::SynthOscillator` / `dotrs_audio_synth::SynthOscillator`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・内部仕様

```rust
#[derive(Clone, Copy, Debug)]
pub struct SynthOscillator { /* 内部フィールド非公開 */ }
```

* 既定値：`SynthWaveform::Sine`、デューティ比 `0.5`、[`WaveformQuality::PolyBlep`](./types/ChipEnvelopeAndSweep.md)、周波数 `440.0` Hz、既定ノイズシード `0x9E37_79B9_7F4A_7C15`。
* 周波数クランプ範囲：`[0.0, 0.495 * sample_rate]` Hz。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | サンプルレートを指定して構築 | [例](../../examples/synth/SynthOscillator.md#new) |
| `with_waveform` | `Self` | 波形を指定して返却（ビルダー） | [例](../../examples/synth/SynthOscillator.md#with_waveform) |
| `set_waveform` | `()` | 波形を設定 | [例](../../examples/synth/SynthOscillator.md#set_waveform) |
| `waveform` | `SynthWaveform` | 現在の波形を取得 | [例](../../examples/synth/SynthOscillator.md#waveform) |
| `with_duty` | `Self` | デューティ比を指定して返却（ビルダー） | [例](../../examples/synth/SynthOscillator.md#with_duty) |
| `set_duty` | `()` | デューティ比を設定 | [例](../../examples/synth/SynthOscillator.md#set_duty) |
| `duty` | `f32` | 現在のデューティ比を取得 | [例](../../examples/synth/SynthOscillator.md#duty) |
| `with_quality` | `Self` | 波形品質を指定して返却（ビルダー） | [例](../../examples/synth/SynthOscillator.md#with_quality) |
| `set_quality` | `()` | 波形品質を設定 | [例](../../examples/synth/SynthOscillator.md#set_quality) |
| `quality` | `WaveformQuality` | 現在の波形品質を取得 | [例](../../examples/synth/SynthOscillator.md#quality) |
| `with_noise_seed` | `Self` | ノイズシードを指定して返却（ビルダー） | [例](../../examples/synth/SynthOscillator.md#with_noise_seed) |
| `reseed_noise` | `()` | PRNG とピンクノイズ状態を同時初期化 | [例](../../examples/synth/SynthOscillator.md#reseed_noise) |
| `noise_seed` | `u64` | 現在のノイズシードを取得 | [例](../../examples/synth/SynthOscillator.md#noise_seed) |
| `set_sample_rate` | `()` | サンプルレートを変更 | [例](../../examples/synth/SynthOscillator.md#set_sample_rate) |
| `sample_rate` | `u32` | サンプルレート（Hz）を取得 | [例](../../examples/synth/SynthOscillator.md#sample_rate) |
| `set_frequency_hz` | `()` | 周波数を設定 | [例](../../examples/synth/SynthOscillator.md#set_frequency_hz) |
| `frequency_hz` | `f32` | 現在の周波数（Hz）を取得 | [例](../../examples/synth/SynthOscillator.md#frequency_hz) |
| `reset_phase` | `()` | 位相を厳密な `+0.0` へリセット | [例](../../examples/synth/SynthOscillator.md#reset_phase) |
| `next_sample` | `f32` | 次の 1 サンプルを生成 | [例](../../examples/synth/SynthOscillator.md#next_sample) |
| `next_sample_with_pwm` | `f32` | PWM オフセットを適用して次の 1 サンプルを生成 | [例](../../examples/synth/SynthOscillator.md#next_sample_with_pwm) |

## メソッド詳細

### new

```rust
pub fn new(sample_rate: u32) -> Self
```

指定サンプルレートで既定状態のオシレータを構築します。

### with_waveform

```rust
pub fn with_waveform(mut self, waveform: SynthWaveform) -> Self
```

波形（[`SynthWaveform`](./types/SynthWaveform.md)）を設定して `self` を返します。

### set_waveform

```rust
pub fn set_waveform(&mut self, waveform: SynthWaveform)
```

波形を変更します。

### waveform

```rust
pub const fn waveform(&self) -> SynthWaveform
```

現在の波形を返します。

### with_duty

```rust
pub fn with_duty(mut self, duty: f32) -> Self
```

デューティ比を `[0.01, 0.99]` にクランプして設定し `self` を返します。

### set_duty

```rust
pub fn set_duty(&mut self, duty: f32)
```

デューティ比を `[0.01, 0.99]` にクランプして設定します。

### duty

```rust
pub const fn duty(&self) -> f32
```

現在のデューティ比を返します。

### with_quality

```rust
pub fn with_quality(mut self, quality: WaveformQuality) -> Self
```

波形品質（[`WaveformQuality`](./types/ChipEnvelopeAndSweep.md)）を設定して `self` を返します。

### set_quality

```rust
pub fn set_quality(&mut self, quality: WaveformQuality)
```

波形品質を変更します。

### quality

```rust
pub const fn quality(&self) -> WaveformQuality
```

現在の波形品質を返します。

### with_noise_seed

```rust
pub fn with_noise_seed(mut self, seed: u64) -> Self
```

決定論ノイズ生成用シードを設定して `self` を返します。

### reseed_noise

```rust
pub fn reseed_noise(&mut self, seed: u64)
```

SplitMix64 PRNG と Paul Kellet ピンクノイズ内部状態を同時に初期化します。

### noise_seed

```rust
pub const fn noise_seed(&self) -> u64
```

設定中のノイズシード値を返します。

### set_sample_rate

```rust
pub fn set_sample_rate(&mut self, sample_rate: u32)
```

サンプルレートを変更し、周波数クランプ上限を再計算します。

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

現在のサンプルレート（Hz）を返します。

### set_frequency_hz

```rust
pub fn set_frequency_hz(&mut self, freq_hz: f32)
```

発音周波数を `[0.0, 0.495 * sample_rate]` Hz にクランプして設定します。

### frequency_hz

```rust
pub const fn frequency_hz(&self) -> f32
```

現在の発音周波数（Hz）を返します。

### reset_phase

```rust
pub fn reset_phase(&mut self)
```

位相を厳密な `+0.0` へリセットします。

### next_sample

```rust
pub fn next_sample(&mut self) -> f32
```

次の 1 サンプルを生成して返します。

### next_sample_with_pwm

```rust
pub fn next_sample_with_pwm(&mut self, pwm_offset: f32) -> f32
```

現在のデューティ比へ `pwm_offset` を加算し、`[0.01, 0.99]` にクランプした状態で次の 1 サンプルを生成します。

## 関連項目

* [`SynthWaveform`](./types/SynthWaveform.md) / [`WaveformQuality`](./types/ChipEnvelopeAndSweep.md) / [`SynthVoice`](./SynthVoice.md)
