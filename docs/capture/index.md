[仕様トップ](../index.md) > capture ｜ [このドメインのコード例一覧へ](../../examples/capture/index.md)

# `capture` ドメイン

`capture` ドメインは、マイク入力およびシステム出力ループバックを安全かつ決定論的に取り込むための低水準録音 API 群です。`dotrs-audio` および `dotrs-audio-core` は `#![no_std]`・`#![forbid(unsafe_code)]`・外部クレート依存ゼロ（`edition = "2024"`）で実装されており、本ドメインの全 11 公開シンボルは既定 Feature 非依存（`default-features = false` で常時利用可能）です。

> [!NOTE]
> **補助型ページ（`types/`）**
> 以下の一覧表は主役ページ（4 件）のみを掲載しています。オプション構成要素や列挙型などの補助型ページ（6 件）は次のリンクから参照できます。
> - [`WindowsCaptureOptions`](./types/WindowsCaptureOptions.md) — Windows 固有の録音オプション（全 OS で常時コンパイル可能）
> - [`LinuxCaptureOptions`](./types/LinuxCaptureOptions.md) — Linux 固有の録音オプション（全 OS で常時コンパイル可能）
> - [`CaptureTarget`](./types/CaptureTarget.md) — 録音入力ターゲット種別（`Hardware` / `Memory` / `Null`）
> - [`CaptureMode`](./types/CaptureMode.md) — 録音入力モード種別（`Microphone` / `Loopback`）
> - [`CaptureOverflowPolicy`](./types/CaptureOverflowPolicy.md) — 録音リングバッファ満杯時のオーバーフロー方針（`DropNewest`）
> - [`CaptureOverrunDeclicker`](./types/CaptureOverrunDeclicker.md) — オーバーラン破棄後の復帰境界へ線形クロスフェードを適用する録音安全弁 2

## 主役ページ一覧

| 型 / ページ | 概要 | コード例 |
| :--- | :--- | :--- |
| [`AudioCaptureStream`](./AudioCaptureStream.md) | 録音安全弁 4 点・明示デバイス選択・自動再接続・排他モードを統合した低水準録音ストリーム | [例](../../examples/capture/AudioCaptureStream.md) |
| [`AudioCaptureOptions`](./AudioCaptureOptions.md) | アプリ側に OS 分岐を書かせない 2 層録音オプションおよび入力ゲイン上限定数 `MAX_CAPTURE_INPUT_GAIN` | [例](../../examples/capture/AudioCaptureOptions.md) |
| [`CaptureRingBuffer`](./CaptureRingBuffer.md) | オーバーラン計測付き Safe Lock-Free SPSC 録音リングバッファ | [例](../../examples/capture/CaptureRingBuffer.md) |
| [`CaptureResampler`](./CaptureResampler.md) | 録音向け Push 型ストリーミング Q32.32 固定小数点リサンプラ | [例](../../examples/capture/CaptureResampler.md) |

## 録音安全弁 4 点アーキテクチャ

`AudioCaptureStream` は、デバイスコールバックや仮想バスから到着する生波形をアプリへ引き渡すまでに、次の 4 段の安全弁を既定で統合しています。

1. **安全弁 1（フォーマット変換・リサンプリング）**: `map_frame_channels` と [`CaptureResampler`](./CaptureResampler.md) を組み合わせ、デバイス側のサンプルレート・チャンネル数からアプリ側形式（`SampleFormat::F32` インターリーブ）へ決定論的に変換します。
2. **安全弁 2（オーバーラン復帰脱クリック）**: [`CaptureOverrunDeclicker`](./types/CaptureOverrunDeclicker.md) により、フレーム破棄が発生した直後の復帰境界へ線形クロスフェードを適用し、不連続波形によるクリック雑音を抑制します。
3. **安全弁 3（サニタイズ＆ゲイン適用）**: [`sanitize_sample_f32`](../core/SampleSanitizer.md) で `NaN` / `±Inf` 無音化・`[-1.0, 1.0]` クランプ・`-0.0` から `+0.0` への正規化を適用し、`input_gain` 乗算後にも再サニタイズを実施します。
4. **安全弁 4（SPSC ロックフリーリング＆計測）**: [`CaptureRingBuffer`](./CaptureRingBuffer.md) で生産側と消費側を分離し、満杯時の破棄フレーム数を `overrun_frames` アトミックカウンタへ計上します。

## 2 層クロスプラットフォーム設計

`WindowsCaptureOptions` と `LinuxCaptureOptions` はいずれもターゲット OS 条件なしで常時コンパイルされます。アプリケーション側に `#[cfg(windows)]` や `#[cfg(unix)]` といった OS 分岐を書かずに、共通設定と OS 固有上書き設定を単一の [`AudioCaptureOptions`](./AudioCaptureOptions.md) で表現できます。

## ライセンス

`dotrs-audio` および本ドキュメントは **`MITNC-1.0 OR Commercial`** のデュアルライセンスの下で提供されます。

## 関連ドメイン

- [`device`](../device/index.md) — 録音デバイスの列挙・選択・自動再接続・仮想ホットプラグバス
- [`output`](../output/index.md) — `AudioCaptureStream` と対を成す再生ストリームおよび共通オプション型
- [`core`](../core/index.md) — `PcmFormat`・`AudioQuota`・`AudioError`・サンプルサニタイズ基盤
- [`mixer`](../mixer/AudioMixer.md) — 取り込んだ録音波形をクリップ・ボイスとしてミキシングする導線
