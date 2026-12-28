[サンプル集トップ](../../index.md) > [mixer](../index.md) > MasterLimiterTypes ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/MasterLimiterTypes.md)

# MasterLimiterTypes コード例

## new

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#new)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const DEFAULT_LIMITER_CONFIG: MasterLimiterConfig = MasterLimiterConfig::new();
```

## with_enabled

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#with_enabled)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn disabled_limiter_config() -> MasterLimiterConfig {
    MasterLimiterConfig::new().with_enabled(false)
}
```

## with_threshold

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#with_threshold)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn tight_threshold_config() -> MasterLimiterConfig {
    MasterLimiterConfig::new().with_threshold(0.75f32)
}
```

## with_ceiling

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#with_ceiling)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn headroom_ceiling_config() -> MasterLimiterConfig {
    MasterLimiterConfig::new().with_ceiling(0.95f32)
}
```

## with_attack_secs

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#with_attack_secs)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn fast_attack_config() -> MasterLimiterConfig {
    MasterLimiterConfig::new().with_attack_secs(0.0002f32)
}
```

## with_release_secs

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#with_release_secs)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn smooth_release_config() -> MasterLimiterConfig {
    MasterLimiterConfig::new().with_release_secs(0.120f32)
}
```

## is_enabled

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#is_enabled)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn check_enabled(config: &MasterLimiterConfig) -> bool {
    config.is_enabled()
}
```

## threshold

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#threshold)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn read_threshold(config: &MasterLimiterConfig) -> f32 {
    config.threshold()
}
```

## ceiling

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#ceiling)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn read_ceiling(config: &MasterLimiterConfig) -> f32 {
    config.ceiling()
}
```

## attack_secs

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#attack_secs)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn read_attack_secs(config: &MasterLimiterConfig) -> f32 {
    config.attack_secs()
}
```

## release_secs

[仕様を見る](../../../docs/mixer/types/MasterLimiterTypes.md#release_secs)

```rust
use dotrs_audio::MasterLimiterConfig;

pub const fn read_release_secs(config: &MasterLimiterConfig) -> f32 {
    config.release_secs()
}
```
