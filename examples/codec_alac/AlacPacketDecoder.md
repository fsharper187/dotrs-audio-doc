[サンプル集トップ](../index.md) > [codec_alac](./index.md) > AlacPacketDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/AlacPacketDecoder.md)

# `AlacPacketDecoder` コード例

[仕様を見る](../../docs/codec_alac/AlacPacketDecoder.md)

## create

```rust
use dotrs_audio_codec::{AlacConfig, AlacPacketDecoder, CodecQuota, CodecResult};

pub fn make_stereo_decoder(sample_rate: u32, bit_depth: u8) -> CodecResult<AlacPacketDecoder> {
    let config = AlacConfig::new(sample_rate, 2, bit_depth);
    let quota = CodecQuota::new();
    AlacPacketDecoder::create(config, &quota)
}
```

## set_channel_order

```rust
use dotrs_audio_codec::{AlacChannelOrder, AlacConfig, AlacPacketDecoder, CodecQuota, CodecResult};

pub fn make_element_order_decoder() -> CodecResult<AlacPacketDecoder> {
    let config = AlacConfig::new(48_000, 6, 24);
    let quota = CodecQuota::new();
    let mut decoder = AlacPacketDecoder::create(config, &quota)?;
    decoder.set_channel_order(AlacChannelOrder::ElementOrder);
    Ok(decoder)
}
```

## config

```rust
use dotrs_audio_codec::{AlacConfig, AlacPacketDecoder, CodecQuota, CodecResult};

pub fn read_decoder_frame_length() -> CodecResult<u32> {
    let config = AlacConfig::new(44_100, 2, 16).with_frame_length(1_024);
    let quota = CodecQuota::new();
    let decoder = AlacPacketDecoder::create(config, &quota)?;
    Ok(decoder.config().frame_length)
}
```

## decode_packet_i32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AlacConfig, AlacPacketDecoder, CodecQuota, CodecResult};

pub fn decode_single_packet(
    config: AlacConfig,
    packet: &[u8],
) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = AlacPacketDecoder::create(config, &quota)?;
    let total_samples = (config.frame_length as usize).saturating_mul(config.num_channels as usize);
    let mut pcm = vec![0i32; total_samples];
    decoder.decode_packet_i32(packet, &mut pcm)
}
```
