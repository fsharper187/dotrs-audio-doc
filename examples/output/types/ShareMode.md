[サンプル集トップ](../../index.md) > [output](../index.md) > ShareMode ｜ [仕様リファレンスへ戻る](../../../docs/output/types/ShareMode.md)

# ShareMode コード例

## basic_usage

[仕様を見る](../../../docs/output/types/ShareMode.md)

`ShareMode` をパターンマッチで判定し、`WindowsOutputOptions` に設定する例です。

```rust
use dotrs_audio::{ShareMode, WindowsOutputOptions};

pub const fn describe_share_mode(mode: ShareMode) -> &'static str {
    match mode {
        ShareMode::Shared => "shared",
        ShareMode::Exclusive => "exclusive",
    }
}

pub const fn exclusive_with_shared_fallback() -> WindowsOutputOptions {
    WindowsOutputOptions::new()
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_fallback_to_shared(true)
}
```
