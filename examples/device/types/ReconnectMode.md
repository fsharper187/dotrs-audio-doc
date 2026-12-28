[サンプル集トップ](../../index.md) > [device](../index.md) > ReconnectMode ｜ [仕様リファレンスへ戻る](../../../docs/device/types/ReconnectMode.md)

# `ReconnectMode` コード例

## basic_usage

[仕様を見る](../../../docs/device/types/ReconnectMode.md)

`ReconnectMode` の全 4 バリアントを分岐し、`ReconnectPolicy` に適用する例です。

```rust
use dotrs_audio::{ReconnectMode, ReconnectPolicy};

fn mode_label(mode: ReconnectMode) -> &'static str {
    match mode {
        ReconnectMode::Disabled => "disabled",
        ReconnectMode::SameDevice => "same-device",
        ReconnectMode::SameDeviceThenDefault => "same-device-then-default",
        ReconnectMode::SystemDefaultOnly => "system-default-only",
    }
}

fn policy_for_mode(mode: ReconnectMode) -> (ReconnectPolicy, &'static str) {
    let policy = ReconnectPolicy::new().with_mode(mode);
    (policy, mode_label(policy.mode()))
}
```
