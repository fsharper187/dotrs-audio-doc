[仕様トップ](../index.md) > core ｜ [このドメインのコード例一覧へ](../../examples/core/index.md)

# core ドメイン

`core` ドメインは、`dotrs-audio`（v0.1.12, `edition = "2024"`, `#![no_std]`, `#![forbid(unsafe_code)]`, `panic = "abort"`, 外部クレート依存ゼロ）の基盤層です。`dotrs-audio-core` クレートが提供する検証済み PCM フォーマット、ロックフリー SPSC リングバッファ、リソース上限クォータ、リアルタイム音声出力の安全弁 1〜3（ストリーミング補間リサンプラ・脱クリック減衰器・サンプルサニタイズ）、最小 RIFF WAVE 出力、および上位クレート `dotrs-audio::synth_bridge` のエラー変換トレイトを収録します。

- **第一案内（再エクスポート）：** `dotrs_audio::*`
- **定義元クレート：** `dotrs-audio-core`（v0.1.12）、`dotrs-audio::synth_bridge`（`IntoAudioError`）
- **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

## 収録リファレンス一覧（主役ページ）

| ページ | 公開シンボル | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| [PcmFormat](./PcmFormat.md) | `PcmFormat`, `sample_i16_to_f32`, `sample_f32_to_i16` | 検証済み PCM フォーマット値型および決定論的 `i16`/`f32` サンプル変換 | [コード例](../../examples/core/PcmFormat.md) |
| [PcmRingBuffer](./PcmRingBuffer.md) | `PcmRingBuffer` | Safe Lock-Free SPSC PCM リングバッファ（2ch は `AtomicU64` パック保持） | [コード例](../../examples/core/PcmRingBuffer.md) |
| [AudioQuota](./AudioQuota.md) | `AudioQuota` | サンプルレート・バッファ・ミキサー・シーケンサ・録音・デバイス ID の上限検証 | [コード例](../../examples/core/AudioQuota.md) |
| [StreamingResampler](./StreamingResampler.md) | `StreamingResampler`, `map_frame_channels` | 安全弁 1：64-bit Q32.32 固定小数点位相の線形補間リサンプラとチャンネル変換 | [コード例](../../examples/core/StreamingResampler.md) |
| [DeclickAttenuator](./DeclickAttenuator.md) | `DeclickAttenuator` | 安全弁 2：バッファ枯渇（アンダーラン）時の線形フェードアウト脱クリック減衰器 | [コード例](../../examples/core/DeclickAttenuator.md) |
| [SampleSanitizer](./SampleSanitizer.md) | `sanitize_sample_f32`, `sanitize_samples_f32` | 安全弁 3：`NaN` / `±Inf` / `-0.0` 正規化および `[-1.0, 1.0]` クランプ | [コード例](../../examples/core/SampleSanitizer.md) |
| [CoreWavExport](./CoreWavExport.md) | `encode_wav_pcm16`, `encode_wav_pcm16_from_f32`, `encode_wav_f32`, `write_wav_pcm16_file`, `write_wav_pcm16_from_f32_file`, `write_wav_f32_file` | 最小非圧縮 RIFF WAVE（16-bit LPCM / 32-bit IEEE Float）生成・ファイル出力 | [コード例](../../examples/core/CoreWavExport.md) |

> [!NOTE]
> **補助型ページ（列挙体・エラー型・変換トレイト）**
>
> - [SampleFormat](./types/SampleFormat.md) — サンプル表現形式（`F32` / `I16`）と 1 サンプルあたりバイト数取得
> - [AudioError](./types/AudioError.md) — `AudioErrorKind`（全 21 バリアント）と `AudioError`
> - [IntoAudioError](./types/IntoAudioError.md) — `AudioError` / `SynthError` / `MmlParseError` を統一変換する拡張トレイト

## Feature 条件一覧

| クレート | Feature 名 | 既定有効 | 依存伝播・対象 API |
| :--- | :--- | :---: | :--- |
| `dotrs-audio-core` | `default` | はい | `["fs"]` を有効化します。 |
| `dotrs-audio-core` | `fs` | はい | `["dotrs/fs"]` を有効化し、`write_wav_pcm16_file` / `write_wav_pcm16_from_f32_file` / `write_wav_f32_file` を提供します。 |
| `dotrs-audio` | `fs` | はい | `["dotrs/fs", "dotrs-audio-core/fs", "dotrs-audio-codec?/fs"]` を伝播します。 |

`write_wav_*_file` の 3 関数以外の全 17 公開シンボル（`dotrs_audio::IntoAudioError` を含む）は、`fs` Feature を無効化した `no_std` + `alloc` 環境でも常時有効です。

## 関連ドメインへのクロスリファレンス

- 出力ストリームと安全弁 1〜3 の統合先：[AudioOutputStream](../output/AudioOutputStream.md) / [AudioOutputOptions](../output/AudioOutputOptions.md)
- 録音ストリームと設定：[AudioCaptureStream](../capture/AudioCaptureStream.md) / [AudioCaptureOptions](../capture/AudioCaptureOptions.md)
- デバイス識別と上限：[AudioDeviceInfo](../device/AudioDeviceInfo.md) / [AudioDeviceId](../device/types/AudioDeviceId.md)
- シンセ・ミキサー・シーケンサ連携：[AudioMixer](../mixer/AudioMixer.md) / [SongScore](../sequencer/SongScore.md) / [SequencerQuota](../sequencer/types/SequencerQuota.md) / [SynthError](../synth/types/SynthError.md) / [MmlParseError](../sequencer/types/MmlParseError.md)
- コーデック上限・エラー・汎用エンコーダの対比：[CodecQuota](../codec/CodecQuota.md) / [AudioEncoder](../codec/AudioEncoder.md) / [CodecError](../codec/types/CodecError.md)
