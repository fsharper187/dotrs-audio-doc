[サンプル集トップ](../../index.md) > [mixer](../index.md) > BusConfig ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/BusConfig.md)

# BusConfig コード例

## new

[仕様を見る](../../../docs/mixer/types/BusConfig.md#new)

```rust
use dotrs_audio::BusConfig;

pub const DEFAULT_BUS_CONFIG: BusConfig = BusConfig::new();
```

## with_gain

[仕様を見る](../../../docs/mixer/types/BusConfig.md#with_gain)

```rust
use dotrs_audio::BusConfig;

pub const fn make_bgm_config() -> BusConfig {
    BusConfig::new().with_gain(0.75f32)
}
```

## with_pan

[仕様を見る](../../../docs/mixer/types/BusConfig.md#with_pan)

```rust
use dotrs_audio::BusConfig;

pub fn make_left_biased_config() -> BusConfig {
    BusConfig::new().with_pan(-0.25f32)
}
```

## with_muted

[仕様を見る](../../../docs/mixer/types/BusConfig.md#with_muted)

```rust
use dotrs_audio::BusConfig;

pub const fn make_muted_config() -> BusConfig {
    BusConfig::new().with_muted(true)
}
```

## with_pitch_scale

[仕様を見る](../../../docs/mixer/types/BusConfig.md#with_pitch_scale)

```rust
use dotrs_audio::BusConfig;

pub const fn make_half_speed_pitch_config() -> BusConfig {
    BusConfig::new().with_pitch_scale(0.5f32)
}
```

## gain

[仕様を見る](../../../docs/mixer/types/BusConfig.md#gain)

```rust
use dotrs_audio::BusConfig;

pub const fn read_gain(config: &BusConfig) -> f32 {
    config.gain()
}
```

## pan

[仕様を見る](../../../docs/mixer/types/BusConfig.md#pan)

```rust
use dotrs_audio::BusConfig;

pub const fn read_pan(config: &BusConfig) -> f32 {
    config.pan()
}
```

## is_muted

[仕様を見る](../../../docs/mixer/types/BusConfig.md#is_muted)

```rust
use dotrs_audio::BusConfig;

pub const fn check_is_muted(config: &BusConfig) -> bool {
    config.is_muted()
}
```

## muted

[仕様を見る](../../../docs/mixer/types/BusConfig.md#muted)

```rust
use dotrs_audio::BusConfig;

pub const fn read_muted_flag(config: &BusConfig) -> bool {
    config.muted()
}
```

## pitch_scale

[仕様を見る](../../../docs/mixer/types/BusConfig.md#pitch_scale)

```rust
use dotrs_audio::BusConfig;

pub const fn read_pitch_scale(config: &BusConfig) -> f32 {
    config.pitch_scale()
}
```
