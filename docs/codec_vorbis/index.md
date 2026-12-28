[仕様トップ](../index.md) > codec_vorbis ｜ [このドメインのコード例一覧へ](../../examples/codec_vorbis/index.md)

# codec_vorbis

Xiph.Org Vorbis I 仕様準拠の Ogg Vorbis I ストリーミングエンコーダ・デコーダ、ループタグ解析、ビット入出力、MDCT / IMDCT・ハイブリッド窓関数、Floor / Residue / Mapping 符号化・復号パイプラインおよび一括変換ヘルパーを提供するドメインです。

- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **設計方針**: 外部クレート依存ゼロ・`#![no_std]`（`alloc` 使用）・`#![forbid(unsafe_code)]`・Panic-Free・全 3 環境（Windows / Linux glibc / Linux musl）0 ULP 決定論演算
- **必要 Cargo Feature**:
  - `dotrs-audio-codec` 直接利用: `vorbis`（自動的に `ogg` を有効化）。ファイル I/O 系ヘルパーは追加で `fs`（`dotrs/fs`）。
  - `dotrs-audio` 経由利用: `codec-vorbis`（自動的に `codec`・`codec-ogg`・`dotrs-audio-codec/vorbis` を有効化）。ファイル I/O 系ヘルパーは追加で `fs`。
- **収録公開シンボル総数**: 97 件（`dotrs-audio-codec` 非 `fs`: 85 件 ＋ `dotrs-audio-codec` `fs`: 4 件 ＋ `dotrs-audio` ブリッジ非 `fs`: 4 件 ＋ `dotrs-audio` ブリッジ `fs`: 4 件）

> [!NOTE]
> オプション型・ヘッダ構造体・コードブック・Floor・Residue・Mapping などの補助データ型（計 20 シンボル）は、この一覧表には含めず `types/` 配下の 8 ページ（`VorbisDecodeOptions`・`VorbisEncodeOptions`・`VorbisCommentAndLoop`・`VorbisIdentAndSetup`・`VorbisCodebook`・`VorbisFloorTypes`・`VorbisResidueTypes`・`VorbisMappingTypes`）に整理しています。各主役ページの「関連補助型」および引数・戻り値のリンクから遷移してください。

## 主役リファレンス一覧

| ページ | 収録数 | 概要 | コード例 |
| :--- | ---: | :--- | :--- |
| [VorbisDecoder](./VorbisDecoder.md) | 1 | Ogg Vorbis I ストリーミング復号・シーク・ループタグ取得・連鎖ストリーム継続 | [例](../../examples/codec_vorbis/VorbisDecoder.md) |
| [VorbisEncoder](./VorbisEncoder.md) | 2 | `OggVorbisEncoder` および短縮エイリアス `VorbisEncoder` によるストリーミング符号化 | [例](../../examples/codec_vorbis/VorbisEncoder.md) |
| [VorbisDecodeHelpers](./VorbisDecodeHelpers.md) | 11 | バイト列・ファイル一括デコード関数群（`CodecQuota` 版 7 件 ＋ `AudioQuota` ブリッジ版 4 件） | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md) |
| [VorbisEncodeHelpers](./VorbisEncodeHelpers.md) | 10 | バイト列・ファイル一括エンコード関数群（`CodecResult` 版 6 件 ＋ `AudioQuota` ブリッジ版 4 件） | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md) |
| [VorbisBitIo](./VorbisBitIo.md) | 7 | LSB-first ビットリーダ／ライターおよび Vorbis I §9.2 数値ヘルパー関数群 | [例](../../examples/codec_vorbis/VorbisBitIo.md) |
| [VorbisMdctAndWindow](./VorbisMdctAndWindow.md) | 9 | 高速 `O(N log N)` MDCT / IMDCT、スロープ窓、Overlap-Add、過渡検出器 | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md) |
| [VorbisFloorResidueCoupling](./VorbisFloorResidueCoupling.md) | 15 | Floor 1 / Residue 符号化・補間、Square-Polar ステレオ結合、ヘッダパケット生成 | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md) |
| [VorbisConstants](./VorbisConstants.md) | 22 | コードブック番号・Lattice 定数・ヘッダ識別子・品質／ブロックサイズ既定値 | [例](../../examples/codec_vorbis/VorbisConstants.md) |

## Feature と公開経路

| 利用クレート | Feature | 有効になる API 範囲 |
| :--- | :--- | :--- |
| `dotrs-audio-codec` | `vorbis` | デコーダ・エンコーダ・バイト列ヘルパー・ビット I/O・DSP・定数・補助型（85 件） |
| `dotrs-audio-codec` | `vorbis` + `fs` | 上記に加えファイル入出力ヘルパー 4 件（計 89 件） |
| `dotrs-audio` | `codec-vorbis` | `dotrs_audio::codec` 再公開（上記 85 件 ＋ `AudioQuota` ブリッジ 4 件） |
| `dotrs-audio` | `codec-vorbis` + `fs` | `dotrs_audio::codec` 再公開（全 97 件） |

> [!TIP]
> 再生ストリームへの直接供給や統一エラー変換（`AudioError` / `AudioQuota`）を重視する場合は `dotrs-audio` の `codec-vorbis` Feature とブリッジ関数（[codec_bridge](../codec/DecoderStreamBridge.md)）を利用してください。下層コンテナの Ogg ページ操作は [codec_ogg](../codec_ogg/index.md)、共通トレイト・I/O アダプタは [codec_core](../codec/index.md) を参照してください。

## 関連ドメイン・標準ライブラリ

- [codec_core](../codec/index.md) — `AudioDecoder`・`AudioEncoder`・`AudioStreamInfo`・`CodecQuota`・`CodecError`・`CodecRead` / `CodecSeek` / `CodecWrite`
- [codec_ogg](../codec_ogg/index.md) — `OggDemuxer`・`OggMuxer`・`OggPacket`・`DEFAULT_OGG_STREAM_SERIAL`
- [codec_bridge](../codec/DecoderStreamBridge.md) — `map_codec_error`・`quota_to_codec_quota`・`pump_decoder_to_stream`
- [core](../core/index.md) — `AudioQuota`・`AudioError`・`AudioErrorKind`
- `dotrs::System::MathF`（外部 `dotrs-doc` 参照） — 決定論的初等関数・`scale_b`
- `dotrs::System::IO::{AsPath, Path}`（外部 `dotrs-doc` `fs` Feature 参照） — ファイルパス抽象化
