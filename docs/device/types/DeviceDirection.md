[仕様トップ](../../index.md) > [device](../index.md) > DeviceDirection ｜ [この型のコード例一覧へ](../../../examples/device/types/DeviceDirection.md)

# `DeviceDirection`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/device.rs`
> - **公開経路**: `dotrs_audio::DeviceDirection` / `dotrs_audio_core::DeviceDirection`
> - **Feature 条件**: なし（既定 Feature 非依存）

## 概要

オーディオデバイスの入出力方向（再生／録音）を表す純粋列挙型です。[`enumerate_devices`](../DeviceEnumeration.md#enumerate_devices) や [`VirtualDeviceBus`](../VirtualDeviceBus.md) のデバイス登録・列挙・解決時に方向を指定します。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum DeviceDirection {
    Output,
    Capture,
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Output` | 再生（出力）方向。 |
| `Capture` | 録音（入力）方向。 |

## コード例

全バリアントの使い方は [コード例一覧](../../../examples/device/types/DeviceDirection.md) を参照してください。

## 関連項目

- [`DeviceEnumeration`](../DeviceEnumeration.md)
- [`AudioDeviceInfo`](../AudioDeviceInfo.md)
- [`VirtualDeviceBus`](../VirtualDeviceBus.md)
- [`AudioCaptureStream`](../../capture/AudioCaptureStream.md)
