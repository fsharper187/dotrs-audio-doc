[サンプル集トップ](../index.md) > codec_opus ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/index.md)

# codec_opus コード例一覧

IETF RFC 6716 / RFC 8251 Opus および RFC 7845 Ogg Opus ストリーミング層の Panic-Free・添字ゼロ Rust コード例集です。

- **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **対象 Feature：** `dotrs-audio-codec` の `opus`（ファイル I/O 例は `all(feature = "opus", feature = "fs")`）、`dotrs-audio` の `codec-opus`（ファイル I/O 例は `all(feature = "codec-opus", feature = "fs")`）

## 主要ページのコード例

| ページ | 内容 | 仕様 |
| :--- | :--- | :--- |
| [OpusDecoder](./OpusDecoder.md) | Ogg Opus ストリーミング復号・メタ情報取得・プリロールシーク | [仕様](../../docs/codec_opus/OpusDecoder.md) |
| [OggOpusEncoder](./OggOpusEncoder.md) | Ogg Opus ストリーミング符号化・各サンプル型入力・EOS 確定 | [仕様](../../docs/codec_opus/OggOpusEncoder.md) |
| [OpusPacketDecoder](./OpusPacketDecoder.md) | 単一・マルチストリームパケット復号・PLC・In-band FEC（LBRR） | [仕様](../../docs/codec_opus/OpusPacketDecoder.md) |
| [OpusPacketEncoder](./OpusPacketEncoder.md) | 単一・マルチストリームパケット符号化・チャネルマッピング | [仕様](../../docs/codec_opus/OpusPacketEncoder.md) |
| [OpusDecodeHelpers](./OpusDecodeHelpers.md) | バイト列・ファイル一括デコードおよび `dotrs-audio` ブリッジ関数 | [仕様](../../docs/codec_opus/OpusDecodeHelpers.md) |
| [OpusEncodeHelpers](./OpusEncodeHelpers.md) | バイト列・ファイル一括エンコードおよび `dotrs-audio` ブリッジ関数 | [仕様](../../docs/codec_opus/OpusEncodeHelpers.md) |
| [OpusRangeAndDsp](./OpusRangeAndDsp.md) | `RangeDecoder` / `OpusRangeEncoder`・CWRS・CELT IMDCT・パケット解析 | [仕様](../../docs/codec_opus/OpusRangeAndDsp.md) |
| [OpusConstants](./OpusConstants.md) | 公開定数 15 件の利用例 | [仕様](../../docs/codec_opus/OpusConstants.md) |

## 補助型ページのコード例

| ページ | 対象型 | 仕様 |
| :--- | :--- | :--- |
| [OpusDecodeOptions](./types/OpusDecodeOptions.md) | `OpusDecodeOptions`, `OpusDecodedAudio<T>` | [仕様](../../docs/codec_opus/types/OpusDecodeOptions.md) |
| [OpusEncodeOptions](./types/OpusEncodeOptions.md) | `OpusEncodeOptions`, `OggOpusEncodeOptions` | [仕様](../../docs/codec_opus/types/OpusEncodeOptions.md) |
| [OpusHeadAndTags](./types/OpusHeadAndTags.md) | `OpusHead`, `OpusTags`, `OpusTagEntry` | [仕様](../../docs/codec_opus/types/OpusHeadAndTags.md) |
| [OpusGaplessAndLoop](./types/OpusGaplessAndLoop.md) | `OpusGaplessInfo`, `OpusLoopInfo` | [仕様](../../docs/codec_opus/types/OpusGaplessAndLoop.md) |
| [OpusPacketTypes](./types/OpusPacketTypes.md) | `OpusPacketToc`, `OpusParsedPacket`, `OpusFrameInfo` | [仕様](../../docs/codec_opus/types/OpusPacketTypes.md) |
| [OpusModeEnums](./types/OpusModeEnums.md) | `OpusBandwidth`, `OpusFrameDuration`, `OpusMode`, `OpusSampleRate` | [仕様](../../docs/codec_opus/types/OpusModeEnums.md) |
| [OpusEncoderEnums](./types/OpusEncoderEnums.md) | `OpusApplication`, `OpusBitrateMode`, `OpusModePolicy` | [仕様](../../docs/codec_opus/types/OpusEncoderEnums.md) |
