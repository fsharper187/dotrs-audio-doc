[仕様トップ](../index.md) > codec_qoa ｜ [このドメインのコード例一覧へ](../../examples/codec_qoa/index.md)

# codec_qoa

QOA（Quite OK Audio Format v1.1）非可逆圧縮オーディオ形式（4-tap Sign-Sign LMS 適応予測・20 サンプル／スライス・最大 256 スライス＝5,120 サンプル／フレーム・1〜31ch・1〜16,777,215 Hz）のストリーミング／一括デコード・エンコードおよび低水準プリミティブ・定数・テーブルを提供するドメインです。

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa`）
- **対象リポジトリ**: `dotrs-audio`（v0.1.12、`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`）
- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **収録公開シンボル数**: 41 シンボル（`fs` 非依存 35 ＋ `fs` 書き出し 4 ＋ `dotrs_audio` ブリッジ 2）

> [!NOTE]
> **補助型ページ（`types/`）**
> エンコード設定構造体・ヘッダ／LMS 状態型は下記の専用補助型ページに収録しています（主役ページ内リンクからも遷移できます）。
> - [`QoaEncodeOptions`](./types/QoaEncodeOptions.md) — QOA エンコード設定（静的／ストリーミングヘッダ選択）
> - [`QoaHeaderAndLms`](./types/QoaHeaderAndLms.md) — `QoaFrameHeader` / `QoaLms` の 2 型

## Feature 条件早見表

| 対象 | `dotrs_audio` 側 Feature | `dotrs_audio_codec` 側 Feature | 備考 |
| :--- | :--- | :--- | :--- |
| QOA デコーダ・エンコーダ・一括メモリヘルパー・プリミティブ・定数・補助型 | `codec-qoa` | `qoa` | `encode_qoa_bytes_with_options` は `dotrs_audio` 専用 |
| QOA ファイル書き出し関数 | `all(feature = "codec-qoa", feature = "fs")` | `all(feature = "qoa", feature = "fs")` | `write_qoa_file_with_options` は `dotrs_audio` 専用 |

## 主役ページ一覧

| ページ | 主な収録シンボル | 公開数 | 概要 |
| :--- | :--- | :---: | :--- |
| [`QoaDecoder`](./QoaDecoder.md) | `QoaDecoder` | 1 | QOA ストリーミングデコーダ（静的 O(1) シーク／ストリーミング索引二分探索対応） |
| [`QoaEncoder`](./QoaEncoder.md) | `QoaEncoder` | 1 | QOA ストリーミングエンコーダ（16 候補枝刈り探索＋LMS 重み発散抑止） |
| [`QoaHelpers`](./QoaHelpers.md) | `decode_qoa_bytes_*`, `encode_qoa_bytes_*`, `write_qoa_file_*`, `*_with_options` | 14 | 一括デコード・エンコード・ファイル書き出しヘルパーと `AudioError` ブリッジ |
| [`QoaPrimitives`](./QoaPrimitives.md) | `expected_qoa_frame_bytes`, `pack_qoa_slice`, `qoa_*`, `QOA_*` | 22 | スライス梱包・固定小数点除算・量子化関数 7 件および仕様定数／テーブル 15 件 |

## 関連ドメイン・クロスリファレンス

- [`codec_aiff_au`](../codec_aiff_au/index.md) — AIFF / AIFF-C および Sun / NeXT AU コーデック
- [`CodecTraits`](../codec/AudioDecoder.md) — `AudioDecoder` / `AudioEncoder` / `decode_all_*`
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`WaveSampleEncoding`](../codec/types/WaveSampleEncoding.md) — 共通サンプル符号化列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecErrorKind` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — リソース・メモリ上限検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecRead` / `CodecSeek` / `CodecWrite` / `SliceReader` / `VecWriter` / `FileWriter`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `map_codec_error` / `open_decoder_from_bytes`
- [`AudioError`](../core/types/AudioError.md) — 統合クレートエラー型
