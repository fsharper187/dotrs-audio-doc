[サンプル集トップ](../index.md) > [codec](./index.md) > G711Codec ｜ [仕様リファレンスへ戻る](../../docs/codec/G711Codec.md)

# G711Codec コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## alaw_decode_i16

[仕様を見る](../../docs/codec/G711Codec.md#alaw_decode_i16)

```rust
#[cfg(any(feature = "codec-aiff", feature = "codec-au", feature = "codec-wav"))]
const SAMPLE_A: i16 = dotrs_audio::codec::alaw_decode_i16(0xD5);
```

## alaw_encode_i16

[仕様を見る](../../docs/codec/G711Codec.md#alaw_encode_i16)

```rust
#[cfg(any(feature = "codec-aiff", feature = "codec-au", feature = "codec-wav"))]
fn roundtrip_alaw(code: u8) -> bool {
    let pcm = dotrs_audio::codec::alaw_decode_i16(code);
    dotrs_audio::codec::alaw_encode_i16(pcm) == code
}
```

## mulaw_decode_i16

[仕様を見る](../../docs/codec/G711Codec.md#mulaw_decode_i16)

```rust
#[cfg(any(feature = "codec-aiff", feature = "codec-au", feature = "codec-wav"))]
const SAMPLE_MU: i16 = dotrs_audio::codec::mulaw_decode_i16(0xFF);
```

## mulaw_encode_i16

[仕様を見る](../../docs/codec/G711Codec.md#mulaw_encode_i16)

```rust
#[cfg(any(feature = "codec-aiff", feature = "codec-au", feature = "codec-wav"))]
fn encode_mulaw_slice(src: &[i16], dst: &mut [u8]) {
    for (out, &sample) in dst.iter_mut().zip(src.iter()) {
        *out = dotrs_audio::codec::mulaw_encode_i16(sample);
    }
}
```
