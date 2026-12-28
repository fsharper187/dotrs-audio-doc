[サンプル集トップ](../../index.md) > [output](../index.md) > WindowsBackend ｜ [仕様リファレンスへ戻る](../../../docs/output/types/WindowsBackend.md)

# WindowsBackend コード例

## basic_usage

[仕様を見る](../../../docs/output/types/WindowsBackend.md)

`WindowsBackend` を `WindowsOutputOptions` へ指定し、パターンマッチで識別する例です。

```rust
use dotrs_audio::{AudioOutputOptions, WindowsBackend, WindowsOutputOptions};

pub const fn describe_windows_backend(backend: WindowsBackend) -> &'static str {
    match backend {
        WindowsBackend::Wasapi => "wasapi",
    }
}

pub const fn build_windows_options() -> AudioOutputOptions {
    let win = WindowsOutputOptions::new().with_backend(WindowsBackend::Wasapi);
    AudioOutputOptions::new().with_windows(win)
}
```
