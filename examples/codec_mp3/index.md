[サンプル集トップ](../index.md) > codec_mp3 ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/index.md)

# codec_mp3 コード例集

本ディレクトリでは `dotrs-audio`（`MITNC-1.0 OR Commercial` デュアルライセンス）の `codec_mp3` ドメインに対する Panic-Free かつ直接添字ゼロ・範囲スライスゼロのコード例を収録します。

## 主役ページ（7 件）

| ページ | 概要 | 仕様リファレンス |
| :--- | :--- | :--- |
| [Mp3Decoder](./Mp3Decoder.md) | シーク可能／ストリーミング開通・復号・0 ULP シーク・情報取得 | [仕様](../../docs/codec_mp3/Mp3Decoder.md) |
| [Mp3DecodeHelpers](./Mp3DecodeHelpers.md) | `dotrs-audio-codec` および `codec_bridge` 一括復号ヘルパー | [仕様](../../docs/codec_mp3/Mp3DecodeHelpers.md) |
| [Mp3FrameHeader](./Mp3FrameHeader.md) | 4 バイトヘッダ解析・CRC-16・同期探索・末尾タグ接頭辞判定 | [仕様](../../docs/codec_mp3/Mp3FrameHeader.md) |
| [Mp3BitIo](./Mp3BitIo.md) | `Mp3BitReader` および `Mp3BitReservoir` 全メソッド例 | [仕様](../../docs/codec_mp3/Mp3BitIo.md) |
| [Mp3TagsAndGapless](./Mp3TagsAndGapless.md) | Synchsafe 復号・ID3v2/末尾タグ処理・VBR/LAME 解析 | [仕様](../../docs/codec_mp3/Mp3TagsAndGapless.md) |
| [Mp3HuffmanAndRequant](./Mp3HuffmanAndRequant.md) | サイド情報・スケールファクタ・ハフマン・逆量子化・MS/IS・Alias Reduction | [仕様](../../docs/codec_mp3/Mp3HuffmanAndRequant.md) |
| [Mp3SynthAndTables](./Mp3SynthAndTables.md) | 合成テーブル構築・IMDCT・ポリフェーズ合成・バンド参照関数 | [仕様](../../docs/codec_mp3/Mp3SynthAndTables.md) |

## 補助型ページ（7 件）

| ページ | 概要 | 仕様リファレンス |
| :--- | :--- | :--- |
| [Mp3DecodeOptions](./types/Mp3DecodeOptions.md) | デコードオプション構築・参照および `Mp3DecodedAudio` | [仕様](../../docs/codec_mp3/types/Mp3DecodeOptions.md) |
| [Mp3GaplessInfo](./types/Mp3GaplessInfo.md) | ギャップレス情報・トリム再計算・論理フレーム数算出 | [仕様](../../docs/codec_mp3/types/Mp3GaplessInfo.md) |
| [Mp3TagTypes](./types/Mp3TagTypes.md) | `Id3v2SkipResult` および `ItunSmpbInfo` 利用例 | [仕様](../../docs/codec_mp3/types/Mp3TagTypes.md) |
| [MpegVersion](./types/MpegVersion.md) | MPEG バージョン変換・グラニュール/サンプル数取得 | [仕様](../../docs/codec_mp3/types/MpegVersion.md) |
| [Mp3ChannelMode](./types/Mp3ChannelMode.md) | チャンネルモード変換・チャンネル数・サイド情報長 | [仕様](../../docs/codec_mp3/types/Mp3ChannelMode.md) |
| [Mp3SideInfo](./types/Mp3SideInfo.md) | `Mp3SideInfo`・`GranuleInfo`・`ScaleFactors` 操作例 | [仕様](../../docs/codec_mp3/types/Mp3SideInfo.md) |
| [Mp3ChannelSynthState](./types/Mp3ChannelSynthState.md) | 合成状態バッファの初期化・リセット | [仕様](../../docs/codec_mp3/types/Mp3ChannelSynthState.md) |
