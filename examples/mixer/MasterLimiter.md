[サンプル集トップ](../index.md) > [mixer](./index.md) > MasterLimiter ｜ [仕様リファレンスへ戻る](../../docs/mixer/MasterLimiter.md)

# MasterLimiter コード例

## new

[仕様を見る](../../docs/mixer/MasterLimiter.md#new)

```rust
use dotrs_audio::{MasterLimiter, MasterLimiterConfig};

pub fn build_limiter(sample_rate: u32) -> MasterLimiter {
    MasterLimiter::new(MasterLimiterConfig::new(), sample_rate)
}
```

## config

[仕様を見る](../../docs/mixer/MasterLimiter.md#config)

```rust
use dotrs_audio::{MasterLimiter, MasterLimiterConfig};

pub const fn read_limiter_config(limiter: &MasterLimiter) -> MasterLimiterConfig {
    limiter.config()
}
```

## set_config

[仕様を見る](../../docs/mixer/MasterLimiter.md#set_config)

```rust
use dotrs_audio::{MasterLimiter, MasterLimiterConfig};

pub fn apply_tight_limiter(limiter: &mut MasterLimiter) {
    let cfg = MasterLimiterConfig::new()
        .with_threshold(0.75f32)
        .with_ceiling(0.95f32);
    limiter.set_config(cfg);
}
```

## set_enabled

[仕様を見る](../../docs/mixer/MasterLimiter.md#set_enabled)

```rust
use dotrs_audio::MasterLimiter;

pub fn toggle_limiter(limiter: &mut MasterLimiter, enabled: bool) {
    limiter.set_enabled(enabled);
}
```

## is_enabled

[仕様を見る](../../docs/mixer/MasterLimiter.md#is_enabled)

```rust
use dotrs_audio::MasterLimiter;

pub const fn check_limiter_enabled(limiter: &MasterLimiter) -> bool {
    limiter.is_enabled()
}
```

## reset

[仕様を見る](../../docs/mixer/MasterLimiter.md#reset)

```rust
use dotrs_audio::MasterLimiter;

pub fn reset_limiter(limiter: &mut MasterLimiter) {
    limiter.reset();
}
```

## current_gain_reduction

[仕様を見る](../../docs/mixer/MasterLimiter.md#current_gain_reduction)

```rust
use dotrs_audio::MasterLimiter;

pub const fn read_gain_reduction(limiter: &MasterLimiter) -> f32 {
    limiter.current_gain_reduction()
}
```

## process_frame

[仕様を見る](../../docs/mixer/MasterLimiter.md#process_frame)

```rust
use dotrs_audio::{MasterLimiter, SoftClipMode};

pub fn limit_stereo_frame(limiter: &mut MasterLimiter, left: f32, right: f32) -> (f32, f32) {
    limiter.process_frame(left, right, SoftClipMode::PolynomialCubic)
}
```
