[サンプル集トップ](../../index.md) > [synth](../index.md) > LfoAndPitchEnvTypes ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/LfoAndPitchEnvTypes.md)

# LfoAndPitchEnvTypes コード例

## lfoconfig_new

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_new)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().rate_hz()
}
```

## lfoconfig_with_waveform

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_with_waveform)

```rust
use dotrs_audio::synth::{LfoConfig, LfoWaveform};

fn demo() -> LfoWaveform {
    LfoConfig::new()
        .with_waveform(LfoWaveform::Triangle)
        .waveform()
}
```

## lfoconfig_with_rate_hz

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_with_rate_hz)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().with_rate_hz(6.5).rate_hz()
}
```

## lfoconfig_with_delay_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_with_delay_secs)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().with_delay_secs(0.1).delay_secs()
}
```

## lfoconfig_with_fade_in_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_with_fade_in_secs)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().with_fade_in_secs(0.25).fade_in_secs()
}
```

## lfoconfig_with_initial_phase

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_with_initial_phase)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().with_initial_phase(0.25).initial_phase()
}
```

## lfoconfig_waveform

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_waveform)

```rust
use dotrs_audio::synth::{LfoConfig, LfoWaveform};

fn demo() -> LfoWaveform {
    LfoConfig::new().waveform()
}
```

## lfoconfig_rate_hz

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_rate_hz)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().rate_hz()
}
```

## lfoconfig_delay_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_delay_secs)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().delay_secs()
}
```

## lfoconfig_fade_in_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_fade_in_secs)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().fade_in_secs()
}
```

## lfoconfig_initial_phase

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#lfoconfig_initial_phase)

```rust
use dotrs_audio::synth::LfoConfig;

fn demo() -> f32 {
    LfoConfig::new().initial_phase()
}
```

## pitchenvelopeconfig_new

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_new)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new().start_semitones()
}
```

## pitchenvelopeconfig_with_start_semitones

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_with_start_semitones)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new()
        .with_start_semitones(12.0)
        .start_semitones()
}
```

## pitchenvelopeconfig_with_end_semitones

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_with_end_semitones)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new()
        .with_end_semitones(-12.0)
        .end_semitones()
}
```

## pitchenvelopeconfig_with_sweep_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_with_sweep_secs)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new()
        .with_sweep_secs(0.18)
        .sweep_secs()
}
```

## pitchenvelopeconfig_with_step

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_with_step)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> (Option<f32>, f32) {
    let cfg = PitchEnvelopeConfig::new().with_step(Some(0.08), 7.0);
    (cfg.step_delay_secs(), cfg.step_semitones())
}
```

## pitchenvelopeconfig_start_semitones

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_start_semitones)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new().start_semitones()
}
```

## pitchenvelopeconfig_end_semitones

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_end_semitones)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new().end_semitones()
}
```

## pitchenvelopeconfig_sweep_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_sweep_secs)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new().sweep_secs()
}
```

## pitchenvelopeconfig_step_delay_secs

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_step_delay_secs)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> Option<f32> {
    PitchEnvelopeConfig::new().step_delay_secs()
}
```

## pitchenvelopeconfig_step_semitones

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelopeconfig_step_semitones)

```rust
use dotrs_audio::synth::PitchEnvelopeConfig;

fn demo() -> f32 {
    PitchEnvelopeConfig::new().step_semitones()
}
```

## pitchenvelope_new

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_new)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> u32 {
    let pe = PitchEnvelope::new(PitchEnvelopeConfig::new(), 48_000);
    pe.sample_rate()
}
```

## pitchenvelope_config

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_config)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> f32 {
    let pe = PitchEnvelope::new(PitchEnvelopeConfig::new(), 48_000);
    pe.config().sweep_secs()
}
```

## pitchenvelope_set_config

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_set_config)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> f32 {
    let mut pe = PitchEnvelope::new(PitchEnvelopeConfig::new(), 48_000);
    pe.set_config(PitchEnvelopeConfig::new().with_start_semitones(12.0));
    pe.config().start_semitones()
}
```

## pitchenvelope_sample_rate

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_sample_rate)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> u32 {
    let pe = PitchEnvelope::new(PitchEnvelopeConfig::new(), 48_000);
    pe.sample_rate()
}
```

## pitchenvelope_set_sample_rate

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_set_sample_rate)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> u32 {
    let mut pe = PitchEnvelope::new(PitchEnvelopeConfig::new(), 48_000);
    pe.set_sample_rate(44_100);
    pe.sample_rate()
}
```

## pitchenvelope_trigger

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_trigger)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> f32 {
    let mut pe = PitchEnvelope::new(
        PitchEnvelopeConfig::new()
            .with_start_semitones(12.0)
            .with_end_semitones(0.0)
            .with_sweep_secs(0.2),
        48_000,
    );
    pe.trigger();
    pe.next_semitones()
}
```

## pitchenvelope_reset

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_reset)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> f32 {
    let mut pe = PitchEnvelope::new(PitchEnvelopeConfig::new(), 48_000);
    pe.reset();
    pe.next_semitones()
}
```

## pitchenvelope_next_semitones

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_next_semitones)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> f32 {
    let mut pe = PitchEnvelope::new(
        PitchEnvelopeConfig::new()
            .with_start_semitones(7.0)
            .with_sweep_secs(0.1),
        48_000,
    );
    pe.trigger();
    pe.next_semitones()
}
```

## pitchenvelope_next_freq_ratio

[仕様を見る](../../../docs/synth/types/LfoAndPitchEnvTypes.md#pitchenvelope_next_freq_ratio)

```rust
use dotrs_audio::synth::{PitchEnvelope, PitchEnvelopeConfig};

fn demo() -> f32 {
    let mut pe = PitchEnvelope::new(
        PitchEnvelopeConfig::new()
            .with_start_semitones(12.0)
            .with_sweep_secs(0.1),
        48_000,
    );
    pe.trigger();
    pe.next_freq_ratio()
}
```
