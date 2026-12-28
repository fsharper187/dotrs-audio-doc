[仕様トップ](../index.md) > codec_flac ｜ [このドメインのコード例一覧へ](../../examples/codec_flac/index.md)

# codec_flac ドメイン

`codec_flac` ドメインは、IETF RFC 9639 標準準拠の FLAC 可逆ストリーミングデコーダ・エンコーダ、一括変換ヘルパー（インメモリ／ファイル／`dotrs-audio` ブリッジ）、CRC-8 / CRC-16 / RFC 1321 ストリーミング MD5 検証器、およびプロトコル定数を提供します。

* **対象クレート：** `dotrs-audio-codec`（v0.1.12）・`dotrs-audio`（ブリッジ層）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **安全性規約：** `#![no_std]`・`#![forbid(unsafe_code)]`・外部クレート依存ゼロ・Panic-Free・添字ゼロ

---

## 主役リファレンス一覧

| ページ | 収録シンボル数 | 概要 | コード例 |
| :--- | ---: | :--- | :--- |
| [FlacDecoder](./FlacDecoder.md) | 1 | RFC 9639 準拠 FLAC 可逆ストリーミングデコーダ（MD5 / CRC-8 / CRC-16 検証・シーク対応） | [例](../../examples/codec_flac/FlacDecoder.md) |
| [FlacEncoder](./FlacEncoder.md) | 1 | RFC 9639 準拠 FLAC 可逆ストリーミングエンコーダ（`SEEKTABLE` / `VORBIS_COMMENT` / 自己復号照合） | [例](../../examples/codec_flac/FlacEncoder.md) |
| [FlacDecodeHelpers](./FlacDecodeHelpers.md) | 13 | インメモリ・ファイル・`dotrs-audio` ブリッジの FLAC 一括デコード関数群 | [例](../../examples/codec_flac/FlacDecodeHelpers.md) |
| [FlacEncodeHelpers](./FlacEncodeHelpers.md) | 13 | インメモリ・ファイル・`dotrs-audio` ブリッジの FLAC 一括エンコード関数群 | [例](../../examples/codec_flac/FlacEncodeHelpers.md) |
| [FlacMd5AndCrc](./FlacMd5AndCrc.md) | 5 | RFC 1321 ストリーミング MD5 検証器 `FlacMd5` と CRC-8 / CRC-16 算出関数 | [例](../../examples/codec_flac/FlacMd5AndCrc.md) |
| [FlacConstants](./FlacConstants.md) | 8 | RFC 9639 マジック・ブロック長・最大チャンネル数・プレースホルダ等の定数群 | [例](../../examples/codec_flac/FlacConstants.md) |

> [!NOTE]
> `types/` 配下の補助型 7 ページ（`FlacDecodeOptions`・`FlacEncodeOptions`・`FlacCompressionLevel`・`FlacStereoMode` / `FlacChannelAssignment`・`FlacStreamInfo`・`FlacFrameHeader` / `FlacFrameIndexEntry`・`FlacSeekPoint` / `FlacVorbisComments`）は上表に含めていません。各主役ページの型リンクまたは下記の一覧から参照できます。
>
> * [FlacDecodeOptions](./types/FlacDecodeOptions.md) — デコード設定（MD5 検証・クォータ）
> * [FlacEncodeOptions](./types/FlacEncodeOptions.md) — エンコード設定（圧縮レベル・ブロックサイズ・LPC・タグ）
> * [FlacCompressionLevel](./types/FlacCompressionLevel.md) — 圧縮レベル `Level0`〜`Level8`
> * [FlacStereoMode](./types/FlacStereoMode.md) — `FlacStereoMode`・`FlacChannelAssignment`
> * [FlacStreamInfo](./types/FlacStreamInfo.md) — `STREAMINFO` メタデータブロック
> * [FlacFrameHeader](./types/FlacFrameHeader.md) — `FlacFrameHeader`・`FlacFrameIndexEntry`
> * [FlacMetadataTypes](./types/FlacMetadataTypes.md) — `FlacSeekPoint`・`FlacVorbisComments`

---

## Feature 条件一覧

| クレート | Cargo Feature | 対象シンボル数 | 内容 |
| :--- | :--- | ---: | :--- |
| `dotrs-audio-codec` | `flac` | 36 | コア FLAC デコーダ・エンコーダ・インメモリヘルパー・CRC/MD5・定数・補助型 |
| `dotrs-audio-codec` | `all(feature = "flac", feature = "fs")` | 7 | ファイル I/O ヘルパー（`decode_flac_file_*` 3 関数、`write_flac_file_*` 4 関数） |
| `dotrs-audio` | `codec-flac` | 4 | `AudioQuota` / `AudioError` ブリッジ（インメモリ 4 関数） |
| `dotrs-audio` | `all(feature = "codec-flac", feature = "fs")` | 4 | `AudioQuota` / `AudioError` ブリッジ（ファイル I/O 4 関数） |

合計 **51 公開シンボル**（主役 6 ページ 41 シンボル ＋ 補助 7 ページ 10 シンボル）を収録しています。

---

## 対応仕様・主要パラメータ

* **準拠規格：** IETF RFC 9639（FLAC）
* **チェックサム・署名：** CRC-8（生成多項式 `0x07`、MSB-first）、CRC-16（生成多項式 `0x8005`、MSB-first）、RFC 1321 ストリーミング MD5
* **ビット深度：** 4〜32 bit（完全可逆）
* **チャンネル数：** 1〜8 ch（最大 `FLAC_MAX_CHANNELS`）
* **サンプルレート：** 1〜655,350 Hz（最大 `FLAC_MAX_SAMPLE_RATE`）
* **ブロックサイズ：** 固定／可変ブロックサイズ対応（ストリーム途中での `blocking_strategy` 切替はエラーとして検出）

---

## 関連ドメイン・基盤参照（参考）

他ドメインで定義される以下の型・トレイトは本ドメインの API シグネチャで使用されます。

| 参照先ドメイン | シンボル / 概念 | 用途 |
| :--- | :--- | :--- |
| `core` | `AudioQuota` / `AudioError` / `AudioErrorKind` | `dotrs-audio` ブリッジ層 8 関数のクォータとエラー型 |
| `codec` | `AudioDecoder` / `AudioEncoder` | `FlacDecoder` / `FlacEncoder` が実装する共通トレイト |
| `codec` | `CodecQuota` / `CodecError` / `CodecErrorKind` / `CodecResult` | `dotrs-audio-codec` 層のクォータとエラー型 |
| `codec` | `CodecRead` / `CodecSeek` / `CodecWrite` / `CodecWriteSeek` / `CodecReadSeek` | ストリーミング入出力トレイト境界 |
| `codec` | `SliceReader` / `VecWriter` / `FileReader` / `FileWriter` | インメモリ・ファイル入出力実装 |
| `codec` | `AudioStreamInfo` / `ContainerFormat::Flac` / `WaveSampleEncoding::Flac` | 共通ストリーム情報 |
| `codec_ogg` | `OggStreamCodec::Flac` / `OggBosInfo` | Ogg コンテナ格納 FLAC 判別との関連 |
| `dotrs` | `dotrs::System::IO::AsPath` / `dotrs::System::Math::round` | ファイルパス引数および浮動小数点量子化 |
