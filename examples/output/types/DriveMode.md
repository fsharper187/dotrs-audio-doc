[サンプル集トップ](../../index.md) > [output](../index.md) > DriveMode ｜ [仕様リファレンスへ戻る](../../../docs/output/types/DriveMode.md)

# DriveMode コード例

## basic_usage

[仕様を見る](../../../docs/output/types/DriveMode.md)

`DriveMode` の全バリアントをパターンマッチで判定し、共通出力オプションへ適用する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DriveMode};

pub const fn describe_drive_mode(mode: DriveMode) -> &'static str {
    match mode {
        DriveMode::EventAsync => "event_async",
        DriveMode::Polling => "polling",
    }
}

pub const fn polling_output_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_drive_mode(DriveMode::Polling)
}
```
