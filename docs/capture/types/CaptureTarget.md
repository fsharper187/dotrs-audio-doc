[仕様トップ](../../index.md) > [capture](../index.md) > CaptureTarget ｜ [この型のコード例一覧へ](../../../examples/capture/types/CaptureTarget.md)

# `CaptureTarget`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_options.rs`
> - **公開経路**: `dotrs_audio::CaptureTarget` / `dotrs_audio_core::CaptureTarget`
> - **Feature 条件**: なし（既定 Feature 非依存）
> - **対となる再生側型**: [`OutputTarget`](../../output/types/OutputTarget.md)

## 概要

録音入力の接続先ターゲット種別を表す純粋列挙型です。実ハードウェア入力のほか、ヘッドレス検証用の `Memory` およびフォールバック先の `Null` を選択できます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum CaptureTarget {
    Hardware,
    Memory,
    Null,
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Hardware` | 実ハードウェア入力デバイス（WASAPI / PulseSocket / ALSA）を使用します。 |
| `Memory` | ヘッドレス検証・テスト向けのメモリ入力ターゲットです。[`inject_memory_device_frames_f32`](../AudioCaptureStream.md#inject_memory_device_frames_f32) または [`inject_memory_device_frames_i16`](../AudioCaptureStream.md#inject_memory_device_frames_i16) で波形を注入し、`pump_device_frames` で汲み上げます。 |
| `Null` | 常に無音を返す仮想ターゲットです。`DeviceFallbackPolicy::FallbackToNull` 指定時の退避先としても使用されます。 |

## コード例

全バリアントの使い方は [コード例一覧](../../../examples/capture/types/CaptureTarget.md) を参照してください。

## 関連項目

- [`AudioCaptureOptions`](../AudioCaptureOptions.md)
- [`AudioCaptureStream`](../AudioCaptureStream.md)
- [`DeviceEnumeration`](../../device/DeviceEnumeration.md)
- [`OutputTarget`](../../output/types/OutputTarget.md)
- [`DeviceFallbackPolicy`](../../output/types/DeviceFallbackPolicy.md)
