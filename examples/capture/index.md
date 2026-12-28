[サンプル集トップ](../index.md) > capture ｜ [仕様リファレンスへ戻る](../../docs/capture/index.md)

# `capture` ドメイン コード例一覧

`capture` ドメインの各型・オプション・安全弁コンポーネントの実運用に近いコード例を収録しています。すべてのコード例は Panic-Free・添字ゼロ・OS 条件分岐ゼロ・外部クレート依存ゼロで記述されています。

## 主役ページ一覧

| 型 / ページ | 主な内容 | 仕様 |
| :--- | :--- | :--- |
| [`AudioCaptureStream`](./AudioCaptureStream.md) | 録音ストリーム構築・注入・ポンプ・読み出し・再接続・状態遷移 全 35 メソッド例 | [仕様](../../docs/capture/AudioCaptureStream.md) |
| [`AudioCaptureOptions`](./AudioCaptureOptions.md) | 2 層録音オプション構築・ゲイン検証・上書き解決 全 44 メソッド＋定数例 | [仕様](../../docs/capture/AudioCaptureOptions.md) |
| [`CaptureRingBuffer`](./CaptureRingBuffer.md) | オーバーラン計測付き SPSC リングバッファ操作 全 16 メソッド例 | [仕様](../../docs/capture/CaptureRingBuffer.md) |
| [`CaptureResampler`](./CaptureResampler.md) | Push 型 Q32.32 固定小数点リサンプラ 全 5 メソッド例 | [仕様](../../docs/capture/CaptureResampler.md) |

## 補助型ページ一覧（`types/`）

- [`WindowsCaptureOptions`](./types/WindowsCaptureOptions.md) — Windows 固有オプション 全 18 メソッド例
- [`LinuxCaptureOptions`](./types/LinuxCaptureOptions.md) — Linux 固有オプション 全 11 メソッド例
- [`CaptureTarget`](./types/CaptureTarget.md) — `Hardware` / `Memory` / `Null` 全バリアント例
- [`CaptureMode`](./types/CaptureMode.md) — `Microphone` / `Loopback` 全バリアント例
- [`CaptureOverflowPolicy`](./types/CaptureOverflowPolicy.md) — `DropNewest` バリアント例
- [`CaptureOverrunDeclicker`](./types/CaptureOverrunDeclicker.md) — オーバーラン復帰脱クリック器 全 4 メソッド例

## ライセンス

`dotrs-audio` および本コード例集は **`MITNC-1.0 OR Commercial`** のデュアルライセンスの下で提供されます。
