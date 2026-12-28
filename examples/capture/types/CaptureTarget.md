[サンプル集トップ](../../index.md) > [capture](../index.md) > CaptureTarget ｜ [仕様リファレンスへ戻る](../../../docs/capture/types/CaptureTarget.md)

# `CaptureTarget` コード例

## basic_usage

[仕様を見る](../../../docs/capture/types/CaptureTarget.md)

`CaptureTarget` の全 3 バリアント（`Hardware` / `Memory` / `Null`）を切り替える例です。

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureTarget};

fn describe_target(target: CaptureTarget) -> &'static str {
    match target {
        CaptureTarget::Hardware => "hardware",
        CaptureTarget::Memory => "memory",
        CaptureTarget::Null => "null",
    }
}

fn build_for_target(target: CaptureTarget) -> (AudioCaptureOptions, &'static str) {
    let opts = AudioCaptureOptions::new().with_target(target);
    (opts, describe_target(target))
}
```
