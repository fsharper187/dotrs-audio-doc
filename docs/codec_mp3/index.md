[仕様トップ](../index.md) > codec_mp3 ｜ [このドメインのコード例一覧へ](../../examples/codec_mp3/index.md)

# codec_mp3

ISO/IEC 11172-3（MPEG-1）/ ISO/IEC 13818-3（MPEG-2 LSF）/ MPEG-2.5 Layer III（MP3）に対応するストリーミングデコーダ、ギャップレス解析、低レベル復号パイプラインおよび DSP 合成テーブル群を提供するドメインです。外部クレート依存ゼロ・`#![no_std]`・`#![forbid(unsafe_code)]` で設計され、`dotrs::System::MathF` のみを用いて 0 ULP の決定論的復号を実現します。

- **対象リポジトリ：** `dotrs-audio`（バージョン `0.1.12`）
- **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **主クレート / Feature：** `dotrs-audio-codec`（`mp3`、ファイル入出力は `all(mp3, fs)`）
- **ブリッジ / Feature：** `dotrs-audio`（`codec-mp3`、ファイル入出力は `all(codec-mp3, fs)`）
- **再公開ルート：** `dotrs_audio_codec::*`、`dotrs_audio::codec::*`、`dotrs_audio::codec_bridge::*`
- **収録公開シンボル数：** 80 件（`dotrs-audio-codec` 側 76 件 ＋ `dotrs-audio` ブリッジ側 4 件）

## 主な特徴

- **マルチ規格対応：** MPEG-1（44.1 / 48 / 32 kHz）、MPEG-2 LSF（22.05 / 24 / 16 kHz）、MPEG-2.5（11.025 / 12 / 8 kHz）の全 9 サンプルレートおよび Mono / Stereo / Joint Stereo（MS / Intensity）/ Dual Channel に対応します。
- **0 ULP 決定論復号とシーク：** `dotrs::System::MathF`（`cbrt`・`exp2`・`sin`・`cos`・`sin_cos`・`sqrt`）のみを使用します。`seek_to_frame` ではビットリザーバ事前充填（最大 512 バイト遡り）と直前最大 2 フレームの通常復号ウォームアップにより、IMDCT およびポリフェーズ状態を完全収束させた 0 ULP サンプル精度シークを行います。
- **タグ処理とギャップレス再生：** 先頭の連続 ID3v2（v2.2 / v2.3 / v2.4）およびゼロパディングのスキップ、末尾の ID3v1 / ID3v1+ / APEv1-v2 / Lyrics3v2 の反復除去、`Xing` / `Info` / `LAME` / `Lavc` / `Lavf` / `GOGO` / `VBRI` および `iTunSMPB` によるギャップレストリムに対応します。
- **ストリーミング・一括の両モード：** シーク可能ストリーム（`CodecReadSeek`）と順次読み取りストリーム（`CodecRead`）の双方に対応し、一括デコードヘルパーと `AudioOutputStream` 向けブリッジも備えます。

## 主要リファレンス一覧

| ページ | 収録数 | 概要 | コード例 |
| :--- | :-: | :--- | :--- |
| [Mp3Decoder](./Mp3Decoder.md) | 1 | `AudioDecoder` 実装のシーク可能／ストリーミング MP3 デコーダ | [コード例](../../examples/codec_mp3/Mp3Decoder.md) |
| [Mp3DecodeHelpers](./Mp3DecodeHelpers.md) | 11 | バイト列・ファイル向け一括デコード関数と `codec_bridge` 変換関数 | [コード例](../../examples/codec_mp3/Mp3DecodeHelpers.md) |
| [Mp3FrameHeader](./Mp3FrameHeader.md) | 7 | フレームヘッダ解析・定数・CRC-16・2 フレーム連続同期探索・末尾タグ接頭辞判定 | [コード例](../../examples/codec_mp3/Mp3FrameHeader.md) |
| [Mp3BitIo](./Mp3BitIo.md) | 3 | MSB-first 境界安全ビットリーダと固定容量 4,096 バイトビットリザーバ | [コード例](../../examples/codec_mp3/Mp3BitIo.md) |
| [Mp3TagsAndGapless](./Mp3TagsAndGapless.md) | 6 | `MP3_DECODER_DELAY`・Synchsafe 復号・ID3v2/末尾タグ処理・VBR/LAME 解析 | [コード例](../../examples/codec_mp3/Mp3TagsAndGapless.md) |
| [Mp3HuffmanAndRequant](./Mp3HuffmanAndRequant.md) | 11 | サイド情報・スケールファクタ・ハフマン復号・0 ULP 逆量子化・MS/IS・Alias Reduction | [コード例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md) |
| [Mp3SynthAndTables](./Mp3SynthAndTables.md) | 28 | IMDCT・32 帯域ポリフェーズ合成・合成テーブル・ハフマンおよび周波数バンド定数群 | [コード例](../../examples/codec_mp3/Mp3SynthAndTables.md) |

