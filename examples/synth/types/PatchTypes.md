[サンプル集トップ](../../index.md) > [synth](../index.md) > PatchTypes ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/PatchTypes.md)

# PatchTypes コード例

## modulationconfig_new

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_new)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().vibrato_depth_semitones()
}
```

## modulationconfig_with_vibrato

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_with_vibrato)

```rust
use dotrs_audio::synth::{LfoConfig, ModulationConfig};

fn demo() -> f32 {
    ModulationConfig::new()
        .with_vibrato(LfoConfig::new().with_rate_hz(5.5), 0.4)
        .vibrato_depth_semitones()
}
```

## modulationconfig_with_tremolo

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_with_tremolo)

```rust
use dotrs_audio::synth::{LfoConfig, ModulationConfig};

fn demo() -> f32 {
    ModulationConfig::new()
        .with_tremolo(LfoConfig::new().with_rate_hz(4.0), 0.3)
        .tremolo_depth()
}
```

## modulationconfig_with_pwm

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_with_pwm)

```rust
use dotrs_audio::synth::{LfoConfig, ModulationConfig};

fn demo() -> f32 {
    ModulationConfig::new()
        .with_pwm(LfoConfig::new().with_rate_hz(2.0), 0.2)
        .pwm_depth()
}
```

## modulationconfig_vibrato_lfo

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_vibrato_lfo)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().vibrato_lfo().rate_hz()
}
```

## modulationconfig_vibrato_depth_semitones

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_vibrato_depth_semitones)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().vibrato_depth_semitones()
}
```

## modulationconfig_tremolo_lfo

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_tremolo_lfo)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().tremolo_lfo().rate_hz()
}
```

## modulationconfig_tremolo_depth

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_tremolo_depth)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().tremolo_depth()
}
```

## modulationconfig_pwm_lfo

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_pwm_lfo)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().pwm_lfo().rate_hz()
}
```

## modulationconfig_pwm_depth

[仕様を見る](../../../docs/synth/types/PatchTypes.md#modulationconfig_pwm_depth)

```rust
use dotrs_audio::synth::ModulationConfig;

fn demo() -> f32 {
    ModulationConfig::new().pwm_depth()
}
```

## filtersweepconfig_new

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_new)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> bool {
    FilterSweepConfig::new().is_dynamic()
}
```

## filtersweepconfig_with_sweep

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_with_sweep)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> bool {
    FilterSweepConfig::new()
        .with_sweep(24.0, -12.0, 0.25)
        .is_dynamic()
}
```

## filtersweepconfig_with_lfo

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_with_lfo)

```rust
use dotrs_audio::synth::{FilterSweepConfig, LfoConfig};

fn demo() -> f32 {
    FilterSweepConfig::new()
        .with_lfo(LfoConfig::new().with_rate_hz(3.0), 12.0)
        .lfo_depth_semitones()
}
```

## filtersweepconfig_start_offset_semitones

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_start_offset_semitones)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> f32 {
    FilterSweepConfig::new().start_offset_semitones()
}
```

## filtersweepconfig_end_offset_semitones

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_end_offset_semitones)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> f32 {
    FilterSweepConfig::new().end_offset_semitones()
}
```

## filtersweepconfig_sweep_secs

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_sweep_secs)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> f32 {
    FilterSweepConfig::new().sweep_secs()
}
```

## filtersweepconfig_filter_lfo

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_filter_lfo)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> f32 {
    FilterSweepConfig::new().filter_lfo().rate_hz()
}
```

## filtersweepconfig_lfo_depth_semitones

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_lfo_depth_semitones)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> f32 {
    FilterSweepConfig::new().lfo_depth_semitones()
}
```

## filtersweepconfig_is_dynamic

[仕様を見る](../../../docs/synth/types/PatchTypes.md#filtersweepconfig_is_dynamic)

```rust
use dotrs_audio::synth::FilterSweepConfig;

fn demo() -> bool {
    FilterSweepConfig::new()
        .with_sweep(12.0, 0.0, 0.1)
        .is_dynamic()
}
```
