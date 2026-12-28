[サンプル集トップ](../index.md) > [synth](./index.md) > SynthOscillator ｜ [仕様リファレンスへ戻る](../../docs/synth/SynthOscillator.md)

# SynthOscillator コード例

## new

[仕様を見る](../../docs/synth/SynthOscillator.md#new)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> u32 {
    let osc = SynthOscillator::new(48_000);
    osc.sample_rate()
}
```

## with_waveform

[仕様を見る](../../docs/synth/SynthOscillator.md#with_waveform)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> SynthWaveform {
    let osc = SynthOscillator::new(48_000).with_waveform(SynthWaveform::Saw);
    osc.waveform()
}
```

## set_waveform

[仕様を見る](../../docs/synth/SynthOscillator.md#set_waveform)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> SynthWaveform {
    let mut osc = SynthOscillator::new(48_000);
    osc.set_waveform(SynthWaveform::Triangle);
    osc.waveform()
}
```

## waveform

[仕様を見る](../../docs/synth/SynthOscillator.md#waveform)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> SynthWaveform {
    let osc = SynthOscillator::new(48_000);
    osc.waveform()
}
```

## with_duty

[仕様を見る](../../docs/synth/SynthOscillator.md#with_duty)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> f32 {
    let osc = SynthOscillator::new(48_000)
        .with_waveform(SynthWaveform::VariablePulse)
        .with_duty(0.25);
    osc.duty()
}
```

## set_duty

[仕様を見る](../../docs/synth/SynthOscillator.md#set_duty)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> f32 {
    let mut osc = SynthOscillator::new(48_000);
    osc.set_duty(0.35);
    osc.duty()
}
```

## duty

[仕様を見る](../../docs/synth/SynthOscillator.md#duty)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> f32 {
    let osc = SynthOscillator::new(48_000);
    osc.duty()
}
```

## with_quality

[仕様を見る](../../docs/synth/SynthOscillator.md#with_quality)

```rust
use dotrs_audio::synth::{SynthOscillator, WaveformQuality};

fn demo() -> WaveformQuality {
    let osc = SynthOscillator::new(48_000).with_quality(WaveformQuality::RawSteps);
    osc.quality()
}
```

## set_quality

[仕様を見る](../../docs/synth/SynthOscillator.md#set_quality)

```rust
use dotrs_audio::synth::{SynthOscillator, WaveformQuality};

fn demo() -> WaveformQuality {
    let mut osc = SynthOscillator::new(48_000);
    osc.set_quality(WaveformQuality::PolyBlep);
    osc.quality()
}
```

## quality

[仕様を見る](../../docs/synth/SynthOscillator.md#quality)

```rust
use dotrs_audio::synth::{SynthOscillator, WaveformQuality};

fn demo() -> WaveformQuality {
    let osc = SynthOscillator::new(48_000);
    osc.quality()
}
```

## with_noise_seed

[仕様を見る](../../docs/synth/SynthOscillator.md#with_noise_seed)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> u64 {
    let osc = SynthOscillator::new(48_000)
        .with_waveform(SynthWaveform::WhiteNoise)
        .with_noise_seed(0x1234_5678);
    osc.noise_seed()
}
```

## reseed_noise

[仕様を見る](../../docs/synth/SynthOscillator.md#reseed_noise)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> u64 {
    let mut osc = SynthOscillator::new(48_000).with_waveform(SynthWaveform::PinkNoise);
    osc.reseed_noise(42);
    osc.noise_seed()
}
```

## noise_seed

[仕様を見る](../../docs/synth/SynthOscillator.md#noise_seed)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> u64 {
    let osc = SynthOscillator::new(48_000);
    osc.noise_seed()
}
```

## set_sample_rate

[仕様を見る](../../docs/synth/SynthOscillator.md#set_sample_rate)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> u32 {
    let mut osc = SynthOscillator::new(48_000);
    osc.set_sample_rate(44_100);
    osc.sample_rate()
}
```

## sample_rate

[仕様を見る](../../docs/synth/SynthOscillator.md#sample_rate)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> u32 {
    let osc = SynthOscillator::new(48_000);
    osc.sample_rate()
}
```

## set_frequency_hz

[仕様を見る](../../docs/synth/SynthOscillator.md#set_frequency_hz)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> f32 {
    let mut osc = SynthOscillator::new(48_000);
    osc.set_frequency_hz(880.0);
    osc.frequency_hz()
}
```

## frequency_hz

[仕様を見る](../../docs/synth/SynthOscillator.md#frequency_hz)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> f32 {
    let osc = SynthOscillator::new(48_000);
    osc.frequency_hz()
}
```

## reset_phase

[仕様を見る](../../docs/synth/SynthOscillator.md#reset_phase)

```rust
use dotrs_audio::synth::SynthOscillator;

fn demo() -> f32 {
    let mut osc = SynthOscillator::new(48_000);
    let _ = osc.next_sample();
    osc.reset_phase();
    osc.next_sample()
}
```

## next_sample

[仕様を見る](../../docs/synth/SynthOscillator.md#next_sample)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> f32 {
    let mut osc = SynthOscillator::new(48_000).with_waveform(SynthWaveform::Sine);
    osc.next_sample()
}
```

## next_sample_with_pwm

[仕様を見る](../../docs/synth/SynthOscillator.md#next_sample_with_pwm)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> f32 {
    let mut osc = SynthOscillator::new(48_000)
        .with_waveform(SynthWaveform::VariablePulse)
        .with_duty(0.5);
    osc.next_sample_with_pwm(0.15)
}
```
