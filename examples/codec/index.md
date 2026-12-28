[サンプル集トップ](../index.md) > codec ｜ [仕様リファレンスへ戻る](../../docs/codec/index.md)

# codec コード例一覧

`codec` ドメイン（`dotrs_audio::codec` / `dotrs_audio_codec`）の共通基盤 API の実行可能な Safe Rust コード例です。すべてのコード例は Panic-Free・添字ゼロ規約に従って記述されています。

* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 主役コード例一覧

| ページ | 内容 | 仕様 |
| :--- | :--- | :--- |
| [AudioDecoder](./AudioDecoder.md) | `AudioDecoder` 各メソッドと `decode_all_*` | [仕様](../../docs/codec/AudioDecoder.md) |
| [AudioEncoder](./AudioEncoder.md) | `AudioEncoder` 各メソッドと無音書き込み・確定 | [仕様](../../docs/codec/AudioEncoder.md) |
| [CodecQuota](./CodecQuota.md) | `CodecQuota` 全 28 メソッドと `quota_to_codec_quota` | [仕様](../../docs/codec/CodecQuota.md) |
| [ContainerProbe](./ContainerProbe.md) | コンテナ判定・プローブ・自動判別オープン・一括復号 | [仕様](../../docs/codec/ContainerProbe.md) |
| [DecoderStreamBridge](./DecoderStreamBridge.md) | `pump_decoder_to_stream` / `fill_stream_from_decoder` | [仕様](../../docs/codec/DecoderStreamBridge.md) |
| [CodecIoStreams](./CodecIoStreams.md) | `SliceReader` / `VecWriter` / `FileReader` / `FileWriter` | [仕様](../../docs/codec/CodecIoStreams.md) |
| [G711Codec](./G711Codec.md) | A-law / μ-law 符号化・復号 | [仕様](../../docs/codec/G711Codec.md) |

> [!NOTE]
> 補助型のコード例は `types/` 配下にあります。
> * [CodecIoTraits](./types/CodecIoTraits.md)
> * [CodecError](./types/CodecError.md)
> * [AudioStreamInfo](./types/AudioStreamInfo.md)
> * [ContainerFormat](./types/ContainerFormat.md)
> * [WaveSampleEncoding](./types/WaveSampleEncoding.md)
