[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusPacketEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusPacketEncoder.md)

# OpusPacketEncoder コード例

各セクションは [OpusPacketEncoder 仕様](../../docs/codec_opus/OpusPacketEncoder.md) の同名アンカーに対応します。

## opuspacketencoder_create

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_create)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusPacketEncoder};

fn example_create() {
    let opts = OpusEncodeOptions::new().with_bitrate_bps(64_000);
    let Ok(enc) = OpusPacketEncoder::create(48_000, 1, opts, CodecQuota::new()) else {
        return;
    };
    let _ = enc.effective_bitrate_bps();
}
```

## opuspacketencoder_create_default

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_create_default)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_create_default() {
    let Ok(enc) = OpusPacketEncoder::create_default(48_000, 2, OpusEncodeOptions::new()) else {
        return;
    };
    let _ = enc.frame_samples();
}
```

## opuspacketencoder_sample_rate

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_sample_rate)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_sample_rate() {
    let Ok(enc) = OpusPacketEncoder::create_default(24_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let _rate = enc.sample_rate();
}
```

## opuspacketencoder_channels

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_channels)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_channels() {
    let Ok(enc) = OpusPacketEncoder::create_default(48_000, 2, OpusEncodeOptions::new()) else {
        return;
    };
    let _ch = enc.channels();
}
```

## opuspacketencoder_frame_samples

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_frame_samples)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_frame_samples() {
    let Ok(enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let _samples = enc.frame_samples();
}
```

## opuspacketencoder_effective_bitrate_bps

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_effective_bitrate_bps)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_effective_bitrate() {
    let Ok(enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let _bps = enc.effective_bitrate_bps();
}
```

## opuspacketencoder_last_mode

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_last_mode)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_last_mode() {
    let Ok(mut enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let pcm = [0.0f32; 960];
    let mut pkt = Vec::new();
    if enc.encode_frame_f32(&pcm, &mut pkt).is_ok() {
        let _mode = enc.last_mode();
    }
}
```

## opuspacketencoder_last_bandwidth

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_last_bandwidth)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_last_bandwidth() {
    let Ok(mut enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let pcm = [0.0f32; 960];
    let mut pkt = Vec::new();
    if enc.encode_frame_f32(&pcm, &mut pkt).is_ok() {
        let _bw = enc.last_bandwidth();
    }
}
```

## opuspacketencoder_frames_encoded

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_frames_encoded)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_frames_encoded() {
    let Ok(mut enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let pcm = [0.0f32; 960];
    let mut pkt = Vec::new();
    let _ = enc.encode_frame_f32(&pcm, &mut pkt);
    let _count = enc.frames_encoded();
}
```

## opuspacketencoder_reset

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_reset)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_reset() {
    let Ok(mut enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    enc.reset();
}
```

## opuspacketencoder_encode_frame_f32

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_encode_frame_f32)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_encode_frame_f32() {
    let Ok(mut enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let pcm = [0.0f32; 960];
    let mut out_packet = Vec::new();
    let Ok(bytes) = enc.encode_frame_f32(&pcm, &mut out_packet) else {
        return;
    };
    let _ = bytes;
}
```

## opuspacketencoder_encode_frame_i16

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opuspacketencoder_encode_frame_i16)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusPacketEncoder};

fn example_encode_frame_i16() {
    let Ok(mut enc) = OpusPacketEncoder::create_default(48_000, 1, OpusEncodeOptions::new()) else {
        return;
    };
    let pcm = [0i16; 960];
    let mut out_packet = Vec::new();
    let Ok(bytes) = enc.encode_frame_i16(&pcm, &mut out_packet) else {
        return;
    };
    let _ = bytes;
}
```

## opusmultistreamencoder_create

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_create)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_create() {
    let opts = OpusEncodeOptions::new().with_bitrate_bps(128_000);
    let Ok(enc) = OpusMultistreamEncoder::create(48_000, 4, 1, opts, CodecQuota::new()) else {
        return;
    };
    let _ = (enc.mapping_family(), enc.stream_count(), enc.coupled_count());
}
```

## opusmultistreamencoder_create_with_mapping

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_create_with_mapping)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_create_with_mapping() {
    let mapping = [0u8, 1u8, 2u8];
    let opts = OpusEncodeOptions::new().with_bitrate_bps(128_000);
    let Ok(enc) = OpusMultistreamEncoder::create_with_mapping(
        48_000,
        3,
        1,
        2,
        1,
        &mapping,
        opts,
        CodecQuota::new(),
    ) else {
        return;
    };
    let _ = enc.channel_mapping();
}
```

## opusmultistreamencoder_sample_rate

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_sample_rate)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_sample_rate() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 2, 0, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _rate = enc.sample_rate();
}
```

## opusmultistreamencoder_channels

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_channels)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_channels() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 4, 1, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _ch = enc.channels();
}
```

## opusmultistreamencoder_mapping_family

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_mapping_family)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_mapping_family() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 4, 1, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _fam = enc.mapping_family();
}
```

## opusmultistreamencoder_stream_count

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_stream_count)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_stream_count() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 4, 1, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _sc = enc.stream_count();
}
```

## opusmultistreamencoder_coupled_count

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_coupled_count)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_coupled_count() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 4, 1, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _cc = enc.coupled_count();
}
```

## opusmultistreamencoder_channel_mapping

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_channel_mapping)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_channel_mapping() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 4, 1, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _first = enc.channel_mapping().first().copied();
}
```

## opusmultistreamencoder_frame_samples

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_frame_samples)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_frame_samples() {
    let Ok(enc) =
        OpusMultistreamEncoder::create(48_000, 2, 0, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let _samples = enc.frame_samples();
}
```

## opusmultistreamencoder_reset

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_reset)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_reset() {
    let Ok(mut enc) =
        OpusMultistreamEncoder::create(48_000, 2, 0, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    enc.reset();
}
```

## opusmultistreamencoder_encode_frame_f32

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_encode_frame_f32)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_encode_f32() {
    let Ok(mut enc) =
        OpusMultistreamEncoder::create(48_000, 2, 0, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let pcm = [0.0f32; 960 * 2];
    let mut out_packet = Vec::new();
    let Ok(bytes) = enc.encode_frame_f32(&pcm, &mut out_packet) else {
        return;
    };
    let _ = bytes;
}
```

## opusmultistreamencoder_encode_frame_i16

[仕様を見る](../../docs/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_encode_frame_i16)

```rust
use dotrs_audio_codec::{CodecQuota, OpusEncodeOptions, OpusMultistreamEncoder};

fn example_ms_encode_i16() {
    let Ok(mut enc) =
        OpusMultistreamEncoder::create(48_000, 2, 0, OpusEncodeOptions::new(), CodecQuota::new())
    else {
        return;
    };
    let pcm = [0i16; 960 * 2];
    let mut out_packet = Vec::new();
    let Ok(bytes) = enc.encode_frame_i16(&pcm, &mut out_packet) else {
        return;
    };
    let _ = bytes;
}
```
