[サンプル集トップ](../../index.md) > [synth](../index.md) > ChipEnvelopeAndSweep ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/ChipEnvelopeAndSweep.md)

# ChipEnvelopeAndSweep コード例

## pitchsweep_new

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_new)

```rust
use dotrs_audio::synth::{PitchSweep, SweepDirection};

fn demo() -> SweepDirection {
    PitchSweep::new(SweepDirection::Up, 1.0).direction()
}
```

## pitchsweep_up

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_up)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::up(2.0).octaves_per_sec()
}
```

## pitchsweep_down

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_down)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::down(1.5).octaves_per_sec()
}
```

## pitchsweep_with_min_hz

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_with_min_hz)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::down(1.0).with_min_hz(55.0).min_hz()
}
```

## pitchsweep_with_max_hz

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_with_max_hz)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::up(1.0).with_max_hz(8_000.0).max_hz()
}
```

## pitchsweep_with_limits_hz

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_with_limits_hz)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> (f32, f32) {
    let s = PitchSweep::up(1.0).with_limits_hz(100.0, 4_000.0);
    (s.min_hz(), s.max_hz())
}
```

## pitchsweep_with_mute_at_limit

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_with_mute_at_limit)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> bool {
    PitchSweep::down(2.0)
        .with_mute_at_limit(false)
        .mute_at_limit()
}
```

## pitchsweep_direction

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_direction)

```rust
use dotrs_audio::synth::{PitchSweep, SweepDirection};

fn demo() -> SweepDirection {
    PitchSweep::down(1.0).direction()
}
```

## pitchsweep_octaves_per_sec

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_octaves_per_sec)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::up(0.5).octaves_per_sec()
}
```

## pitchsweep_min_hz

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_min_hz)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::down(1.0).min_hz()
}
```

## pitchsweep_max_hz

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_max_hz)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> f32 {
    PitchSweep::up(1.0).max_hz()
}
```

## pitchsweep_mute_at_limit

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#pitchsweep_mute_at_limit)

```rust
use dotrs_audio::synth::PitchSweep;

fn demo() -> bool {
    PitchSweep::up(1.0).mute_at_limit()
}
```

## chipenvelope_constant

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_constant)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> f32 {
    ChipEnvelope::constant(0.8).initial_volume()
}
```

## chipenvelope_decay

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_decay)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> f32 {
    ChipEnvelope::decay(1.0, 0.25, false).decay_time_secs()
}
```

## chipenvelope_decay_to_sustain

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_decay_to_sustain)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> f32 {
    ChipEnvelope::decay_to_sustain(1.0, 0.4, 0.2).decay_time_secs()
}
```

## chipenvelope_with_quantize_4bit

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_with_quantize_4bit)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> bool {
    ChipEnvelope::decay(1.0, 0.3, false)
        .with_quantize_4bit(false)
        .quantize_4bit()
}
```

## chipenvelope_initial_volume

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_initial_volume)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> f32 {
    ChipEnvelope::constant(0.9).initial_volume()
}
```

## chipenvelope_decay_time_secs

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_decay_time_secs)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> f32 {
    ChipEnvelope::decay(1.0, 0.4, false).decay_time_secs()
}
```

## chipenvelope_quantize_4bit

[仕様を見る](../../../docs/synth/types/ChipEnvelopeAndSweep.md#chipenvelope_quantize_4bit)

```rust
use dotrs_audio::synth::ChipEnvelope;

fn demo() -> bool {
    ChipEnvelope::decay(1.0, 0.2, false).quantize_4bit()
}
```
