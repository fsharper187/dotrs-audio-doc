[サンプル集トップ](../index.md) > [synth](./index.md) > BiquadFilter ｜ [仕様リファレンスへ戻る](../../docs/synth/BiquadFilter.md)

# BiquadFilter コード例

## new

[仕様を見る](../../docs/synth/BiquadFilter.md#new)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> u32 {
    let filter = BiquadFilter::new(BiquadConfig::low_pass(1_200.0, 0.7071), 48_000);
    filter.sample_rate()
}
```

## config

[仕様を見る](../../docs/synth/BiquadFilter.md#config)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let filter = BiquadFilter::new(BiquadConfig::low_pass(1_200.0, 0.7071), 48_000);
    filter.config().cutoff_hz()
}
```

## sample_rate

[仕様を見る](../../docs/synth/BiquadFilter.md#sample_rate)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> u32 {
    let filter = BiquadFilter::new(BiquadConfig::new(), 48_000);
    filter.sample_rate()
}
```

## set_config

[仕様を見る](../../docs/synth/BiquadFilter.md#set_config)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let mut filter = BiquadFilter::new(BiquadConfig::new(), 48_000);
    filter.set_config(BiquadConfig::high_pass(300.0, 0.8));
    filter.config().cutoff_hz()
}
```

## set_sample_rate

[仕様を見る](../../docs/synth/BiquadFilter.md#set_sample_rate)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> u32 {
    let mut filter = BiquadFilter::new(BiquadConfig::low_pass(1_000.0, 0.7071), 48_000);
    filter.set_sample_rate(44_100);
    filter.sample_rate()
}
```

## set_cutoff_hz

[仕様を見る](../../docs/synth/BiquadFilter.md#set_cutoff_hz)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let mut filter = BiquadFilter::new(BiquadConfig::low_pass(1_000.0, 0.7071), 48_000);
    filter.set_cutoff_hz(2_400.0);
    filter.config().cutoff_hz()
}
```

## set_q

[仕様を見る](../../docs/synth/BiquadFilter.md#set_q)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let mut filter = BiquadFilter::new(BiquadConfig::low_pass(1_000.0, 0.7071), 48_000);
    filter.set_q(2.5);
    filter.config().q()
}
```

## set_mode

[仕様を見る](../../docs/synth/BiquadFilter.md#set_mode)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter, BiquadMode};

fn demo() -> BiquadMode {
    let mut filter = BiquadFilter::new(BiquadConfig::new(), 48_000);
    filter.set_mode(BiquadMode::BandPass);
    filter.config().mode()
}
```

## reset_state

[仕様を見る](../../docs/synth/BiquadFilter.md#reset_state)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let mut filter = BiquadFilter::new(BiquadConfig::low_pass(1_000.0, 0.7071), 48_000);
    let _ = filter.process_sample(1.0);
    filter.reset_state();
    filter.process_sample(0.0)
}
```

## process_sample

[仕様を見る](../../docs/synth/BiquadFilter.md#process_sample)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let mut filter = BiquadFilter::new(BiquadConfig::low_pass(1_500.0, 0.7071), 48_000);
    filter.process_sample(0.5)
}
```

## process_buffer

[仕様を見る](../../docs/synth/BiquadFilter.md#process_buffer)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadFilter};

fn demo() -> f32 {
    let mut filter = BiquadFilter::new(BiquadConfig::low_pass(1_500.0, 0.7071), 48_000);
    let mut samples = [0.5f32, 0.25, -0.25, -0.5];
    filter.process_buffer(&mut samples);
    samples.first().copied().unwrap_or(0.0)
}
```
