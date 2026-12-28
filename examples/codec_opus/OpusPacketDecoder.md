[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusPacketDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusPacketDecoder.md)

# OpusPacketDecoder コード例

各セクションは [OpusPacketDecoder 仕様](../../docs/codec_opus/OpusPacketDecoder.md) の同名アンカーに対応します。

## opuspacketdecoder_create

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_create)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_create() {
    let Ok(dec) = OpusPacketDecoder::create(16_000, 1) else {
        return;
    };
    let _ = (dec.sample_rate(), dec.channels());
}
```

## opuspacketdecoder_create_48k

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_create_48k)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_create_48k() {
    let Ok(dec) = OpusPacketDecoder::create_48k(2) else {
        return;
    };
    let _ = (dec.sample_rate(), dec.channels());
}
```

## opuspacketdecoder_sample_rate

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_sample_rate)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_sample_rate() {
    let Ok(dec) = OpusPacketDecoder::create(24_000, 1) else {
        return;
    };
    let _rate = dec.sample_rate();
}
```

## opuspacketdecoder_channels

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_channels)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_channels() {
    let Ok(dec) = OpusPacketDecoder::create_48k(2) else {
        return;
    };
    let _ch = dec.channels();
}
```

## opuspacketdecoder_last_mode

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_last_mode)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_last_mode(packet: &[u8]) {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0.0f32; 960];
    if dec.decode_packet_f32(packet, &mut pcm).is_ok() {
        let _mode = dec.last_mode();
    }
}
```

## opuspacketdecoder_last_bandwidth

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_last_bandwidth)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_last_bandwidth(packet: &[u8]) {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0.0f32; 960];
    if dec.decode_packet_f32(packet, &mut pcm).is_ok() {
        let _bw = dec.last_bandwidth();
    }
}
```

## opuspacketdecoder_reset

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_reset)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_reset() {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    dec.reset();
}
```

## opuspacketdecoder_decode_packet_f32

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_packet_f32)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_decode_f32(packet: &[u8]) {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0.0f32; 960];
    let Ok(frames) = dec.decode_packet_f32(packet, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opuspacketdecoder_decode_packet_i16

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_packet_i16)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_decode_i16(packet: &[u8]) {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0i16; 960];
    let Ok(frames) = dec.decode_packet_i16(packet, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opuspacketdecoder_conceal_packet_f32

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_conceal_packet_f32)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_conceal_f32() {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0.0f32; 960];
    let Ok(frames) = dec.conceal_packet_f32(960, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opuspacketdecoder_conceal_packet_i16

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_conceal_packet_i16)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_conceal_i16() {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0i16; 960];
    let Ok(frames) = dec.conceal_packet_i16(960, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opuspacketdecoder_decode_fec_f32

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_fec_f32)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_decode_fec_f32(next_packet: &[u8]) {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0.0f32; 960];
    let Ok(frames) = dec.decode_fec_f32(next_packet, 960, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opuspacketdecoder_decode_fec_i16

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_fec_i16)

```rust
use dotrs_audio_codec::OpusPacketDecoder;

fn example_decode_fec_i16(next_packet: &[u8]) {
    let Ok(mut dec) = OpusPacketDecoder::create_48k(1) else {
        return;
    };
    let mut pcm = [0i16; 960];
    let Ok(frames) = dec.decode_fec_i16(next_packet, 960, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opusmultistreamdecoder_create

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_create)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_create() {
    let mapping = [0u8, 1u8, 2u8, 3u8];
    let Ok(dec) = OpusMultistreamDecoder::create(48_000, 4, 2, 2, &mapping) else {
        return;
    };
    let _ = (dec.channels(), dec.stream_count(), dec.coupled_count());
}
```

## opusmultistreamdecoder_sample_rate

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_sample_rate)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_sample_rate() {
    let mapping = [0u8, 1u8];
    let Ok(dec) = OpusMultistreamDecoder::create(48_000, 2, 1, 1, &mapping) else {
        return;
    };
    let _rate = dec.sample_rate();
}
```

## opusmultistreamdecoder_channels

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_channels)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_channels() {
    let mapping = [0u8, 1u8, 2u8];
    let Ok(dec) = OpusMultistreamDecoder::create(48_000, 3, 2, 1, &mapping) else {
        return;
    };
    let _ch = dec.channels();
}
```

## opusmultistreamdecoder_stream_count

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_stream_count)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_stream_count() {
    let mapping = [0u8, 1u8, 2u8];
    let Ok(dec) = OpusMultistreamDecoder::create(48_000, 3, 2, 1, &mapping) else {
        return;
    };
    let _sc = dec.stream_count();
}
```

## opusmultistreamdecoder_coupled_count

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_coupled_count)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_coupled_count() {
    let mapping = [0u8, 1u8, 2u8];
    let Ok(dec) = OpusMultistreamDecoder::create(48_000, 3, 2, 1, &mapping) else {
        return;
    };
    let _cc = dec.coupled_count();
}
```

## opusmultistreamdecoder_reset

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_reset)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_reset() {
    let mapping = [0u8, 1u8];
    let Ok(mut dec) = OpusMultistreamDecoder::create(48_000, 2, 1, 1, &mapping) else {
        return;
    };
    dec.reset();
}
```

## opusmultistreamdecoder_decode_packet_f32

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_decode_packet_f32)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_decode_f32(packet: &[u8]) {
    let mapping = [0u8, 1u8];
    let Ok(mut dec) = OpusMultistreamDecoder::create(48_000, 2, 1, 1, &mapping) else {
        return;
    };
    let mut pcm = [0.0f32; 960 * 2];
    let Ok(frames) = dec.decode_packet_f32(packet, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opusmultistreamdecoder_decode_packet_i16

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_decode_packet_i16)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_decode_i16(packet: &[u8]) {
    let mapping = [0u8, 1u8];
    let Ok(mut dec) = OpusMultistreamDecoder::create(48_000, 2, 1, 1, &mapping) else {
        return;
    };
    let mut pcm = [0i16; 960 * 2];
    let Ok(frames) = dec.decode_packet_i16(packet, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opusmultistreamdecoder_conceal_packet_f32

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_conceal_packet_f32)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_conceal_f32() {
    let mapping = [0u8, 1u8];
    let Ok(mut dec) = OpusMultistreamDecoder::create(48_000, 2, 1, 1, &mapping) else {
        return;
    };
    let mut pcm = [0.0f32; 960 * 2];
    let Ok(frames) = dec.conceal_packet_f32(960, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## opusmultistreamdecoder_decode_fec_f32

[仕様を見る](../../docs/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_decode_fec_f32)

```rust
use dotrs_audio_codec::OpusMultistreamDecoder;

fn example_ms_decode_fec_f32(next_packet: &[u8]) {
    let mapping = [0u8, 1u8];
    let Ok(mut dec) = OpusMultistreamDecoder::create(48_000, 2, 1, 1, &mapping) else {
        return;
    };
    let mut pcm = [0.0f32; 960 * 2];
    let Ok(frames) = dec.decode_fec_f32(next_packet, 960, &mut pcm) else {
        return;
    };
    let _ = frames;
}
```
