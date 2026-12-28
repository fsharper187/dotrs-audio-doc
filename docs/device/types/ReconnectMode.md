[仕様トップ](../../index.md) > [device](../index.md) > ReconnectMode ｜ [この型のコード例一覧へ](../../../examples/device/types/ReconnectMode.md)

# `ReconnectMode`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/reconnect.rs`
> - **公開経路**: `dotrs_audio::ReconnectMode` / `dotrs_audio_core::ReconnectMode`
> - **Feature 条件**: なし（既定 Feature 非依存）

## 概要

ストリーム切断検知時の自動再接続戦略を表す純粋列挙型です。[`ReconnectPolicy`](../ReconnectPolicy.md) の中核設定として利用されます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum ReconnectMode {
    #[default]
    Disabled,
    SameDevice,
    SameDeviceThenDefault,
    SystemDefaultOnly,
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Disabled`（`#[default]`） | 自動再接続を行いません。切断時は `DeviceFallbackPolicy` に従い `Disconnected` または Null 退避へ移行します。 |
| `SameDevice` | 切断前に指定されていた同一セレクタのデバイスのみへ再接続を試みます。 |
| `SameDeviceThenDefault` | まず同一セレクタのデバイスへ再接続を試み、不在時はシステム既定デバイスへ切り替えて再接続を試みます。 |
| `SystemDefaultOnly` | 切断検知時に元のセレクタを問わず即座にシステム既定デバイスへ切り替えて再接続を試みます。 |

## コード例

全バリアントの使い方は [コード例一覧](../../../examples/device/types/ReconnectMode.md) を参照してください。

## 関連項目

- [`ReconnectPolicy`](../ReconnectPolicy.md)
- [`AudioCaptureStream`](../../capture/AudioCaptureStream.md)
- [`AudioOutputStream`](../../output/AudioOutputStream.md)
- [`DeviceFallbackPolicy`](../../output/types/DeviceFallbackPolicy.md)
