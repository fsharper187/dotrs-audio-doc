[仕様トップ](../index.md) > [synth](./index.md) > SynthPatch ｜ [この型のコード例一覧へ](../../examples/synth/SynthPatch.md)

# SynthPatch

汎用シンセボイスおよび効果音描画で共有する不変パッチ定義構造体です。`Copy` 可能な軽量値型として設計され、ビルダーメソッドの多くは `const fn` でコンパイル時構築できます。

* **再公開パス：** `dotrs_audio::SynthPatch` / `dotrs_audio::synth::SynthPatch` / `dotrs_audio_synth::SynthPatch`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・既定値・クランプ範囲

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct SynthPatch { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`SynthPatch::new()` と同等）
* **既定値：** [`SynthWaveform::Sine`](./types/SynthWaveform.md)、デューティ比 `0.5`、[`WaveformQuality::PolyBlep`](./types/ChipEnvelopeAndSweep.md)、`base_freq_hz = 440.0`、`gain = 0.7`、`AdsrConfig::new()`、`PitchEnvelopeConfig::new()`、`ModulationConfig::new()`、`BiquadConfig::new()`（`Bypass`）、`FilterSweepConfig::new()`、`noise_seed = 0x9E37_79B9_7F4A_7C15`。
* **クランプ範囲：** `pulse_duty` `[0.01, 0.99]`、`base_freq_hz` `[1.0, 24_000.0]`（非正・非有限値は `440.0`）、`gain` `[0.0, 1.0]`。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定値でパッチを構築（`const fn`） | [例](../../examples/synth/SynthPatch.md#new) |
| `with_waveform` | `Self` | 波形を設定 | [例](../../examples/synth/SynthPatch.md#with_waveform) |
| `with_pulse_duty` | `Self` | 矩形波デューティ比を設定 | [例](../../examples/synth/SynthPatch.md#with_pulse_duty) |
| `with_quality` | `Self` | 波形品質モードを設定 | [例](../../examples/synth/SynthPatch.md#with_quality) |
| `with_base_freq_hz` | `Self` | 基本周波数（Hz）を設定 | [例](../../examples/synth/SynthPatch.md#with_base_freq_hz) |
| `with_gain` | `Self` | 出力ゲインを設定 | [例](../../examples/synth/SynthPatch.md#with_gain) |
| `with_adsr` | `Self` | ADSR エンベロープ設定を適用 | [例](../../examples/synth/SynthPatch.md#with_adsr) |
| `with_pitch_envelope` | `Self` | ピッチエンベロープ設定を適用 | [例](../../examples/synth/SynthPatch.md#with_pitch_envelope) |
| `with_modulation` | `Self` | 変調設定を適用 | [例](../../examples/synth/SynthPatch.md#with_modulation) |
| `with_vibrato` | `Self` | ビブラート LFO を簡易設定 | [例](../../examples/synth/SynthPatch.md#with_vibrato) |
| `with_tremolo` | `Self` | トレモロ LFO を簡易設定 | [例](../../examples/synth/SynthPatch.md#with_tremolo) |
| `with_pwm` | `Self` | PWM LFO を簡易設定 | [例](../../examples/synth/SynthPatch.md#with_pwm) |
| `with_filter` | `Self` | モード・カットオフ・Q からフィルタを設定 | [例](../../examples/synth/SynthPatch.md#with_filter) |
| `with_filter_config` | `Self` | `BiquadConfig` を直接設定 | [例](../../examples/synth/SynthPatch.md#with_filter_config) |
| `with_filter_sweep` | `Self` | フィルタスイープ設定を適用 | [例](../../examples/synth/SynthPatch.md#with_filter_sweep) |
| `with_noise_seed` | `Self` | ノイズシードを設定 | [例](../../examples/synth/SynthPatch.md#with_noise_seed) |
| `waveform` | `SynthWaveform` | 波形を取得 | [例](../../examples/synth/SynthPatch.md#waveform) |
| `pulse_duty` | `f32` | 矩形波デューティ比を取得 | [例](../../examples/synth/SynthPatch.md#pulse_duty) |
| `quality` | `WaveformQuality` | 波形品質モードを取得 | [例](../../examples/synth/SynthPatch.md#quality) |
| `base_freq_hz` | `f32` | 基本周波数（Hz）を取得 | [例](../../examples/synth/SynthPatch.md#base_freq_hz) |
| `gain` | `f32` | 出力ゲインを取得 | [例](../../examples/synth/SynthPatch.md#gain) |
| `adsr` | `AdsrConfig` | ADSR 設定を取得 | [例](../../examples/synth/SynthPatch.md#adsr) |
| `pitch_envelope` | `PitchEnvelopeConfig` | ピッチエンベロープ設定を取得 | [例](../../examples/synth/SynthPatch.md#pitch_envelope) |
| `modulation` | `ModulationConfig` | 変調設定を取得 | [例](../../examples/synth/SynthPatch.md#modulation) |
| `filter` | `BiquadConfig` | フィルタ設定を取得 | [例](../../examples/synth/SynthPatch.md#filter) |
| `filter_sweep` | `FilterSweepConfig` | フィルタスイープ設定を取得 | [例](../../examples/synth/SynthPatch.md#filter_sweep) |
| `noise_seed` | `u64` | ノイズシードを取得 | [例](../../examples/synth/SynthPatch.md#noise_seed) |

## メソッド詳細

### new

```rust
pub const fn new() -> Self
```

既定値でパッチを構築します。

### with_waveform

```rust
pub const fn with_waveform(mut self, waveform: SynthWaveform) -> Self
```

[`SynthWaveform`](./types/SynthWaveform.md) を設定します。

### with_pulse_duty

```rust
pub const fn with_pulse_duty(mut self, duty: f32) -> Self
```

矩形波デューティ比を `[0.01, 0.99]` にクランプして設定します。

### with_quality

```rust
pub const fn with_quality(mut self, quality: WaveformQuality) -> Self
```

[`WaveformQuality`](./types/ChipEnvelopeAndSweep.md) を設定します。

### with_base_freq_hz

```rust
pub const fn with_base_freq_hz(mut self, freq_hz: f32) -> Self
```

基本周波数を `[1.0, 24_000.0]` Hz にクランプして設定します（非正・非有限値は `440.0`）。

### with_gain

```rust
pub const fn with_gain(mut self, gain: f32) -> Self
```

出力ゲインを `[0.0, 1.0]` にクランプして設定します。

### with_adsr

```rust
pub const fn with_adsr(mut self, adsr: AdsrConfig) -> Self
```

[`AdsrConfig`](./types/AdsrTypes.md) を設定します。

### with_pitch_envelope

```rust
pub const fn with_pitch_envelope(mut self, pitch_envelope: PitchEnvelopeConfig) -> Self
```

[`PitchEnvelopeConfig`](./types/LfoAndPitchEnvTypes.md) を設定します。

### with_modulation

```rust
pub const fn with_modulation(mut self, modulation: ModulationConfig) -> Self
```

[`ModulationConfig`](./types/PatchTypes.md) を設定します。

### with_vibrato

```rust
pub fn with_vibrato(mut self, rate_hz: f32, depth_semitones: f32) -> Self
```

指定レート・深さ（半音）でビブラート LFO を設定します。

### with_tremolo

```rust
pub const fn with_tremolo(mut self, rate_hz: f32, depth: f32) -> Self
```

指定レート・深さでトレモロ LFO を設定します。

### with_pwm

```rust
pub fn with_pwm(mut self, rate_hz: f32, depth: f32) -> Self
```

指定レート・深さで PWM LFO を設定します。

### with_filter

```rust
pub fn with_filter(mut self, mode: BiquadMode, cutoff_hz: f32, q: f32) -> Self
```

[`BiquadMode`](./types/BiquadTypes.md)・カットオフ周波数・Q 値からフィルタを設定します。

### with_filter_config

```rust
pub const fn with_filter_config(mut self, filter: BiquadConfig) -> Self
```

[`BiquadConfig`](./types/BiquadTypes.md) を直接設定します。

### with_filter_sweep

```rust
pub const fn with_filter_sweep(mut self, filter_sweep: FilterSweepConfig) -> Self
```

[`FilterSweepConfig`](./types/PatchTypes.md) を設定します。

### with_noise_seed

```rust
pub const fn with_noise_seed(mut self, seed: u64) -> Self
```

決定論ノイズ用シードを設定します。

### waveform

```rust
pub const fn waveform(&self) -> SynthWaveform
```

波形を返します。

### pulse_duty

```rust
pub const fn pulse_duty(&self) -> f32
```

矩形波デューティ比を返します。

### quality

```rust
pub const fn quality(&self) -> WaveformQuality
```

波形品質モードを返します。

### base_freq_hz

```rust
pub const fn base_freq_hz(&self) -> f32
```

基本周波数（Hz）を返します。

### gain

```rust
pub const fn gain(&self) -> f32
```

出力ゲインを返します。

### adsr

```rust
pub const fn adsr(&self) -> AdsrConfig
```

[`AdsrConfig`](./types/AdsrTypes.md) を返します。

### pitch_envelope

```rust
pub const fn pitch_envelope(&self) -> PitchEnvelopeConfig
```

[`PitchEnvelopeConfig`](./types/LfoAndPitchEnvTypes.md) を返します。

### modulation

```rust
pub const fn modulation(&self) -> ModulationConfig
```

[`ModulationConfig`](./types/PatchTypes.md) を返します。

### filter

```rust
pub const fn filter(&self) -> BiquadConfig
```

[`BiquadConfig`](./types/BiquadTypes.md) を返します。

### filter_sweep

```rust
pub const fn filter_sweep(&self) -> FilterSweepConfig
```

[`FilterSweepConfig`](./types/PatchTypes.md) を返します。

### noise_seed

```rust
pub const fn noise_seed(&self) -> u64
```

ノイズシードを返します。

## 関連項目

* [`ModulationConfig`・`FilterSweepConfig`](./types/PatchTypes.md) / [`SynthVoice`](./SynthVoice.md) / [`GeneralSynth`](./GeneralSynth.md) / [`SfxGenerator`](./SfxGenerator.md) / [`AudioMixer`](../mixer/AudioMixer.md)
