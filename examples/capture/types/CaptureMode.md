[サンプル集トップ](../../index.md) > [capture](../index.md) > CaptureMode ｜ [仕様リファレンスへ戻る](../../../docs/capture/types/CaptureMode.md)

# `CaptureMode` コード例

## basic_usage

[仕様を見る](../../../docs/capture/types/CaptureMode.md)

`CaptureMode` の全 2 バリアント（`Microphone` / `Loopback`）を指定・分岐する例です。

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureMode};

fn mode_label(mode: CaptureMode) -> &'static str {
    match mode {
        CaptureMode::Microphone => "microphone",
        CaptureMode::Loopback => "loopback",
    }
}

fn configure_modes() -> (AudioCaptureOptions, AudioCaptureOptions) {
    let mic = AudioCaptureOptions::new().with_capture_mode(CaptureMode::Microphone);
    let loopback = AudioCaptureOptions::new().with_capture_mode(CaptureMode::Loopback);
    let _ = mode_label(mic.capture_mode());
    let _ = mode_label(loopback.capture_mode());
    (mic, loopback)
}
```
