[仕様トップ](../index.md) > codec_aiff_au ｜ [このドメインのコード例一覧へ](../../examples/codec_aiff_au/index.md)

# codec_aiff_au

Apple AIFF / AIFF-C（`FORM` + `AIFF` / `AIFC`、`FVER` / `COMM` / `SSND`）および Sun Microsystems / NeXT `.au` / `.snd`（24 バイト Big-Endian ヘッダ＋8 バイト境界パディング済みアノテーション）のストリーミング／一括デコード・エンコードと、IEEE 754 80-bit 拡張精度浮動小数変換を提供するドメインです。

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::aiff` / `dotrs_audio_codec::au`）
- **対象リポジトリ**: `dotrs-audio`（v0.1.12、`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`）
- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **収録公開シンボル数**: 39 シンボル

> [!NOTE]
> **補助型ページ（`types/`）**
> 設定構造体・列挙型は下記の専用補助型ページに収録しています（主役ページ内リンクからも遷移できます）。
> - [`AiffEncodeOptions`](./types/AiffEncodeOptions.md) — AIFF / AIFF-C エンコード設定
> - [`AiffContainerMode`](./types/AiffContainerMode.md) — AIFF / AIFF-C 出力コンテナモード
> - [`AiffSampleEncoding`](./types/AiffSampleEncoding.md) — AIFF / AIFF-C サンプル符号化形式（全 13 種）
> - [`AuEncodeOptions`](./types/AuEncodeOptions.md) — AU / SND エンコード設定
> - [`AuSampleEncoding`](./types/AuSampleEncoding.md) — AU / SND サンプル符号化形式（全 8 種）

## Feature 条件早見表

| 対象 | `dotrs_audio` 側 Feature | `dotrs_audio_codec` 側 Feature | 備考 |
| :--- | :--- | :--- | :--- |
| `AiffContainerMode` / `AiffSampleEncoding` / `AuSampleEncoding` | `codec`（常時公開） | 常時公開 | 個別コーデック Feature 不要 |
| AIFF / AIFF-C デコーダ・エンコーダ・定数・IEEE 80-bit 変換・メモリヘルパー | `codec-aiff` | `aiff` | `encode_aiff_bytes_with_options` は `dotrs_audio` 専用 |
| AIFF / AIFF-C ファイル書き出し関数 | `all(feature = "codec-aiff", feature = "fs")` | `all(feature = "aiff", feature = "fs")` | `write_aiff_file_with_options` は `dotrs_audio` 専用 |
| AU / SND デコーダ・エンコーダ・定数・メモリヘルパー | `codec-au` | `au` | `encode_au_bytes_with_options` は `dotrs_audio` 専用 |
| AU / SND ファイル書き出し関数 | `all(feature = "codec-au", feature = "fs")` | `all(feature = "au", feature = "fs")` | `write_au_file_with_options` は `dotrs_audio` 専用 |

## 主役ページ一覧

| ページ | 主な収録シンボル | 公開数 | 概要 |
| :--- | :--- | :---: | :--- |
| [`AiffDecoder`](./AiffDecoder.md) | `AiffDecoder` | 1 | AIFF / AIFF-C ストリーミングデコーダ（`ima4` パケットキャッシュ＆フレーム精度シーク対応） |
| [`AiffEncoder`](./AiffEncoder.md) | `AiffEncoder`, `AIFC_VERSION_1`, `IMA4_PACKET_BYTES_PER_CHANNEL`, `IMA4_SAMPLES_PER_PACKET` | 4 | AIFF / AIFF-C ストリーミングエンコーダおよび関連仕様定数 |
| [`AiffHelpers`](./AiffHelpers.md) | `encode_aiff_bytes_*`, `write_aiff_file_*`, `encode_aiff_bytes_with_options`, `write_aiff_file_with_options` | 10 | AIFF / AIFF-C 一括エンコード・ファイル書き出しヘルパーと `AudioError` ブリッジ |
| [`Ieee80Conversion`](./Ieee80Conversion.md) | `decode_ieee80_f64`, `decode_ieee80_sample_rate`, `encode_ieee80_f64`, `encode_ieee80_u32` | 4 | 純粋整数ビット演算による 80-bit IEEE 754（Apple SANE BE 10 バイト）相互変換 |
| [`AuDecoder`](./AuDecoder.md) | `AuDecoder`, `AU_MAGIC`, `AU_HEADER_MIN_BYTES`, `AU_UNKNOWN_SIZE` | 4 | Sun / NeXT `.au` / `.snd` ストリーミングデコーダおよびヘッダ定数 |
| [`AuEncoderAndHelpers`](./AuEncoderAndHelpers.md) | `AuEncoder`, `encode_au_bytes_*`, `write_au_file_*`, `encode_au_bytes_with_options`, `write_au_file_with_options` | 11 | AU / SND ストリーミングエンコーダ・一括ヘルパー・`AudioError` ブリッジ |

## 関連ドメイン・クロスリファレンス

- [`codec_qoa`](../codec_qoa/index.md) — QOA（Quite OK Audio Format v1.1）非可逆圧縮コーデック
- [`CodecTraits`](../codec/AudioDecoder.md) — `AudioDecoder` / `AudioEncoder` 共通トレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`WaveSampleEncoding`](../codec/types/WaveSampleEncoding.md) — 共通サンプル符号化列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecErrorKind` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — リソース・メモリ上限検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecReadSeek` / `CodecWriteSeek` / `VecWriter` / `FileWriter`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `map_codec_error` / `pump_decoder_to_stream`
- [`G711AndAdpcm`](../codec/G711Codec.md) — G.711 A-law / mu-law 変換関数群
- [`AudioError`](../core/types/AudioError.md) — 統合クレートエラー型
