[サンプル集トップ](../../index.md) > [output](../index.md) > DeviceFallbackPolicy ｜ [仕様リファレンスへ戻る](../../../docs/output/types/DeviceFallbackPolicy.md)

# DeviceFallbackPolicy コード例

## basic_usage

[仕様を見る](../../../docs/output/types/DeviceFallbackPolicy.md)

`DeviceFallbackPolicy` をパターンマッチで判定し、`AudioOutputOptions` へ指定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DeviceFallbackPolicy, OutputTarget};

pub const fn describe_fallback(policy: DeviceFallbackPolicy) -> &'static str {
    match policy {
        DeviceFallbackPolicy::ReturnError => "return_error",
        DeviceFallbackPolicy::FallbackToNull => "fallback_to_null",
    }
}

pub const fn resilient_hardware_options() -> AudioOutputOptions {
    AudioOutputOptions::new()
        .with_target(OutputTarget::Hardware)
        .with_fallback_policy(DeviceFallbackPolicy::FallbackToNull)
}
```
