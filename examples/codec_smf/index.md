[サンプル集トップ](../index.md) > codec_smf ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/index.md)

# `codec_smf` コード例一覧

Standard MIDI File（`.mid`）の厳密パース・書き出し・タイムライン変換・内蔵音源レンダリング・WAVE 変換の実用コード例集です。全サンプルは `#![no_std]` + `alloc` 環境・Panic-Free・添字ゼロ・範囲スライスゼロ規約に準拠しています。

- ライセンス：`MITNC-1.0 OR Commercial`（デュアルライセンス）
- 必要な Cargo Feature：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化、ファイル I/O は `fs` 併用）、`dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化、ファイル I/O は `fs` 併用）

## 主役コード例ページ一覧

| ページ | 主な収録例 | 仕様リファレンス |
| :--- | :--- | :--- |
| [SmfDecoder](./SmfDecoder.md) | `SmfDecoder` 構築、ループ情報取得、`AudioDecoder` 復号・決定論シーク | [仕様](../../docs/codec_smf/SmfDecoder.md) |
| [SmfParserAndWriter](./SmfParserAndWriter.md) | バイト列・リーダー・ファイルのパース／書き出し、`AudioQuota` 統合ブリッジ | [仕様](../../docs/codec_smf/SmfParserAndWriter.md) |
| [SmfRenderHelpers](./SmfRenderHelpers.md) | `f32` / `i16` 一括レンダリング、音色切替、`AudioOutputStream` 供給 | [仕様](../../docs/codec_smf/SmfRenderHelpers.md) |
| [SmfWavExport](./SmfWavExport.md) | 16-bit LPCM / 32-bit Float WAVE 変換と `.wav` ファイル書き出し | [仕様](../../docs/codec_smf/SmfWavExport.md) |
| [SmfTimelineBuilder](./SmfTimelineBuilder.md) | マルチトラックタイムライン構築、PPQN / SMPTE tick 変換 | [仕様](../../docs/codec_smf/SmfTimelineBuilder.md) |
| [SmfVlqAndConstants](./SmfVlqAndConstants.md) | 28-bit VLQ 読み書きと `SMF_*` 定数参照 | [仕様](../../docs/codec_smf/SmfVlqAndConstants.md) |

> [!NOTE]
> **補助型ページのコード例（`types/`）について**
> `SmfDecodeOptions`・`SmfFileTypes`・`SmfEventTypes`・`SmfTimelineTypes`・`SmfLoopInfo` のコード例は、対応する各主役ページ内の仕様リンクから参照できます。
