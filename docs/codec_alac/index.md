[仕様トップ](../index.md) > codec_alac ｜ [このドメインのコード例一覧へ](../../examples/codec_alac/index.md)

# `codec_alac`

ALAC（Apple Lossless Audio Codec、16 / 20 / 24 / 32-bit・1〜8ch 完全可逆）、Apple Core Audio Format（`.caf`、ALAC および非圧縮 LPCM 11 形式）、および ISO BMFF / M4A（`.m4a`、複数 `trak` 音声トラック列挙・`elst` トリミング・64-bit `co64` 自動昇格・ALAC ストリーミング読書き）を提供するドメインです。

- **対象クレート / モジュール**:
  - 低レベル・直接利用層: `dotrs_audio_codec`（`feature = "alac"`、ファイル I/O 関数は `all(feature = "alac", feature = "fs")`）
  - 統合ファサード層: `dotrs_audio::codec`（`feature = "codec-alac"`、ファイル I/O 関数は `all(feature = "codec-alac", feature = "fs")`）
- **収録公開シンボル数**: **106 件**（主役 9 ページ: 90 件、補助 `types/` 8 ページ: 16 件）
- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）

> [!NOTE]
> **公開 API 層の違いとクォータ防御**
> * **`dotrs_audio_codec` 層（`feature = "alac"`）**: クォータ型に `&CodecQuota`、戻り値に `CodecResult<T>` を使用します。ファイル入出力関数は `all(feature = "alac", feature = "fs")` で有効化されます。
> * **`dotrs_audio::codec` 層（`feature = "codec-alac"`）**: クォータ型に `&AudioQuota`（`*_with_options` 系は内部に `CodecQuota` を保持するオプション構造体を受け取ります）、戻り値に `Result<T, AudioError>` を使用します。ファイル入出力関数は `all(feature = "codec-alac", feature = "fs")` で有効化されます。
> * 本リファレンスのオプション型・設定型・チャンネル配置型・コンテナ構造体などの補助型（`types/` 配下 8 ページ）は下記一覧表に含めていません。各主役ページ内のリンクから遷移してください。

## 主役リファレンス一覧

| ページ | 区分 | 収録シンボル数 | 概要 | コード例 |
| :--- | :--- | :---: | :--- | :--- |
| [AlacPacketDecoder](./AlacPacketDecoder.md) | ALAC パケット | 1 | ALAC 1 パケットを右詰め符号付き `i32` インターリーブ PCM へ復号するデコーダ | [例](../../examples/codec_alac/AlacPacketDecoder.md) |
| [AlacPacketEncoder](./AlacPacketEncoder.md) | ALAC パケット | 1 | 16 / 20 / 24 / 32-bit・1〜8ch 標準エレメント編成で完全可逆 ALAC パケットを符号化するエンコーダ | [例](../../examples/codec_alac/AlacPacketEncoder.md) |
| [AlacBitAndDsp](./AlacBitAndDsp.md) | ALAC 基盤 | 18 | ALAC 定数 9 件、`AlacBitReader` / `AlacBitWriter`、設定検証・ステレオ相関・Shifted LSB 関数 7 件 | [例](../../examples/codec_alac/AlacBitAndDsp.md) |
| [CafDecoder](./CafDecoder.md) | CAF コンテナ | 1 | Core Audio Format（`.caf`）ストリーミングデコーダ（ALAC & 非圧縮 LPCM 11 形式、`AudioDecoder` 実装） | [例](../../examples/codec_alac/CafDecoder.md) |
| [CafEncoder](./CafEncoder.md) | CAF コンテナ | 1 | Core Audio Format（`.caf`）ストリーミングエンコーダ（ALAC & 非圧縮 LPCM 11 形式、`AudioEncoder` 実装） | [例](../../examples/codec_alac/CafEncoder.md) |
| [CafHelpers](./CafHelpers.md) | CAF ヘルパ | 34 | CAF 定数 7 件、7-bit BE varint / `pakt` / コンテナ解析関数 4 件、一括変換・ファイル I/O・ブリッジ関数 23 件 | [例](../../examples/codec_alac/CafHelpers.md) |
| [M4aDecoder](./M4aDecoder.md) | M4A コンテナ | 1 | ISO BMFF / M4A 音声トラック抽出・`elst` トリミング・O(log N) シーク対応 ALAC デコーダ（`AudioDecoder` 実装） | [例](../../examples/codec_alac/M4aDecoder.md) |
| [M4aEncoder](./M4aEncoder.md) | M4A コンテナ | 1 | ISO BMFF / M4A（ALAC）ストリーミングエンコーダ（4 GiB 超 `largesize` / `co64` 自動昇格、`AudioEncoder` 実装） | [例](../../examples/codec_alac/M4aEncoder.md) |
| [M4aHelpers](./M4aHelpers.md) | M4A ヘルパ | 32 | `M4A_MAX_BOX_DEPTH`、Box / `moov` 解析・トラックプローブ関数 6 件、一括変換・ファイル I/O・ブリッジ関数 25 件 | [例](../../examples/codec_alac/M4aHelpers.md) |

## 関連ドメイン

- [codec ドメイン](../codec/index.md): `AudioDecoder` / `AudioEncoder` トレイト、`AudioStreamInfo`、`ContainerFormat`、`WaveSampleEncoding`、`CodecError` / `CodecErrorKind` / `CodecResult`、`CodecQuota`、`CodecReadSeek` / `CodecWriteSeek` / `SliceReader` / `VecWriter` / `FileReader` / `FileWriter`
- [core ドメイン](../core/index.md): `AudioError`、`AudioQuota`
- ファイル I/O 境界: `dotrs::System::IO::{AsPath, Path}`（`feature = "fs"` 有効時）
