[サンプル集トップ](../../index.md) > [synth](../index.md) > AdsrTypes ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/AdsrTypes.md)

# AdsrTypes コード例

## new

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#new)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().sustain_level()
}
```

## with_attack_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_attack_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().with_attack_secs(0.015).attack_secs()
}
```

## with_decay_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_decay_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().with_decay_secs(0.12).decay_secs()
}
```

## with_sustain_level

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_sustain_level)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().with_sustain_level(0.5).sustain_level()
}
```

## with_release_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_release_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().with_release_secs(0.2).release_secs()
}
```

## with_sustain_hold_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_sustain_hold_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> Option<f32> {
    AdsrConfig::new()
        .with_sustain_hold_secs(Some(0.0))
        .sustain_hold_secs()
}
```

## with_curve

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_curve)

```rust
use dotrs_audio::synth::{AdsrConfig, EnvelopeCurve};

fn demo() -> EnvelopeCurve {
    AdsrConfig::new()
        .with_curve(EnvelopeCurve::Exponential)
        .curve()
}
```

## with_retrigger_mode

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#with_retrigger_mode)

```rust
use dotrs_audio::synth::{AdsrConfig, RetriggerMode};

fn demo() -> RetriggerMode {
    AdsrConfig::new()
        .with_retrigger_mode(RetriggerMode::ResetToZero)
        .retrigger_mode()
}
```

## attack_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#attack_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().attack_secs()
}
```

## decay_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#decay_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().decay_secs()
}
```

## sustain_level

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#sustain_level)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().sustain_level()
}
```

## release_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#release_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> f32 {
    AdsrConfig::new().release_secs()
}
```

## sustain_hold_secs

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#sustain_hold_secs)

```rust
use dotrs_audio::synth::AdsrConfig;

fn demo() -> Option<f32> {
    AdsrConfig::new().sustain_hold_secs()
}
```

## curve

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#curve)

```rust
use dotrs_audio::synth::{AdsrConfig, EnvelopeCurve};

fn demo() -> EnvelopeCurve {
    AdsrConfig::new().curve()
}
```

## retrigger_mode

[仕様を見る](../../../docs/synth/types/AdsrTypes.md#retrigger_mode)

```rust
use dotrs_audio::synth::{AdsrConfig, RetriggerMode};

fn demo() -> RetriggerMode {
    AdsrConfig::new().retrigger_mode()
}
```
