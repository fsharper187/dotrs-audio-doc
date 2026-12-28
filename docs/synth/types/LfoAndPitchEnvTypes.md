[仕様トップ](../../index.md) > [synth](../index.md) > LfoAndPitchEnvTypes ｜ [この型のコード例一覧へ](../../../examples/synth/types/LfoAndPitchEnvTypes.md)

# LfoAndPitchEnvTypes

[`Lfo`](../Lfo.md) の波形 `LfoWaveform`・設定 `LfoConfig`、およびピッチエンベロープ設定 `PitchEnvelopeConfig`・生成器 `PitchEnvelope` を収録します。

* **収録シンボル：** `LfoConfig`, `LfoWaveform`, `PitchEnvelope`, `PitchEnvelopeConfig`
* **再公開パス：** `dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio_synth::<Sym>`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## LfoWaveform

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum LfoWaveform {
    #[default]
    Sine,
    Triangle,
    SawUp,
    SawDown,
    Square,
}
```

## LfoConfig

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct LfoConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`LfoConfig::new()`）
* **既定値：** `LfoWaveform::Sine` / `rate_hz = 5.0` / `delay_secs = 0.0` / `fade_in_secs = 0.0` / `initial_phase = 0.0`。

### lfoconfig_new

```rust
pub const fn new() -> Self
```

既定値で `LfoConfig` を構築します。

### lfoconfig_with_waveform

```rust
pub const fn with_waveform(mut self, waveform: LfoWaveform) -> Self
```

LFO 波形を設定します。

### lfoconfig_with_rate_hz

```rust
pub const fn with_rate_hz(mut self, rate_hz: f32) -> Self
```

発振レート（Hz）を設定します。

### lfoconfig_with_delay_secs

```rust
pub const fn with_delay_secs(mut self, delay_secs: f32) -> Self
```

開始遅延待機時間（秒）を設定します。

### lfoconfig_with_fade_in_secs

```rust
pub const fn with_fade_in_secs(mut self, fade_in_secs: f32) -> Self
```

フェードイン時間（秒）を設定します。

### lfoconfig_with_initial_phase

```rust
pub fn with_initial_phase(mut self, phase: f32) -> Self
```

初期位相を `[0.0, 1.0)` へラップして設定します。

### lfoconfig_waveform

```rust
pub const fn waveform(&self) -> LfoWaveform
```

波形を返します。

### lfoconfig_rate_hz

```rust
pub const fn rate_hz(&self) -> f32
```

発振レート（Hz）を返します。

### lfoconfig_delay_secs

```rust
pub const fn delay_secs(&self) -> f32
```

開始遅延時間（秒）を返します。

### lfoconfig_fade_in_secs

```rust
pub const fn fade_in_secs(&self) -> f32
```

フェードイン時間（秒）を返します。

### lfoconfig_initial_phase

```rust
pub const fn initial_phase(&self) -> f32
```

初期位相を返します。

## PitchEnvelopeConfig

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct PitchEnvelopeConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`PitchEnvelopeConfig::new()`）
* **既定値：** 全オフセット・時間 `0.0`、`step_delay_secs = None`。

### pitchenvelopeconfig_new

```rust
pub const fn new() -> Self
```

既定値で構築します。

### pitchenvelopeconfig_with_start_semitones

```rust
pub const fn with_start_semitones(mut self, semitones: f32) -> Self
```

開始半音オフセットを設定します。

### pitchenvelopeconfig_with_end_semitones

```rust
pub const fn with_end_semitones(mut self, semitones: f32) -> Self
```

終了半音オフセットを設定します。

### pitchenvelopeconfig_with_sweep_secs

```rust
pub const fn with_sweep_secs(mut self, secs: f32) -> Self
```

スイープ遷移時間（秒）を設定します。

### pitchenvelopeconfig_with_step

```rust
pub const fn with_step(mut self, delay_secs: Option<f32>, semitones: f32) -> Self
```

指定遅延後に切り替わる 2 段階音程ステップを設定します。

### pitchenvelopeconfig_start_semitones

```rust
pub const fn start_semitones(&self) -> f32
```

開始半音オフセットを返します。

### pitchenvelopeconfig_end_semitones

```rust
pub const fn end_semitones(&self) -> f32
```

終了半音オフセットを返します。

### pitchenvelopeconfig_sweep_secs

```rust
pub const fn sweep_secs(&self) -> f32
```

スイープ時間（秒）を返します。

### pitchenvelopeconfig_step_delay_secs

```rust
pub const fn step_delay_secs(&self) -> Option<f32>
```

ステップ遅延時間（秒）を返します。

### pitchenvelopeconfig_step_semitones

```rust
pub const fn step_semitones(&self) -> f32
```

ステップ半音オフセットを返します。

## PitchEnvelope

```rust
#[derive(Clone, Copy, Debug)]
pub struct PitchEnvelope { /* 内部フィールド非公開 */ }
```

### pitchenvelope_new

```rust
pub fn new(config: PitchEnvelopeConfig, sample_rate: u32) -> Self
```

設定とサンプルレートから構築します。

### pitchenvelope_config

```rust
pub const fn config(&self) -> PitchEnvelopeConfig
```

現在の設定を返します。

### pitchenvelope_set_config

```rust
pub fn set_config(&mut self, config: PitchEnvelopeConfig)
```

設定を更新します。

### pitchenvelope_sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

サンプルレート（Hz）を返します。

### pitchenvelope_set_sample_rate

```rust
pub fn set_sample_rate(&mut self, sample_rate: u32)
```

サンプルレートを更新します。

### pitchenvelope_trigger

```rust
pub fn trigger(&mut self)
```

経過カウンタを先頭へリセットして再トリガします。

### pitchenvelope_reset

```rust
pub fn reset(&mut self)
```

内部状態をリセットします。

### pitchenvelope_next_semitones

```rust
pub fn next_semitones(&mut self) -> f32
```

1 サンプル進め、現在の半音オフセットを返します。

### pitchenvelope_next_freq_ratio

```rust
pub fn next_freq_ratio(&mut self) -> f32
```

1 サンプル進め、現在の周波数倍率を返します。

## 関連項目

* [`Lfo`](../Lfo.md) / [`SynthVoice`](../SynthVoice.md) / [`SynthPatch`](../SynthPatch.md)