> [!NOTE]
> `Mp3DecodeOptions`、`Mp3DecodedAudio`、`Mp3GaplessInfo`、`Mp3VbrHeaderKind`、`VbrTagParseResult`、`Id3v2SkipResult`、`ItunSmpbInfo`、`MpegVersion`、`Mp3ChannelMode`、`Mp3SideInfo`、`GranuleInfo`、`ScaleFactors`、`Mp3ChannelSynthState` などの補助型は `types/` 配下ページで定義し、各主役ページ内リンクから遷移できます。

## Cargo Feature 設定ガイド

| 公開ルート | Feature 条件 | 収録対象 |
| :--- | :--- | :--- |
| `dotrs_audio_codec::*` | `mp3` | MP3 型・定数・低レベルおよびバイト列復号関数（74 件） |
| `dotrs_audio_codec::*` | `all(mp3, fs)` | `decode_mp3_file_f32`・`decode_mp3_file_f32_with_gapless`（2 件） |
| `dotrs_audio::codec::*` | `codec-mp3` | `dotrs_audio_codec::*` 74 件の再公開 ＋ `codec_bridge` バイト列関数 2 件 |
| `dotrs_audio::codec::*` | `all(codec-mp3, fs)` | `dotrs_audio_codec::*` ファイル関数 2 件の再公開 ＋ `codec_bridge` ファイル関数 2 件 |
| `dotrs_audio::codec_bridge::*` | `codec-mp3` | `decode_mp3_bytes_to_f32`・`decode_mp3_bytes_with_gapless`（2 件） |
| `dotrs_audio::codec_bridge::*` | `all(codec-mp3, fs)` | `decode_mp3_file_to_f32`・`decode_mp3_file_with_gapless`（2 件） |

`dotrs-audio-codec` の `mp3` Feature は `all-codecs` および既定 Feature（`default = ["fs", "all-codecs"]`）に含まれます。`dotrs-audio` の `codec-mp3` Feature は `["codec", "dotrs-audio-codec/mp3"]` を有効化します。

## `codec_bridge` とエラー・クォータ変換

`dotrs-audio::codec_bridge` 側の 4 関数は、アプリ層で扱う `AudioQuota` を `quota_to_codec_quota` で `CodecQuota` へ変換して `dotrs-audio-codec` の一括復号関数を呼び出し、発生した `CodecError` を日本語メッセージを保持したまま `map_codec_error` で `AudioError` へ変換して返します。ストリーミング再生へ接続する場合は [codec_bridge](../codec/DecoderStreamBridge.md) の `pump_decoder_to_stream` や `fill_stream_from_decoder` と組み合わせます。

## 関連ドメイン

- [codec_common / AudioDecoder](../codec/AudioDecoder.md) — 共通ストリーミングデコーダトレイト
- [codec_common / CodecError](../codec/types/CodecError.md) — 共通エラー型
- [codec_common / CodecQuota](../codec/CodecQuota.md) — リソース上限クォータ
- [codec_common / CodecIo](../codec/CodecIoStreams.md) — `CodecRead` / `CodecReadSeek` / `SliceReader` / `FileReader`
- [codec_probe](../codec/ContainerProbe.md) — コンテナ自動判別と統一デコーダオープン
- [codec_bridge](../codec/DecoderStreamBridge.md) — `AudioError` / `AudioQuota` 変換と出力ストリーム接続
- [core / AudioError](../core/types/AudioError.md) — コアエラー型
- [core / AudioQuota](../core/AudioQuota.md) — コアクォータ型
