[サンプル集トップ](../index.md) > codec_wavpack ｜ [仕様リファレンスへ戻る](../../docs/codec_wavpack/index.md)

# `codec_wavpack` コード例一覧

WavPack（`.wv` / `.wvc`）のストリーミング復号・符号化、ハイブリッド補正、一括変換ヘルパー、CRC・ヘッダ定数の実用コード例集です。全サンプルは `#![no_std]` + `alloc` 環境・Panic-Free・添字ゼロ・範囲スライスゼロ規約に準拠しています。

- ライセンス：`MITNC-1.0 OR Commercial`（デュアルライセンス）
- 必要な Cargo Feature：`dotrs-audio-codec` では `wavpack`（ファイル I/O は `fs` 併用）、`dotrs-audio` では `codec-wavpack`（ファイル I/O は `fs` 併用）

## 主役コード例ページ一覧

| ページ | 主な収録例 | 仕様リファレンス |
| :--- | :--- | :--- |
| [WavPackDecoder](./WavPackDecoder.md) | 単体 `.wv` の開く・属性照会・生 `i32` / 生 `f32` / `AudioDecoder` 復号・シーク | [仕様](../../docs/codec_wavpack/WavPackDecoder.md) |
| [WavPackCorrectionDecoder](./WavPackCorrectionDecoder.md) | `.wv` ＋ `.wvc` ペアでの完全可逆復号・補正フラグ照会・シーク | [仕様](../../docs/codec_wavpack/WavPackCorrectionDecoder.md) |
| [WavPackEncoder](./WavPackEncoder.md) | 単体 `.wv` エンコードおよび `.wv` ＋ `.wvc` ハイブリッド同時エンコード・確定 | [仕様](../../docs/codec_wavpack/WavPackEncoder.md) |
| [WavPackDecodeHelpers](./WavPackDecodeHelpers.md) | バイト列・ファイル一括復号、`AudioQuota` 統合ブリッジ、ストリーム直送 | [仕様](../../docs/codec_wavpack/WavPackDecodeHelpers.md) |
| [WavPackEncodeHelpers](./WavPackEncodeHelpers.md) | バイト列・ファイル一括符号化、ハイブリッドペア生成、`AudioQuota` 統合ブリッジ | [仕様](../../docs/codec_wavpack/WavPackEncodeHelpers.md) |
| [WavPackCrcAndConstants](./WavPackCrcAndConstants.md) | CRC 初期化・更新および `WAVPACK_*` ヘッダ定数・レート表参照 | [仕様](../../docs/codec_wavpack/WavPackCrcAndConstants.md) |

> [!NOTE]
> **補助型ページのコード例（`types/`）について**
> `WavPackBlockHeader`・`WavPackEncodeOptions`・`WavPackEncodeMode`・`WavPackCompressionLevel`・`WavPackSampleFormat` のコード例は、対応する各主役ページ内の仕様リンクから参照できます。
