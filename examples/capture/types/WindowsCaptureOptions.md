[サンプル集トップ](../../index.md) > [capture](../index.md) > WindowsCaptureOptions ｜ [仕様リファレンスへ戻る](../../../docs/capture/types/WindowsCaptureOptions.md)

# `WindowsCaptureOptions` コード例

## new

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#new)

```rust
use dotrs_audio::WindowsCaptureOptions;

fn default_win_options() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new()
}
```

## with_backend

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#with_backend)

```rust
use dotrs_audio::{WindowsBackend, WindowsCaptureOptions};

fn set_backend() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new().with_backend(WindowsBackend::Wasapi)
}
```

## with_share_mode

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#with_share_mode)

```rust
use dotrs_audio::{ShareMode, WindowsCaptureOptions};

fn set_exclusive() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new().with_share_mode(ShareMode::Exclusive)
}
```

## with_drive_mode_override

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#with_drive_mode_override)

```rust
use dotrs_audio::{DriveMode, WindowsCaptureOptions};

fn override_drive() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new().with_drive_mode_override(DriveMode::Polling)
}
```

## clear_drive_mode_override

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#clear_drive_mode_override)

```rust
use dotrs_audio::{DriveMode, WindowsCaptureOptions};

fn clear_drive() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new()
        .with_drive_mode_override(DriveMode::Polling)
        .clear_drive_mode_override()
}
```

## with_capture_mode_override

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#with_capture_mode_override)

```rust
use dotrs_audio::{CaptureMode, WindowsCaptureOptions};

fn override_capture_mode() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new().with_capture_mode_override(CaptureMode::Loopback)
}
```

## clear_capture_mode_override

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#clear_capture_mode_override)

```rust
use dotrs_audio::{CaptureMode, WindowsCaptureOptions};

fn clear_capture_mode() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new()
        .with_capture_mode_override(CaptureMode::Loopback)
        .clear_capture_mode_override()
}
```

## with_exclusive_period_micros

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#with_exclusive_period_micros)

```rust
use dotrs_audio::{ShareMode, WindowsCaptureOptions};

fn set_period() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new()
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_period_micros(5_000)
}
```

## clear_exclusive_period_micros

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#clear_exclusive_period_micros)

```rust
use dotrs_audio::WindowsCaptureOptions;

fn clear_period() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new()
        .with_exclusive_period_micros(5_000)
        .clear_exclusive_period_micros()
}
```

## with_exclusive_fallback_to_shared

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#with_exclusive_fallback_to_shared)

```rust
use dotrs_audio::{ShareMode, WindowsCaptureOptions};

fn allow_shared_fallback() -> WindowsCaptureOptions {
    WindowsCaptureOptions::new()
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_fallback_to_shared(true)
}
```

## backend

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#backend)

```rust
use dotrs_audio::{WindowsBackend, WindowsCaptureOptions};

fn read_backend(opts: &WindowsCaptureOptions) -> WindowsBackend {
    opts.backend()
}
```

## share_mode

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#share_mode)

```rust
use dotrs_audio::{ShareMode, WindowsCaptureOptions};

fn read_share_mode(opts: &WindowsCaptureOptions) -> ShareMode {
    opts.share_mode()
}
```

## drive_mode_override

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#drive_mode_override)

```rust
use dotrs_audio::{DriveMode, WindowsCaptureOptions};

fn read_drive_override(opts: &WindowsCaptureOptions) -> Option<DriveMode> {
    opts.drive_mode_override()
}
```

## capture_mode_override

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#capture_mode_override)

```rust
use dotrs_audio::{CaptureMode, WindowsCaptureOptions};

fn read_capture_override(opts: &WindowsCaptureOptions) -> Option<CaptureMode> {
    opts.capture_mode_override()
}
```

## exclusive_period_micros

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#exclusive_period_micros)

```rust
use dotrs_audio::WindowsCaptureOptions;

fn read_period(opts: &WindowsCaptureOptions) -> Option<u32> {
    opts.exclusive_period_micros()
}
```

## exclusive_fallback_to_shared

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#exclusive_fallback_to_shared)

```rust
use dotrs_audio::WindowsCaptureOptions;

fn read_fallback(opts: &WindowsCaptureOptions) -> bool {
    opts.exclusive_fallback_to_shared()
}
```

## effective_drive_mode

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#effective_drive_mode)

```rust
use dotrs_audio::{DriveMode, WindowsCaptureOptions};

fn resolve_drive(opts: &WindowsCaptureOptions) -> DriveMode {
    opts.effective_drive_mode(DriveMode::EventAsync)
}
```

## effective_capture_mode

[仕様を見る](../../../docs/capture/types/WindowsCaptureOptions.md#effective_capture_mode)

```rust
use dotrs_audio::{CaptureMode, WindowsCaptureOptions};

fn resolve_capture_mode(opts: &WindowsCaptureOptions) -> CaptureMode {
    opts.effective_capture_mode(CaptureMode::Microphone)
}
```
