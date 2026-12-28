[サンプル集トップ](../../index.md) > [capture](../index.md) > LinuxCaptureOptions ｜ [仕様リファレンスへ戻る](../../../docs/capture/types/LinuxCaptureOptions.md)

# `LinuxCaptureOptions` コード例

## new

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#new)

```rust
use dotrs_audio::LinuxCaptureOptions;

fn default_linux_options() -> LinuxCaptureOptions {
    LinuxCaptureOptions::new()
}
```

## with_backend

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#with_backend)

```rust
use dotrs_audio::{LinuxBackendPolicy, LinuxCaptureOptions};

fn prefer_alsa() -> LinuxCaptureOptions {
    LinuxCaptureOptions::new().with_backend(LinuxBackendPolicy::AlsaThenPulse)
}
```

## with_drive_mode_override

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#with_drive_mode_override)

```rust
use dotrs_audio::{DriveMode, LinuxCaptureOptions};

fn override_drive() -> LinuxCaptureOptions {
    LinuxCaptureOptions::new().with_drive_mode_override(DriveMode::Polling)
}
```

## clear_drive_mode_override

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#clear_drive_mode_override)

```rust
use dotrs_audio::{DriveMode, LinuxCaptureOptions};

fn clear_drive() -> LinuxCaptureOptions {
    LinuxCaptureOptions::new()
        .with_drive_mode_override(DriveMode::Polling)
        .clear_drive_mode_override()
}
```

## with_capture_mode_override

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#with_capture_mode_override)

```rust
use dotrs_audio::{CaptureMode, LinuxCaptureOptions};

fn override_capture_mode() -> LinuxCaptureOptions {
    LinuxCaptureOptions::new().with_capture_mode_override(CaptureMode::Loopback)
}
```

## clear_capture_mode_override

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#clear_capture_mode_override)

```rust
use dotrs_audio::{CaptureMode, LinuxCaptureOptions};

fn clear_capture_mode() -> LinuxCaptureOptions {
    LinuxCaptureOptions::new()
        .with_capture_mode_override(CaptureMode::Loopback)
        .clear_capture_mode_override()
}
```

## backend

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#backend)

```rust
use dotrs_audio::{LinuxBackendPolicy, LinuxCaptureOptions};

fn read_backend(opts: &LinuxCaptureOptions) -> LinuxBackendPolicy {
    opts.backend()
}
```

## drive_mode_override

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#drive_mode_override)

```rust
use dotrs_audio::{DriveMode, LinuxCaptureOptions};

fn read_drive_override(opts: &LinuxCaptureOptions) -> Option<DriveMode> {
    opts.drive_mode_override()
}
```

## capture_mode_override

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#capture_mode_override)

```rust
use dotrs_audio::{CaptureMode, LinuxCaptureOptions};

fn read_capture_override(opts: &LinuxCaptureOptions) -> Option<CaptureMode> {
    opts.capture_mode_override()
}
```

## effective_drive_mode

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#effective_drive_mode)

```rust
use dotrs_audio::{DriveMode, LinuxCaptureOptions};

fn resolve_drive(opts: &LinuxCaptureOptions) -> DriveMode {
    opts.effective_drive_mode(DriveMode::EventAsync)
}
```

## effective_capture_mode

[仕様を見る](../../../docs/capture/types/LinuxCaptureOptions.md#effective_capture_mode)

```rust
use dotrs_audio::{CaptureMode, LinuxCaptureOptions};

fn resolve_capture_mode(opts: &LinuxCaptureOptions) -> CaptureMode {
    opts.effective_capture_mode(CaptureMode::Microphone)
}
```
