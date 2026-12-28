[サンプル集トップ](../../index.md) > [output](../index.md) > WindowsOutputOptions ｜ [仕様リファレンスへ戻る](../../../docs/output/types/WindowsOutputOptions.md)

# WindowsOutputOptions コード例

非 Windows 環境を含む全 OS ターゲットで常時コンパイル可能な `WindowsOutputOptions` の各メソッド使用例です。

## new

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

既定値（WASAPI / 共有モード / 上書きなし）で構築する例です。

```rust
use dotrs_audio::WindowsOutputOptions;

pub const fn default_windows_options() -> WindowsOutputOptions {
    WindowsOutputOptions::new()
}
```

## with_backend

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

Windows バックエンドに `WindowsBackend::Wasapi` を明示指定する例です。

```rust
use dotrs_audio::{WindowsBackend, WindowsOutputOptions};

pub const fn wasapi_options() -> WindowsOutputOptions {
    WindowsOutputOptions::new().with_backend(WindowsBackend::Wasapi)
}
```

## with_share_mode

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

排他モード（`ShareMode::Exclusive`）を指定する例です。

```rust
use dotrs_audio::{ShareMode, WindowsOutputOptions};

pub const fn exclusive_options() -> WindowsOutputOptions {
    WindowsOutputOptions::new().with_share_mode(ShareMode::Exclusive)
}
```

## with_drive_mode_override

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

Windows 向けの駆動モードを `DriveMode::Polling` で上書きする例です。

```rust
use dotrs_audio::{DriveMode, WindowsOutputOptions};

pub const fn polling_override() -> WindowsOutputOptions {
    WindowsOutputOptions::new().with_drive_mode_override(DriveMode::Polling)
}
```

## clear_drive_mode_override

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

設定済みの駆動モード上書きを解除して `None` に戻す例です。

```rust
use dotrs_audio::{DriveMode, WindowsOutputOptions};

pub const fn cleared_drive_override() -> WindowsOutputOptions {
    WindowsOutputOptions::new()
        .with_drive_mode_override(DriveMode::Polling)
        .clear_drive_mode_override()
}
```

## with_exclusive_period_micros

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

排他モード時の目標バッファ周期を 5,000 マイクロ秒（5 ms）に設定する例です。

```rust
use dotrs_audio::{ShareMode, WindowsOutputOptions};

pub const fn low_latency_exclusive() -> WindowsOutputOptions {
    WindowsOutputOptions::new()
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_period_micros(5_000)
}
```

## clear_exclusive_period_micros

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

排他モード時の目標バッファ周期指定を解除する例です。

```rust
use dotrs_audio::WindowsOutputOptions;

pub const fn reset_exclusive_period() -> WindowsOutputOptions {
    WindowsOutputOptions::new()
        .with_exclusive_period_micros(5_000)
        .clear_exclusive_period_micros()
}
```

## with_exclusive_fallback_to_shared

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

排他モード初期化に失敗した場合に共有モードへ自動退避させる例です。

```rust
use dotrs_audio::{ShareMode, WindowsOutputOptions};

pub const fn exclusive_with_fallback() -> WindowsOutputOptions {
    WindowsOutputOptions::new()
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_fallback_to_shared(true)
}
```

## backend

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

設定中の `WindowsBackend` を読み出す例です。

```rust
use dotrs_audio::{WindowsBackend, WindowsOutputOptions};

pub const fn current_backend(opts: &WindowsOutputOptions) -> WindowsBackend {
    opts.backend()
}
```

## share_mode

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

設定中の `ShareMode` を読み出す例です。

```rust
use dotrs_audio::{ShareMode, WindowsOutputOptions};

pub const fn current_share_mode(opts: &WindowsOutputOptions) -> ShareMode {
    opts.share_mode()
}
```

## drive_mode_override

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

駆動モードの上書き設定を取得する例です。

```rust
use dotrs_audio::{DriveMode, WindowsOutputOptions};

pub const fn read_override(opts: &WindowsOutputOptions) -> Option<DriveMode> {
    opts.drive_mode_override()
}
```

## exclusive_period_micros

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

排他モード目標バッファ周期（マイクロ秒）を取得する例です。

```rust
use dotrs_audio::WindowsOutputOptions;

pub const fn read_period_micros(opts: &WindowsOutputOptions) -> Option<u32> {
    opts.exclusive_period_micros()
}
```

## exclusive_fallback_to_shared

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

排他モード失敗時の共有モード自動退避フラグを取得する例です。

```rust
use dotrs_audio::WindowsOutputOptions;

pub const fn allows_shared_fallback(opts: &WindowsOutputOptions) -> bool {
    opts.exclusive_fallback_to_shared()
}
```

## effective_drive_mode

[仕様を見る](../../../docs/output/types/WindowsOutputOptions.md)

共通既定駆動モードと上書き設定から実効駆動モードを解決する例です。

```rust
use dotrs_audio::{DriveMode, WindowsOutputOptions};

pub const fn resolve_windows_mode(default_mode: DriveMode) -> DriveMode {
    let opts = WindowsOutputOptions::new().with_drive_mode_override(DriveMode::Polling);
    opts.effective_drive_mode(default_mode)
}
```
