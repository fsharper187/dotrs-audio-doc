[サンプル集トップ](../index.md) > codec_wav ｜ [仕様リファレンスへ戻る](../../docs/codec_wav/index.md)

# codec_wav コード例一覧

WAV / RF64 / AutoRf64 / Sony Wave64 コンテナ向け API の実行可能な Safe Rust コード例です。すべてのコード例は Panic-Free・添字ゼロ規約に従って記述されています。

* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 主役コード例一覧

| ページ | 内容 | 仕様 |
| :--- | :--- | :--- |
| [WavDecoder](./WavDecoder.md) | `WavDecoder::open` と復号ループ | [仕様](../../docs/codec_wav/WavDecoder.md) |
| [WavEncoder](./WavEncoder.md) | `WavEncoder::create` と ADPCM 既定定数 | [仕様](../../docs/codec_wav/WavEncoder.md) |
| [WavEncodeOptions](./WavEncodeOptions.md) | `WavEncodeOptions` 全 19 メソッド | [仕様](../../docs/codec_wav/WavEncodeOptions.md) |
| [WavHelpers](./WavHelpers.md) | バイト列一括符号化・ファイル書き出し・ブリッジ | [仕様](../../docs/codec_wav/WavHelpers.md) |

> [!NOTE]
> 補助型・定数のコード例は `types/` 配下にあります。
> * [WavContainerMode](./types/WavContainerMode.md)
> * [Wave64Guids](./types/Wave64Guids.md)
