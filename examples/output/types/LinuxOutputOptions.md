[サンプル集トップ](../../index.md) > [output](../index.md) > LinuxOutputOptions ｜ [仕様リファレンスへ戻る](../../../docs/output/types/LinuxOutputOptions.md)

# LinuxOutputOptions コード例

非 Linux 環境を含む全 OS ターゲットで常時コンパイル可能な `LinuxOutputOptions` の各メソッド使用例です。

## new

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

既定値（`PulseThenAlsa` / 駆動モード上書きなし）で構築する例です。

```rust
use dotrs_audio::LinuxOutputOptions;

pub const fn default_linux_options() -> LinuxOutputOptions {
    LinuxOutputOptions::new()
}
```

## with_backend

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

Linux バックエンド選択方針に `LinuxBackendPolicy::AlsaThenPulse` を指定する例です。

```rust
use dotrs_audio::{LinuxBackendPolicy, LinuxOutputOptions};

pub const fn prefer_alsa_options() -> LinuxOutputOptions {
    LinuxOutputOptions::new().with_backend(LinuxBackendPolicy::AlsaThenPulse)
}
```

## with_drive_mode_override

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

Linux 向けの駆動モードを `DriveMode::Polling` で上書きする例です。

```rust
use dotrs_audio::{DriveMode, LinuxOutputOptions};

pub const fn polling_override() -> LinuxOutputOptions {
    LinuxOutputOptions::new().with_drive_mode_override(DriveMode::Polling)
}
```

## clear_drive_mode_override

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

設定済みの駆動モード上書きを解除して `None` に戻す例です。

```rust
use dotrs_audio::{DriveMode, LinuxOutputOptions};

pub const fn cleared_drive_override() -> LinuxOutputOptions {
    LinuxOutputOptions::new()
        .with_drive_mode_override(DriveMode::Polling)
        .clear_drive_mode_override()
}
```

## backend

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

設定中の `LinuxBackendPolicy` を読み出す例です。

```rust
use dotrs_audio::{LinuxBackendPolicy, LinuxOutputOptions};

pub const fn current_policy(opts: &LinuxOutputOptions) -> LinuxBackendPolicy {
    opts.backend()
}
```

## drive_mode_override

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

駆動モードの上書き設定を取得する例です。

```rust
use dotrs_audio::{DriveMode, LinuxOutputOptions};

pub const fn read_override(opts: &LinuxOutputOptions) -> Option<DriveMode> {
    opts.drive_mode_override()
}
```

## effective_drive_mode

[仕様を見る](../../../docs/output/types/LinuxOutputOptions.md)

共通既定駆動モードと上書き設定から実効駆動モードを解決する例です。

```rust
use dotrs_audio::{DriveMode, LinuxOutputOptions};

pub const fn resolve_linux_mode(default_mode: DriveMode) -> DriveMode {
    let opts = LinuxOutputOptions::new().with_drive_mode_override(DriveMode::Polling);
    opts.effective_drive_mode(default_mode)
}
```
