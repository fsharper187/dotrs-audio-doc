[サンプル集トップ](../index.md) > [synth](./index.md) > Lfo ｜ [仕様リファレンスへ戻る](../../docs/synth/Lfo.md)

# Lfo コード例

## semitones_to_freq_ratio

[仕様を見る](../../docs/synth/Lfo.md#semitones_to_freq_ratio)

```rust
use dotrs_audio::synth::semitones_to_freq_ratio;

fn demo() -> f32 {
    semitones_to_freq_ratio(12.0)
}
```

## new

[仕様を見る](../../docs/synth/Lfo.md#new)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> u32 {
    let lfo = Lfo::new(LfoConfig::new(), 48_000);
    lfo.sample_rate()
}
```

## config

[仕様を見る](../../docs/synth/Lfo.md#config)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> f32 {
    let lfo = Lfo::new(LfoConfig::new(), 48_000);
    lfo.config().rate_hz()
}
```

## set_config

[仕様を見る](../../docs/synth/Lfo.md#set_config)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig, LfoWaveform};

fn demo() -> LfoWaveform {
    let mut lfo = Lfo::new(LfoConfig::new(), 48_000);
    lfo.set_config(LfoConfig::new().with_waveform(LfoWaveform::Triangle));
    lfo.config().waveform()
}
```

## sample_rate

[仕様を見る](../../docs/synth/Lfo.md#sample_rate)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> u32 {
    let lfo = Lfo::new(LfoConfig::new(), 48_000);
    lfo.sample_rate()
}
```

## set_sample_rate

[仕様を見る](../../docs/synth/Lfo.md#set_sample_rate)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> u32 {
    let mut lfo = Lfo::new(LfoConfig::new(), 48_000);
    lfo.set_sample_rate(44_100);
    lfo.sample_rate()
}
```

## trigger

[仕様を見る](../../docs/synth/Lfo.md#trigger)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> f32 {
    let mut lfo = Lfo::new(LfoConfig::new().with_rate_hz(6.0), 48_000);
    let _ = lfo.next_bipolar();
    lfo.trigger();
    lfo.next_bipolar()
}
```

## reset

[仕様を見る](../../docs/synth/Lfo.md#reset)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> f32 {
    let mut lfo = Lfo::new(LfoConfig::new().with_rate_hz(5.0), 48_000);
    let _ = lfo.next_unipolar();
    lfo.reset();
    lfo.next_unipolar()
}
```

## next_bipolar

[仕様を見る](../../docs/synth/Lfo.md#next_bipolar)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> f32 {
    let mut lfo = Lfo::new(LfoConfig::new().with_rate_hz(5.0), 48_000);
    lfo.next_bipolar()
}
```

## next_unipolar

[仕様を見る](../../docs/synth/Lfo.md#next_unipolar)

```rust
use dotrs_audio::synth::{Lfo, LfoConfig};

fn demo() -> f32 {
    let mut lfo = Lfo::new(LfoConfig::new().with_rate_hz(5.0), 48_000);
    lfo.next_unipolar()
}
```
