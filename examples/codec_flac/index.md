[サンプル集トップ](../index.md) > codec_flac ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/index.md)

# codec_flac コード例一覧

`codec_flac` ドメインの全コード例ページをまとめています。すべてのコード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

---

## 主役コード例一覧

| ページ | 収録シンボル数 | 内容 | 仕様 |
| :--- | ---: | :--- | :--- |
| [FlacDecoder](./FlacDecoder.md) | 1 | ストリーミング復号・生真値 `i32` 取得・シーク・メタデータ参照 | [仕様](../../docs/codec_flac/FlacDecoder.md) |
| [FlacEncoder](./FlacEncoder.md) | 1 | ストリーミング符号化・右詰め生真値 `i32` 書込・`finalize` | [仕様](../../docs/codec_flac/FlacEncoder.md) |
| [FlacDecodeHelpers](./FlacDecodeHelpers.md) | 13 | インメモリ・ファイル・`dotrs-audio` ブリッジ一括デコード | [仕様](../../docs/codec_flac/FlacDecodeHelpers.md) |
| [FlacEncodeHelpers](./FlacEncodeHelpers.md) | 13 | インメモリ・ファイル・`dotrs-audio` ブリッジ一括エンコード | [仕様](../../docs/codec_flac/FlacEncodeHelpers.md) |
| [FlacMd5AndCrc](./FlacMd5AndCrc.md) | 5 | `FlacMd5` ストリーミング／一括計算、CRC-8 / CRC-16 算出 | [仕様](../../docs/codec_flac/FlacMd5AndCrc.md) |
| [FlacConstants](./FlacConstants.md) | 8 | 全 8 公開定数の安全な参照・マジック照合例 | [仕様](../../docs/codec_flac/FlacConstants.md) |

> [!NOTE]
> `types/` 配下の補助型 7 ページのコード例は下記リンクから参照できます。
>
> * [FlacDecodeOptions](./types/FlacDecodeOptions.md) — デコードオプション構築・取得
> * [FlacEncodeOptions](./types/FlacEncodeOptions.md) — エンコードオプション構築・実効値確認
> * [FlacCompressionLevel](./types/FlacCompressionLevel.md) — 圧縮レベル変換・既定値確認
> * [FlacStereoMode](./types/FlacStereoMode.md) — `FlacStereoMode`・`FlacChannelAssignment`
> * [FlacStreamInfo](./types/FlacStreamInfo.md) — `STREAMINFO` の解析・符号化・MD5 有無判定
> * [FlacFrameHeader](./types/FlacFrameHeader.md) — `FlacFrameHeader`・`FlacFrameIndexEntry`
> * [FlacMetadataTypes](./types/FlacMetadataTypes.md) — `FlacSeekPoint`・`FlacVorbisComments`
