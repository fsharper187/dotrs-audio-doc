[サンプル集トップ](../../index.md) > [capture](../index.md) > CaptureOverflowPolicy ｜ [仕様リファレンスへ戻る](../../../docs/capture/types/CaptureOverflowPolicy.md)

# `CaptureOverflowPolicy` コード例

## basic_usage

[仕様を見る](../../../docs/capture/types/CaptureOverflowPolicy.md)

`CaptureOverflowPolicy::DropNewest` を指定して録音オプションを構成する例です。

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureOverflowPolicy};

fn policy_label(policy: CaptureOverflowPolicy) -> &'static str {
    match policy {
        CaptureOverflowPolicy::DropNewest => "drop-newest",
    }
}

fn configure_overflow_policy() -> (AudioCaptureOptions, &'static str) {
    let policy = CaptureOverflowPolicy::DropNewest;
    let opts = AudioCaptureOptions::new().with_overflow_policy(policy);
    (opts, policy_label(opts.overflow_policy()))
}
```
