[サンプル集トップ](../index.md) > [synth](./index.md) > AdsrEnvelope ｜ [仕様リファレンスへ戻る](../../docs/synth/AdsrEnvelope.md)

# AdsrEnvelope コード例

## new

[仕様を見る](../../docs/synth/AdsrEnvelope.md#new)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> u32 {
    let env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.sample_rate()
}
```

## config

[仕様を見る](../../docs/synth/AdsrEnvelope.md#config)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> f32 {
    let env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.config().sustain_level()
}
```

## set_config

[仕様を見る](../../docs/synth/AdsrEnvelope.md#set_config)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> f32 {
    let mut env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.set_config(AdsrConfig::new().with_sustain_level(0.5));
    env.config().sustain_level()
}
```

## sample_rate

[仕様を見る](../../docs/synth/AdsrEnvelope.md#sample_rate)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> u32 {
    let env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.sample_rate()
}
```

## set_sample_rate

[仕様を見る](../../docs/synth/AdsrEnvelope.md#set_sample_rate)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> u32 {
    let mut env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.set_sample_rate(44_100);
    env.sample_rate()
}
```

## note_on

[仕様を見る](../../docs/synth/AdsrEnvelope.md#note_on)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope, AdsrStage};

fn demo() -> AdsrStage {
    let mut env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.note_on();
    env.stage()
}
```

## note_off

[仕様を見る](../../docs/synth/AdsrEnvelope.md#note_off)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope, AdsrStage};

fn demo() -> AdsrStage {
    let mut env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.note_on();
    let _ = env.next_level();
    env.note_off();
    env.stage()
}
```

## reset

[仕様を見る](../../docs/synth/AdsrEnvelope.md#reset)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> bool {
    let mut env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.note_on();
    env.reset();
    env.is_active()
}
```

## stage

[仕様を見る](../../docs/synth/AdsrEnvelope.md#stage)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope, AdsrStage};

fn demo() -> AdsrStage {
    let env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.stage()
}
```

## current_level

[仕様を見る](../../docs/synth/AdsrEnvelope.md#current_level)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> f32 {
    let mut env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.note_on();
    let _ = env.next_level();
    env.current_level()
}
```

## is_active

[仕様を見る](../../docs/synth/AdsrEnvelope.md#is_active)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> bool {
    let env = AdsrEnvelope::new(AdsrConfig::new(), 48_000);
    env.is_active()
}
```

## next_level

[仕様を見る](../../docs/synth/AdsrEnvelope.md#next_level)

```rust
use dotrs_audio::synth::{AdsrConfig, AdsrEnvelope};

fn demo() -> f32 {
    let mut env = AdsrEnvelope::new(
        AdsrConfig::new().with_sustain_hold_secs(Some(0.0)),
        48_000,
    );
    env.note_on();
    env.next_level()
}
```
