[仕様トップ](../index.md) > codec_wavpack ｜ [このドメインのコード例一覧へ](../../examples/codec_wavpack/index.md)

# `codec_wavpack` ドメイン仕様リファレンス

WavPack（`.wv` 単体およびハイブリッド `.wv` ＋ `.wvc` 補正ストリーム）のストリーミングデコーダ・エンコーダ、一括復号／符号化ヘルパー、ブリッジ関数群、CRC 計算、ブロックヘッダ定数を提供するドメインです。

- 対象クレート：`dotrs-audio-codec` v0.1.12 / `dotrs-audio` v0.1.12
- ライセンス：`MITNC-1.0 OR Commercial`（デュアルライセンス）
- Feature 条件：`dotrs-audio-codec` では `wavpack`（ファイル I/O 関数は `all(feature = "wavpack", feature = "fs")`）、`dotrs-audio` では `codec-wavpack`（ファイル I/O 関数は `all(feature = "codec-wavpack", feature = "fs")`）
- 収録公開シンボル数：60 件（`dotrs-audio-codec` 由来 40 件 ＋ `codec_bridge_wavpack.rs` 由来 20 件）

## 主役リファレンスページ一覧

| ページ | 主な収録シンボル | 役割 | コード例 |
| :--- | :--- | :--- | :--- |
| [WavPackDecoder](./WavPackDecoder.md) | `WavPackDecoder` | 単体 `.wv` ストリーミングデコーダ（可逆・ハイブリッド非可逆両対応） | [例](../../examples/codec_wavpack/WavPackDecoder.md) |
| [WavPackCorrectionDecoder](./WavPackCorrectionDecoder.md) | `WavPackCorrectionDecoder` | ハイブリッド `.wv` ＋ `.wvc` 完全可逆ストリーミングデコーダ | [例](../../examples/codec_wavpack/WavPackCorrectionDecoder.md) |
| [WavPackEncoder](./WavPackEncoder.md) | `WavPackEncoder`, `WavPackHybridPairEncoder` | 単体 `.wv` およびハイブリッド `.wv` ＋ `.wvc` 同時出力ストリーミングエンコーダ | [例](../../examples/codec_wavpack/WavPackEncoder.md) |
| [WavPackDecodeHelpers](./WavPackDecodeHelpers.md) | `decode_wavpack_*`, `pump_wavpack_bytes_to_stream`（計 21 関数） | バイト列・ファイル一括復号およびストリーム供給ヘルパー | [例](../../examples/codec_wavpack/WavPackDecodeHelpers.md) |
| [WavPackEncodeHelpers](./WavPackEncodeHelpers.md) | `encode_wavpack_*`, `write_wavpack_*`（計 21 関数） | バイト列・ファイル一括符号化ヘルパー | [例](../../examples/codec_wavpack/WavPackEncodeHelpers.md) |
| [WavPackCrcAndConstants](./WavPackCrcAndConstants.md) | `wavpack_crc_init`, `wavpack_crc_update`, `WAVPACK_*` 定数群（計 9 件） | WavPack CRC 代替チェックサム関数およびブロック形式定数 | [例](../../examples/codec_wavpack/WavPackCrcAndConstants.md) |

> [!NOTE]
> **補助型ページ（`types/`）について**
> ブロックヘッダ解析型やエンコード設定関連の列挙型・構造体（`WavPackBlockHeader`、`WavPackEncodeOptions`、`WavPackEncodeMode`、`WavPackCompressionLevel`、`WavPackSampleFormat`）は `types/` サブディレクトリに整理しています。各主役ページ内のリンク先から直接遷移してください。

## 関連ドメイン

- [`codec` ドメイン](../codec/index.md)（`AudioDecoder` / `AudioEncoder` / `CodecQuota` / 入出力トレイト・共通型）
- [`core` ドメイン](../core/index.md)（`AudioQuota` / `AudioError`）
- [`output` ドメイン](../output/index.md)（`AudioOutputStream`）
