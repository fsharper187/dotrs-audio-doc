[サンプル集トップ](../../index.md) > [codec](../index.md) > WaveSampleEncoding ｜ [仕様リファレンスへ戻る](../../../docs/codec/types/WaveSampleEncoding.md)

# WaveSampleEncoding コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec/types/WaveSampleEncoding.md)

```rust
use dotrs_audio::codec::WaveSampleEncoding;

fn inspect_encoding(enc: WaveSampleEncoding) -> (bool, u16, u16, bool, bool, bool, Option<usize>) {
    (
        enc.is_wav_supported(),
        enc.format_tag(),
        enc.bits_per_sample(),
        enc.is_lpcm(),
        enc.is_adpcm(),
        enc.requires_fact_chunk(),
        enc.fixed_bytes_per_sample(),
    )
}
```
