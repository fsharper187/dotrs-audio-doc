[サンプル集トップ](../index.md) > [codec_alac](./index.md) > AlacPacketEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/AlacPacketEncoder.md)

# `AlacPacketEncoder` コード例

[仕様を見る](../../docs/codec_alac/AlacPacketEncoder.md)

## create

```rust
use dotrs_audio_codec::{AlacConfig, AlacEncodeOptions, AlacPacketEncoder, CodecResult};

pub fn make_fast_encoder_24bit() -> CodecResult<AlacPacketEncoder> {
    let config = AlacConfig::new(48_000, 2, 24).with_frame_length(1_024);
    let opts = AlacEncodeOptions::new()
        .with_frame_length(1_024)
        .with_fast_mode(true);
    AlacPacketEncoder::create(config, &opts)
}
```

## config

```rust
use dotrs_audio_codec::{AlacConfig, AlacEncodeOptions, AlacPacketEncoder, CodecResult};

pub fn read_encoder_bit_depth() -> CodecResult<u8> {
    let config = AlacConfig::new(48_000, 2, 16);
    let opts = AlacEncodeOptions::new();
    let encoder = AlacPacketEncoder::create(config, &opts)?;
    Ok(encoder.config().bit_depth)
}
```

## encode_packet_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{
    AlacConfig, AlacEncodeOptions, AlacPacketDecoder, AlacPacketEncoder, CodecQuota, CodecResult,
};

pub fn roundtrip_single_packet_i32(samples: &[i32]) -> CodecResult<bool> {
    let config = AlacConfig::new(48_000, 2, 16).with_frame_length(256);
    let opts = AlacEncodeOptions::new().with_frame_length(256);
    let mut encoder = AlacPacketEncoder::create(config, &opts)?;
    let mut packet = Vec::new();
    encoder.encode_packet_i32(samples, &mut packet)?;

    let quota = CodecQuota::new();
    let mut decoder = AlacPacketDecoder::create(config, &quota)?;
    let mut decoded = alloc::vec![0i32; samples.len()];
    let frames = decoder.decode_packet_i32(&packet, &mut decoded)?;
    Ok(frames.saturating_mul(2) == samples.len() && decoded.as_slice() == samples)
}
```
