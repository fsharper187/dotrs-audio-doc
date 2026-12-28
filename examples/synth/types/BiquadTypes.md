[サンプル集トップ](../../index.md) > [synth](../index.md) > BiquadTypes ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/BiquadTypes.md)

# BiquadTypes コード例

## new

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#new)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadMode};

fn demo() -> BiquadMode {
    BiquadConfig::new().mode()
}
```

## low_pass

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#low_pass)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::low_pass(1_200.0, 0.7071).cutoff_hz()
}
```

## high_pass

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#high_pass)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::high_pass(240.0, 0.8).cutoff_hz()
}
```

## band_pass

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#band_pass)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::band_pass(800.0, 1.5).q()
}
```

## with_mode

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#with_mode)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadMode};

fn demo() -> BiquadMode {
    BiquadConfig::new().with_mode(BiquadMode::LowPass).mode()
}
```

## with_cutoff_hz

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#with_cutoff_hz)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::new().with_cutoff_hz(2_000.0).cutoff_hz()
}
```

## with_q

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#with_q)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::new().with_q(2.0).q()
}
```

## mode

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#mode)

```rust
use dotrs_audio::synth::{BiquadConfig, BiquadMode};

fn demo() -> BiquadMode {
    BiquadConfig::new().mode()
}
```

## cutoff_hz

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#cutoff_hz)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::new().cutoff_hz()
}
```

## q

[仕様を見る](../../../docs/synth/types/BiquadTypes.md#q)

```rust
use dotrs_audio::synth::BiquadConfig;

fn demo() -> f32 {
    BiquadConfig::new().q()
}
```
