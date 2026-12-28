[サンプル集トップ](../index.md) > [codec_wav](./index.md) > WavDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_wav/WavDecoder.md)

# WavDecoder コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## open

[仕様を見る](../../docs/codec_wav/WavDecoder.md#open)

```rust
#[cfg(feature = "codec-wav")]
fn decode_wav_f32(wav_bytes: &[u8]) -> dotrs_audio::codec::CodecResult<alloc::vec::Vec<f32>> {
    use alloc::boxed::Box;
    use dotrs_audio::codec::{CodecQuota, SliceReader, WavDecoder, decode_all_f32};

    let quota = CodecQuota::new();
    let reader = Box::new(SliceReader::new(wav_bytes));
    let mut decoder = WavDecoder::open(reader, &quota)?;
    decode_all_f32(&mut decoder, &quota)
}
```
