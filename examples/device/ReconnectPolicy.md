[サンプル集トップ](../index.md) > [device](./index.md) > ReconnectPolicy ｜ [仕様リファレンスへ戻る](../../docs/device/ReconnectPolicy.md)

# `ReconnectPolicy` コード例

## new

[仕様を見る](../../docs/device/ReconnectPolicy.md#new)

```rust
use dotrs_audio::ReconnectPolicy;

fn disabled_policy() -> ReconnectPolicy {
    ReconnectPolicy::new()
}
```

## same_or_default

[仕様を見る](../../docs/device/ReconnectPolicy.md#same_or_default)

```rust
use dotrs_audio::ReconnectPolicy;

fn preset_same_or_default() -> ReconnectPolicy {
    ReconnectPolicy::same_or_default()
}
```

## same_device

[仕様を見る](../../docs/device/ReconnectPolicy.md#same_device)

```rust
use dotrs_audio::ReconnectPolicy;

fn preset_same_device() -> ReconnectPolicy {
    ReconnectPolicy::same_device()
}
```

## system_default

[仕様を見る](../../docs/device/ReconnectPolicy.md#system_default)

```rust
use dotrs_audio::ReconnectPolicy;

fn preset_system_default() -> ReconnectPolicy {
    ReconnectPolicy::system_default()
}
```

## with_mode

[仕様を見る](../../docs/device/ReconnectPolicy.md#with_mode)

```rust
use dotrs_audio::{ReconnectMode, ReconnectPolicy};

fn set_mode() -> ReconnectPolicy {
    ReconnectPolicy::new().with_mode(ReconnectMode::SameDeviceThenDefault)
}
```

## with_max_attempts

[仕様を見る](../../docs/device/ReconnectPolicy.md#with_max_attempts)

```rust
use dotrs_audio::ReconnectPolicy;

fn set_max_attempts() -> ReconnectPolicy {
    ReconnectPolicy::same_device().with_max_attempts(10)
}
```

## with_retry_interval_ms

[仕様を見る](../../docs/device/ReconnectPolicy.md#with_retry_interval_ms)

```rust
use dotrs_audio::ReconnectPolicy;

fn set_immediate_retry() -> ReconnectPolicy {
    ReconnectPolicy::same_device().with_retry_interval_ms(0)
}
```

## with_exhausted_fallback

[仕様を見る](../../docs/device/ReconnectPolicy.md#with_exhausted_fallback)

```rust
use dotrs_audio::{DeviceFallbackPolicy, ReconnectPolicy};

fn fallback_on_exhausted() -> ReconnectPolicy {
    ReconnectPolicy::same_or_default()
        .with_exhausted_fallback(DeviceFallbackPolicy::FallbackToNull)
}
```

## mode

[仕様を見る](../../docs/device/ReconnectPolicy.md#mode)

```rust
use dotrs_audio::{ReconnectMode, ReconnectPolicy};

fn read_mode(policy: &ReconnectPolicy) -> ReconnectMode {
    policy.mode()
}
```

## max_attempts

[仕様を見る](../../docs/device/ReconnectPolicy.md#max_attempts)

```rust
use dotrs_audio::ReconnectPolicy;

fn read_max_attempts(policy: &ReconnectPolicy) -> u32 {
    policy.max_attempts()
}
```

## retry_interval_ms

[仕様を見る](../../docs/device/ReconnectPolicy.md#retry_interval_ms)

```rust
use dotrs_audio::ReconnectPolicy;

fn read_interval(policy: &ReconnectPolicy) -> u32 {
    policy.retry_interval_ms()
}
```

## exhausted_fallback

[仕様を見る](../../docs/device/ReconnectPolicy.md#exhausted_fallback)

```rust
use dotrs_audio::{DeviceFallbackPolicy, ReconnectPolicy};

fn read_fallback(policy: &ReconnectPolicy) -> DeviceFallbackPolicy {
    policy.exhausted_fallback()
}
```

## is_enabled

[仕様を見る](../../docs/device/ReconnectPolicy.md#is_enabled)

```rust
use dotrs_audio::ReconnectPolicy;

fn check_enabled(policy: &ReconnectPolicy) -> bool {
    policy.is_enabled()
}
```
