[仕様トップ](../index.md) > codec_opus ｜ [このドメインのコード例一覧へ](../../examples/codec_opus/index.md)

# codec_opus

IETF RFC 6716 / RFC 8251 Opus（SILK / Hybrid / CELT・CBR / CVBR / VBR・PLC・In-band FEC / LBRR・DTX）および RFC 7845 Ogg Opus ストリーミング層の仕様リファレンスです。

- **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **対象環境：** `#![no_std]` + `extern crate alloc`、`#![forbid(unsafe_code)]`、Rust `edition = "2024"`、`panic = "abort"`
- **必要な Cargo Feature：**
  - `dotrs-audio-codec`：`opus`（暗黙で `ogg` を有効化）。ファイル I/O 系 API は `all(feature = "opus", feature = "fs")`
  - `dotrs-audio` ブリッジ層：`codec-opus`（`codec` + `dotrs-audio-codec/opus`）。ファイル I/O 系 API は `all(feature = "codec-opus", feature = "fs")`
- **公開シンボル総数：** 75 件（`dotrs-audio-codec` 再エクスポート 67 件＋`dotrs-audio` ブリッジ関数 8 件）

## 設計規約と主要挙動

- **固定出力レート：** RFC 7845 の規定に従い、Ogg Opus デコーダおよび一括デコード関数の出力サンプルレートは 48 kHz（`OPUS_DEFAULT_SAMPLE_RATE = 48_000`）固定です。
- **ギャップレスとゲイン：** `OpusDecoder` は `pre_skip` による先頭遅延除去、EOS `granule_position` による末尾トリム、`output_gain_q8`（Q7.8 dB）の線形適用を実行します。
- **プリロール収束シーク：** `seek_to_frame` は RFC 7845 §4.6 に従い、80 ms（`OPUS_PREROLL_SAMPLES_48K = 3_840` サンプル）のプリロール収束付きでシークします。
- **エンコーダ入力変換：** `OggOpusEncoder` は任意の入力サンプルレートを Catmull-Rom 補間で 48 kHz へ変換し、`pre_skip.saturating_sub(120)` フレームのゼロ前置とサンプル精度 EOS `granule_position` トリムを自動管理します。
- **セキュリティ境界：** すべてのヘッダ解析・一括復号・メモリ書き出し API は `CodecQuota`（`dotrs-audio` ブリッジ層では `AudioQuota`）による上限検証を実施します。

## 主要リファレンス一覧

| ページ | 主な収録シンボル | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| [OpusDecoder](./OpusDecoder.md) | `OpusDecoder<R>` | RFC 7845 / RFC 6716 準拠の Ogg Opus ストリーミングデコーダ | [例](../../examples/codec_opus/OpusDecoder.md) |
| [OggOpusEncoder](./OggOpusEncoder.md) | `OggOpusEncoder<W>` | RFC 7845 / RFC 6716 準拠の Ogg Opus ストリーミングエンコーダ | [例](../../examples/codec_opus/OggOpusEncoder.md) |
| [OpusPacketDecoder](./OpusPacketDecoder.md) | `OpusPacketDecoder`, `OpusMultistreamDecoder` | 単一・マルチストリームのパケットレベル復号器（PLC / In-band FEC 対応） | [例](../../examples/codec_opus/OpusPacketDecoder.md) |
| [OpusPacketEncoder](./OpusPacketEncoder.md) | `OpusPacketEncoder`, `OpusMultistreamEncoder` | 単一・マルチストリームのパケットレベル符号化器（CBR / CVBR / VBR / DTX / FEC 対応） | [例](../../examples/codec_opus/OpusPacketEncoder.md) |
| [OpusDecodeHelpers](./OpusDecodeHelpers.md) | `decode_opus_bytes_*`, `decode_opus_file_*`（11 件） | `dotrs-audio-codec` および `dotrs-audio` ブリッジ層の一括デコード関数群 | [例](../../examples/codec_opus/OpusDecodeHelpers.md) |
| [OpusEncodeHelpers](./OpusEncodeHelpers.md) | `encode_opus_bytes_*`, `write_opus_file_*`（10 件） | `dotrs-audio-codec` および `dotrs-audio` ブリッジ層の一括エンコード関数群 | [例](../../examples/codec_opus/OpusEncodeHelpers.md) |
| [OpusRangeAndDsp](./OpusRangeAndDsp.md) | `RangeDecoder`, `OpusRangeEncoder`, 自由関数 12 件 | RFC 6716 §4.1 双方向レンジ符号化器、CWRS、CELT IMDCT、パケット解析関数群 | [例](../../examples/codec_opus/OpusRangeAndDsp.md) |
| [OpusConstants](./OpusConstants.md) | `OPUS_*` 定数（15 件） | サンプルレート・ビットレート・`pre_skip`・マジック・上限値の公開定数群 | [例](../../examples/codec_opus/OpusConstants.md) |

> [!NOTE]
> オプション・ヘッダ・ギャップレス／ループ情報・パケット解析型・列挙型の補助ページは主役ページ本文および以下のリンクから参照できます。
>
> - [OpusDecodeOptions](./types/OpusDecodeOptions.md)（`OpusDecodeOptions`, `OpusDecodedAudio<T>`）
> - [OpusEncodeOptions](./types/OpusEncodeOptions.md)（`OpusEncodeOptions`, `OggOpusEncodeOptions`）
> - [OpusHeadAndTags](./types/OpusHeadAndTags.md)（`OpusHead`, `OpusTags`, `OpusTagEntry`）
> - [OpusGaplessAndLoop](./types/OpusGaplessAndLoop.md)（`OpusGaplessInfo`, `OpusLoopInfo`）
> - [OpusPacketTypes](./types/OpusPacketTypes.md)（`OpusPacketToc`, `OpusParsedPacket`, `OpusFrameInfo`）
> - [OpusModeEnums](./types/OpusModeEnums.md)（`OpusBandwidth`, `OpusFrameDuration`, `OpusMode`, `OpusSampleRate`）
> - [OpusEncoderEnums](./types/OpusEncoderEnums.md)（`OpusApplication`, `OpusBitrateMode`, `OpusModePolicy`）
