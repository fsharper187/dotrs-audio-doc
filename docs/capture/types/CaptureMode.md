[仕様トップ](../../index.md) > [capture](../index.md) > CaptureMode ｜ [この型のコード例一覧へ](../../../examples/capture/types/CaptureMode.md)

# `CaptureMode`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_options.rs`
> - **公開経路**: `dotrs_audio::CaptureMode` / `dotrs_audio_core::CaptureMode`
> - **Feature 条件**: なし（既定 Feature 非依存）

## 概要

録音入力の取得モード（通常マイク・ライン入力か、システム再生出力のループバック録音か）を表す純粋列挙型です。[`AudioCaptureOptions`](../AudioCaptureOptions.md) の共通設定として指定できるほか、[`WindowsCaptureOptions`](./WindowsCaptureOptions.md) や [`LinuxCaptureOptions`](./LinuxCaptureOptions.md) で OS 別に上書きできます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum CaptureMode {
    Microphone,
    Loopback,
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Microphone` | 通常のマイク・ライン入力デバイスから録音します。`AudioCaptureOptions::new()` の既定値です。 |
| `Loopback` | システムの再生出力をループバック録音します。 |

## コード例

全バリアントの使い方は [コード例一覧](../../../examples/capture/types/CaptureMode.md) を参照してください。

## 関連項目

- [`AudioCaptureOptions`](../AudioCaptureOptions.md)
- [`AudioCaptureStream`](../AudioCaptureStream.md)
- [`WindowsCaptureOptions`](./WindowsCaptureOptions.md)
- [`LinuxCaptureOptions`](./LinuxCaptureOptions.md)
