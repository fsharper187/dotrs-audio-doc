[仕様トップ](../../index.md) > [synth](../index.md) > PatchTypes ｜ [この型のコード例一覧へ](../../../examples/synth/types/PatchTypes.md)

# PatchTypes

[`SynthPatch`](../SynthPatch.md) に組み込まれる変調設定 `ModulationConfig` とフィルタスイープ設定 `FilterSweepConfig` を収録します。

* **収録シンボル：** `FilterSweepConfig`, `ModulationConfig`
* **再公開パス：** `dotrs_audio::{FilterSweepConfig, ModulationConfig}` / `dotrs_audio::synth::{FilterSweepConfig, ModulationConfig}` / `dotrs_audio_synth::{FilterSweepConfig, ModulationConfig}`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## ModulationConfig

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct ModulationConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`ModulationConfig::new()`）
* **既定値：** 3 系統（Vibrato / Tremolo / PWM）すべて深さ `0.0`、`LfoConfig::new()`。

### modulationconfig_new

```rust
pub const fn new() -> Self
```

既定値で構築します。

### modulationconfig_with_vibrato

```rust
pub fn with_vibrato(mut self, lfo: LfoConfig, depth_semitones: f32) -> Self
```

ビブラート LFO と深さ（`[0.0, 24.0]` 半音クランプ）を設定します。

### modulationconfig_with_tremolo

```rust
pub const fn with_tremolo(mut self, lfo: LfoConfig, depth: f32) -> Self
```

トレモロ LFO と深さ（`[0.0, 1.0]` クランプ）を設定します。

### modulationconfig_with_pwm

```rust
pub fn with_pwm(mut self, lfo: LfoConfig, depth: f32) -> Self
```

PWM LFO と深さ（`[0.0, 0.48]` クランプ）を設定します。

### modulationconfig_vibrato_lfo

```rust
pub const fn vibrato_lfo(&self) -> LfoConfig
```

ビブラート用 [`LfoConfig`](./LfoAndPitchEnvTypes.md) を返します。

### modulationconfig_vibrato_depth_semitones

```rust
pub const fn vibrato_depth_semitones(&self) -> f32
```

ビブラートの深さ（半音）を返します。

### modulationconfig_tremolo_lfo

```rust
pub const fn tremolo_lfo(&self) -> LfoConfig
```

トレモロ用 [`LfoConfig`](./LfoAndPitchEnvTypes.md) を返します。

### modulationconfig_tremolo_depth

```rust
pub const fn tremolo_depth(&self) -> f32
```

トレモロの深さを返します。

### modulationconfig_pwm_lfo

```rust
pub const fn pwm_lfo(&self) -> LfoConfig
```

PWM 用 [`LfoConfig`](./LfoAndPitchEnvTypes.md) を返します。

### modulationconfig_pwm_depth

```rust
pub const fn pwm_depth(&self) -> f32
```

PWM の深さを返します。

## FilterSweepConfig

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct FilterSweepConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`FilterSweepConfig::new()`）
* **既定値：** スイープ・LFO とも `0.0`、`LfoConfig::new()`。オフセット上限絶対値 `96.0` 半音。

### filtersweepconfig_new

```rust
pub const fn new() -> Self
```

既定値で構築します。

### filtersweepconfig_with_sweep

```rust
pub fn with_sweep(mut self, start_semitones: f32, end_semitones: f32, sweep_secs: f32) -> Self
```

カットオフ周波数のスイープ開始・終了半音オフセットおよび遷移時間（秒）を設定します。

### filtersweepconfig_with_lfo

```rust
pub fn with_lfo(mut self, lfo: LfoConfig, depth_semitones: f32) -> Self
```

カットオフ周波数を変調する LFO と深さ（半音）を設定します。

### filtersweepconfig_start_offset_semitones

```rust
pub const fn start_offset_semitones(&self) -> f32
```

スイープ開始半音オフセットを返します。

### filtersweepconfig_end_offset_semitones

```rust
pub const fn end_offset_semitones(&self) -> f32
```

スイープ終了半音オフセットを返します。

### filtersweepconfig_sweep_secs

```rust
pub const fn sweep_secs(&self) -> f32
```

スイープ時間（秒）を返します。

### filtersweepconfig_filter_lfo

```rust
pub const fn filter_lfo(&self) -> LfoConfig
```

フィルタ変調用 [`LfoConfig`](./LfoAndPitchEnvTypes.md) を返します。

### filtersweepconfig_lfo_depth_semitones

```rust
pub const fn lfo_depth_semitones(&self) -> f32
```

フィルタ LFO 変調の深さ（半音）を返します。

### filtersweepconfig_is_dynamic

```rust
pub const fn is_dynamic(&self) -> bool
```

スイープまたはフィルタ LFO のいずれかが有効であれば `true` を返します。

## 関連項目

* [`SynthPatch`](../SynthPatch.md) / [`LfoConfig`](./LfoAndPitchEnvTypes.md) / [`BiquadConfig`](./BiquadTypes.md)
