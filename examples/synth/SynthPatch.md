[サンプル集トップ](../index.md) > [synth](./index.md) > SynthPatch ｜ [仕様リファレンスへ戻る](../../docs/synth/SynthPatch.md)

# SynthPatch コード例

## new

[仕様を見る](../../docs/synth/SynthPatch.md#new)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().base_freq_hz()
}
```

## with_waveform

[仕様を見る](../../docs/synth/SynthPatch.md#with_waveform)

```rust
use dotrs_audio::synth::{SynthPatch, SynthWaveform};

fn demo() -> SynthWaveform {
    SynthPatch::new()
        .with_waveform(SynthWaveform::Saw)
        .waveform()
}
```

## with_pulse_duty

[仕様を見る](../../docs/synth/SynthPatch.md#with_pulse_duty)

```rust
use dotrs_audio::synth::{SynthPatch, SynthWaveform};

fn demo() -> f32 {
    SynthPatch::new()
        .with_waveform(SynthWaveform::VariablePulse)
        .with_pulse_duty(0.25)
        .pulse_duty()
}
```

## with_quality

[仕様を見る](../../docs/synth/SynthPatch.md#with_quality)

```rust
use dotrs_audio::synth::{SynthPatch, WaveformQuality};

fn demo() -> WaveformQuality {
    SynthPatch::new()
        .with_quality(WaveformQuality::RawSteps)
        .quality()
}
```

## with_base_freq_hz

[仕様を見る](../../docs/synth/SynthPatch.md#with_base_freq_hz)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().with_base_freq_hz(523.25).base_freq_hz()
}
```

## with_gain

[仕様を見る](../../docs/synth/SynthPatch.md#with_gain)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().with_gain(0.55).gain()
}
```

## with_adsr

[仕様を見る](../../docs/synth/SynthPatch.md#with_adsr)

```rust
use dotrs_audio::synth::{AdsrConfig, SynthPatch};

fn demo() -> f32 {
    let adsr = AdsrConfig::new().with_attack_secs(0.01);
    SynthPatch::new().with_adsr(adsr).adsr().attack_secs()
}
```

## with_pitch_envelope

[仕様を見る](../../docs/synth/SynthPatch.md#with_pitch_envelope)

```rust
use dotrs_audio::synth::{PitchEnvelopeConfig, SynthPatch};

fn demo() -> f32 {
    let pe = PitchEnvelopeConfig::new().with_start_semitones(12.0);
    SynthPatch::new()
        .with_pitch_envelope(pe)
        .pitch_envelope()
        .start_semitones()
}
```

## with_modulation

[仕様を見る](../../docs/synth/SynthPatch.md#with_modulation)

```rust
use dotrs_audio::synth::{LfoConfig, ModulationConfig, SynthPatch};

fn demo() -> f32 {
    let m = ModulationConfig::new().with_tremolo(LfoConfig::new(), 0.2);
    SynthPatch::new()
        .with_modulation(m)
        .modulation()
        .tremolo_depth()
}
```

## with_vibrato

[仕様を見る](../../docs/synth/SynthPatch.md#with_vibrato)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new()
        .with_vibrato(5.5, 0.35)
        .modulation()
        .vibrato_depth_semitones()
}
```

## with_tremolo

[仕様を見る](../../docs/synth/SynthPatch.md#with_tremolo)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new()
        .with_tremolo(4.0, 0.25)
        .modulation()
        .tremolo_depth()
}
```

## with_pwm

[仕様を見る](../../docs/synth/SynthPatch.md#with_pwm)

```rust
use dotrs_audio::synth::{SynthPatch, SynthWaveform};

fn demo() -> f32 {
    SynthPatch::new()
        .with_waveform(SynthWaveform::VariablePulse)
        .with_pwm(2.5, 0.2)
        .modulation()
        .pwm_depth()
}
```

## with_filter

[仕様を見る](../../docs/synth/SynthPatch.md#with_filter)

```rust
use dotrs_audio::synth::{BiquadMode, SynthPatch};

fn demo() -> f32 {
    SynthPatch::new()
        .with_filter(BiquadMode::LowPass, 1_800.0, 1.2)
        .filter()
        .cutoff_hz()
}
```

## with_filter_config

[仕様を見る](../../docs/synth/SynthPatch.md#with_filter_config)

```rust
use dotrs_audio::synth::{BiquadConfig, SynthPatch};

fn demo() -> f32 {
    let cfg = BiquadConfig::band_pass(900.0, 1.5);
    SynthPatch::new().with_filter_config(cfg).filter().q()
}
```

## with_filter_sweep

[仕様を見る](../../docs/synth/SynthPatch.md#with_filter_sweep)

```rust
use dotrs_audio::synth::{FilterSweepConfig, SynthPatch};

fn demo() -> bool {
    let sweep = FilterSweepConfig::new().with_sweep(24.0, -12.0, 0.25);
    SynthPatch::new()
        .with_filter_sweep(sweep)
        .filter_sweep()
        .is_dynamic()
}
```

## with_noise_seed

[仕様を見る](../../docs/synth/SynthPatch.md#with_noise_seed)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> u64 {
    SynthPatch::new().with_noise_seed(77).noise_seed()
}
```

## waveform

[仕様を見る](../../docs/synth/SynthPatch.md#waveform)

```rust
use dotrs_audio::synth::{SynthPatch, SynthWaveform};

fn demo() -> SynthWaveform {
    SynthPatch::new().waveform()
}
```

## pulse_duty

[仕様を見る](../../docs/synth/SynthPatch.md#pulse_duty)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().pulse_duty()
}
```

## quality

[仕様を見る](../../docs/synth/SynthPatch.md#quality)

```rust
use dotrs_audio::synth::{SynthPatch, WaveformQuality};

fn demo() -> WaveformQuality {
    SynthPatch::new().quality()
}
```

## base_freq_hz

[仕様を見る](../../docs/synth/SynthPatch.md#base_freq_hz)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().base_freq_hz()
}
```

## gain

[仕様を見る](../../docs/synth/SynthPatch.md#gain)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().gain()
}
```

## adsr

[仕様を見る](../../docs/synth/SynthPatch.md#adsr)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().adsr().release_secs()
}
```

## pitch_envelope

[仕様を見る](../../docs/synth/SynthPatch.md#pitch_envelope)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().pitch_envelope().sweep_secs()
}
```

## modulation

[仕様を見る](../../docs/synth/SynthPatch.md#modulation)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> f32 {
    SynthPatch::new().modulation().vibrato_depth_semitones()
}
```

## filter

[仕様を見る](../../docs/synth/SynthPatch.md#filter)

```rust
use dotrs_audio::synth::{BiquadMode, SynthPatch};

fn demo() -> BiquadMode {
    SynthPatch::new().filter().mode()
}
```

## filter_sweep

[仕様を見る](../../docs/synth/SynthPatch.md#filter_sweep)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> bool {
    SynthPatch::new().filter_sweep().is_dynamic()
}
```

## noise_seed

[仕様を見る](../../docs/synth/SynthPatch.md#noise_seed)

```rust
use dotrs_audio::synth::SynthPatch;

fn demo() -> u64 {
    SynthPatch::new().noise_seed()
}
```
