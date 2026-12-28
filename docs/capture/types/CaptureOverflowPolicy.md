[仕様トップ](../../index.md) > [capture](../index.md) > CaptureOverflowPolicy ｜ [この型のコード例一覧へ](../../../examples/capture/types/CaptureOverflowPolicy.md)

# `CaptureOverflowPolicy`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_options.rs`
> - **公開経路**: `dotrs_audio::CaptureOverflowPolicy` / `dotrs_audio_core::CaptureOverflowPolicy`
> - **Feature 条件**: なし（既定 Feature 非依存）

## 概要

録音リングバッファが満杯になった際のオーバーフロー処理方針を表す純粋列挙型です。既格納の未読フレームを破壊せず、破棄フレーム数を確実に計測するために利用されます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum CaptureOverflowPolicy {
    DropNewest,
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `DropNewest` | 録音リングバッファが満杯のとき、新しく到達したフレームを破棄して既格納フレームを保護し、破棄フレーム数を `overrun_frames` に計上します。 |

## コード例

バリアントの使い方は [コード例一覧](../../../examples/capture/types/CaptureOverflowPolicy.md) を参照してください。

## 関連項目

- [`AudioCaptureOptions`](../AudioCaptureOptions.md)
- [`AudioCaptureStream`](../AudioCaptureStream.md)
- [`CaptureRingBuffer`](../CaptureRingBuffer.md)
- [`CaptureOverrunDeclicker`](./CaptureOverrunDeclicker.md)
