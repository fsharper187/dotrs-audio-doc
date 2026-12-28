[サンプル集トップ](../../index.md) > [device](../index.md) > DeviceDirection ｜ [仕様リファレンスへ戻る](../../../docs/device/types/DeviceDirection.md)

# `DeviceDirection` コード例

## basic_usage

[仕様を見る](../../../docs/device/types/DeviceDirection.md)

`DeviceDirection` の全 2 バリアント（`Output` / `Capture`）を使ってデバイス一覧を取得する例です。

```rust
use dotrs_audio::{AudioError, DeviceDirection, enumerate_devices};

fn direction_label(direction: DeviceDirection) -> &'static str {
    match direction {
        DeviceDirection::Output => "output",
        DeviceDirection::Capture => "capture",
    }
}

fn count_devices(direction: DeviceDirection) -> Result<(usize, &'static str), AudioError> {
    let list = enumerate_devices(direction)?;
    Ok((list.len(), direction_label(direction)))
}
```
