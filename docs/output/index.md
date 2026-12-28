[仕様トップ](../index.md) > output ｜ [このドメインのコード例一覧へ](../../examples/output/index.md)

# output ドメイン

統合オーディオ出力ストリーム、2 層出力オプション、OS 固有オプション、駆動・共有・フォールバック・バックエンド・状態列挙体、およびバックエンド実装判定関数群を提供するドメインです。

* **再エクスポート元クレート：** `dotrs_audio`（v0.1.12、`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`）
* **定義元モジュール：** `dotrs-audio::stream`, `dotrs-audio-core::options`, `dotrs-audio-pal::backend`
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **必要な Cargo Feature：** なし（全 16 公開シンボルが常時有効）

## 収録 API 一覧（主役ページ）

| 型・ページ名 | 区分 | 定義元 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| [AudioOutputStream](./AudioOutputStream.md) | 構造体 | `dotrs_audio::stream` | 安全弁 1〜4・明示デバイス選択・自動再接続・排他モードを統合した低水準出力ストリーム | [コード例](../../examples/output/AudioOutputStream.md) |
| [AudioOutputOptions](./AudioOutputOptions.md) | 構造体 | `dotrs_audio_core::options` | アプリ側に OS 分岐を書かせない 2 層オーディオ出力オプション | [コード例](../../examples/output/AudioOutputOptions.md) |
| [BackendCapabilities](./BackendCapabilities.md) | 自由関数群 | `dotrs_audio_pal::backend` | ビルドターゲットにおけるネイティブ出力実装の有無を返す `const fn` 群（4 関数） | [コード例](../../examples/output/BackendCapabilities.md) |

> [!NOTE]
> 上記の主役ページから参照される補助型・OS 固有オプション・列挙体（10 ページ）は以下のとおりです。いずれも常時有効・全 OS 共通でコンパイル可能です。
>
> * OS 固有オプション：[WindowsOutputOptions](./types/WindowsOutputOptions.md)、[LinuxOutputOptions](./types/LinuxOutputOptions.md)
> * 出力設定列挙体：[OutputTarget](./types/OutputTarget.md)、[DriveMode](./types/DriveMode.md)、[ShareMode](./types/ShareMode.md)、[WindowsBackend](./types/WindowsBackend.md)、[LinuxBackendPolicy](./types/LinuxBackendPolicy.md)、[DeviceFallbackPolicy](./types/DeviceFallbackPolicy.md)
> * 状態・稼働情報列挙体：[ActiveBackend](./types/ActiveBackend.md)、[StreamState](./types/StreamState.md)

## 関連ドメイン

* 入力ストリーム：[AudioCaptureStream](../capture/AudioCaptureStream.md)、[AudioCaptureOptions](../capture/AudioCaptureOptions.md)
* 基盤バッファ・形式・安全弁：[PcmFormat](../core/PcmFormat.md)、[PcmRingBuffer](../core/PcmRingBuffer.md)、[AudioQuota](../core/AudioQuota.md)、[StreamingResampler](../core/StreamingResampler.md)、[DeclickAttenuator](../core/DeclickAttenuator.md)、[SampleSanitizer](../core/SampleSanitizer.md)、[AudioError](../core/types/AudioError.md)
* デバイス選択・再接続・仮想バス：[DeviceSelector](../device/DeviceSelector.md)、[AudioDeviceId](../device/types/AudioDeviceId.md)、[ReconnectPolicy](../device/ReconnectPolicy.md)、[VirtualDeviceBus](../device/VirtualDeviceBus.md)
* 音源・ミキサー・シーケンサ・デコーダ接続：[SynthSource](../synth/types/SynthSource.md)、[SynthPatch](../synth/SynthPatch.md)、[AudioMixer](../mixer/AudioMixer.md)、[ChiptuneSequencer](../sequencer/ChiptuneSequencer.md)、[SynthSequencer](../sequencer/SynthSequencer.md)、[DecoderStreamBridge](../codec/DecoderStreamBridge.md)
