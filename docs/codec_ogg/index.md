[仕様トップ](../index.md) > codec_ogg ｜ [このドメインのコード例一覧へ](../../examples/codec_ogg/index.md)

# `codec_ogg` ドメイン仕様リファレンス

RFC 3533 / RFC 5334 標準準拠の Ogg コンテナ層（ページ構造・直接 MSB-first CRC-32・再同期リーダー・ストリーミングデマルチプレクサ・マルチプレクサ・Granule Position 二分探索シーク・BOS 識別・`dotrs-audio` ブリッジ層）の仕様リファレンスです。

- 対象クレート：`dotrs-audio-codec`（`v0.1.12` / `edition = "2024"` / `#![no_std]` / `#![forbid(unsafe_code)]`）および `dotrs-audio`（ブリッジ層）
- 正規 Rust パス：`dotrs_audio::codec::*`（`dotrs-audio-codec` 直接利用時は `dotrs_audio_codec::*`）
- 収録公開シンボル数：計 45 件（`dotrs-audio-codec` 39 件 ＋ `dotrs-audio` ブリッジ 6 件）
- ライセンス：`MITNC-1.0 OR Commercial`（デュアルライセンス）

## 主役リファレンス一覧

| ページ | 概要 | 収録シンボル数 | コード例 |
| :--- | :--- | ---: | :--- |
| [OggDemuxer](./OggDemuxer.md) | ストリーミング Ogg パケット再構成デマルチプレクサと Granule 二分探索シーク | 1 | [例](../../examples/codec_ogg/OggDemuxer.md) |
| [OggMuxer](./OggMuxer.md) | 255 レーシング規則・BOS/EOS/連鎖ストリーム対応の Ogg ページマルチプレクサ | 1 | [例](../../examples/codec_ogg/OggMuxer.md) |
| [OggSyncReader](./OggSyncReader.md) | 先読みバッファ付き Ogg ページ再同期リーダーおよび `sync_next_page` | 2 | [例](../../examples/codec_ogg/OggSyncReader.md) |
| [OggProbeAndHelpers](./OggProbeAndHelpers.md) | プローブ・デマルチプレクス・マルチプレクス・BOS 解析ヘルパーと `AudioQuota` ブリッジ関数群 | 16 | [例](../../examples/codec_ogg/OggProbeAndHelpers.md) |
| [OggCrc32](./OggCrc32.md) | RFC 3533 §6 直接 MSB-first CRC-32 計算関数・定数（生成多項式 `0x04C1_1DB7`） | 6 | [例](../../examples/codec_ogg/OggCrc32.md) |
| [OggConstants](./OggConstants.md) | キャプチャパターン・ヘッダ長・セグメント上限・既定シリアル番号などの定数群 | 10 | [例](../../examples/codec_ogg/OggConstants.md) |

> [!NOTE]
> 補助型（オプション型・BOS 情報・パケット・ページ・シーク結果）の 6 ページ（[OggBosInfo](./types/OggBosInfo.md)、[OggPacket](./types/OggPacket.md)、[OggPage](./types/OggPage.md)、[OggDemuxOptions](./types/OggDemuxOptions.md)、[OggMuxOptions](./types/OggMuxOptions.md)、[OggSeekResult](./types/OggSeekResult.md)）は `docs/codec_ogg/types/` 配下に整理しており、各主役ページ内の型リンクから遷移できます。

## Cargo Feature 要件

| クレート | Feature 条件 | 有効化される機能 |
| :--- | :--- | :--- |
| `dotrs-audio-codec` | `ogg` | Ogg コンテナ層本体（CRC-32・ページ構造・`OggSyncReader`・`OggDemuxer`・`OggMuxer`・シーク・`probe_ogg_header_codec`・`probe_ogg_stream`・`probe_ogg_bytes`・`demux_ogg_bytes`・`mux_ogg_bytes`） |
| `dotrs-audio-codec` | `all(feature = "ogg", feature = "fs")` | ファイル I/O 関数 3 件（`probe_ogg_file`, `demux_ogg_file`, `write_ogg_file`） |
| `dotrs-audio` | `codec-ogg` | `AudioQuota` / `AudioError` ブリッジ関数 3 件（`probe_ogg_bytes_with_quota`, `demux_ogg_bytes_with_quota`, `mux_ogg_bytes_with_options`） |
| `dotrs-audio` | `all(feature = "codec-ogg", feature = "fs")` | ファイル I/O ブリッジ関数 3 件（`probe_ogg_file_with_quota`, `demux_ogg_file_with_quota`, `write_ogg_file_with_options`） |

`dotrs-audio-codec` の `opus` および `vorbis` Feature（`dotrs-audio` 側の `codec-opus` および `codec-vorbis`）は、それぞれ `ogg`（`codec-ogg`）を依存 Feature として自動的に有効化します。

## 準拠規格と設計特徴

- **RFC 3533 / RFC 5334 標準準拠**：固定 27 バイトヘッダ・255 レーシング規則・`header_type_flag`（`CONTINUED` / `BOS` / `EOS`）・ストリーム構造バージョン `0` を厳格に扱います。
- **直接 MSB-first CRC-32**：生成多項式 `0x04C1_1DB7`（`refin = false` / `refout = false` / 初期値 `0` / 最終 XOR `0`）により、ページ全体を複製せずにチェックサムを算出・検証します。
- **Chained Ogg 対応**：`OggDemuxOptions::with_allow_chained_streams(true)` および `OggMuxer::begin_chained_stream` により、`EOS` 後の連鎖論理ストリームに対応します。
- **Granule Position 二分探索シーク**：最大 48 ステップの二分探索と 64 KiB 以下の線形走査を組み合わせ、ページ末尾の未完了継続セグメントを保持して着地します。
- **決定論的デフォルトとクォータ防御**：OS 乱数に依存しない既定シリアル番号（`1`）を採用し、`CodecQuota` / `AudioQuota` でパケットサイズ・スキップページ数・総出力バイト数を制限します。

## 関連ドメイン

- [core](../core/index.md)（`AudioQuota` / `AudioError`）
- [codec](../codec/index.md)（`CodecQuota` / `CodecError` / `CodecRead` / `CodecSeek` / `CodecWrite` / `AudioDecoder` / `ContainerFormat`）
- [codec_opus](../codec_opus/index.md)（Ogg Opus ストリーム入出力）
- [codec_vorbis](../codec_vorbis/index.md)（Ogg Vorbis ストリーム入出力）
- [codec_flac](../codec_flac/index.md)（Ogg FLAC BOS ヘッダ識別との連携）
