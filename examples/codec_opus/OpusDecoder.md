[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusDecoder.md)

# OpusDecoder コード例

各セクションは [OpusDecoder 仕様](../../docs/codec_opus/OpusDecoder.md) の同名メソッド見出しに対応します。

## open

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#open)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_open(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let _rate = dec.stream_info().sample_rate;
}
```

## open_with_quota

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#open_with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, OpusDecoder, SliceReader};

fn example_open_with_quota(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok(dec) = OpusDecoder::open_with_quota(SliceReader::new(ogg_bytes), quota) else {
        return;
    };
    let _channels = dec.opus_head().channels;
}
```

## open_with_options

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#open_with_options)

```rust
use dotrs_audio_codec::{CodecQuota, OpusDecodeOptions, OpusDecoder, SliceReader};

fn example_open_with_options(ogg_bytes: &[u8]) {
    let options = OpusDecodeOptions::new()
        .with_quota(CodecQuota::new())
        .with_resync_corrupt_pages(true);
    let Ok(dec) = OpusDecoder::open_with_options(SliceReader::new(ogg_bytes), &options) else {
        return;
    };
    let _pre_skip = dec.opus_head().pre_skip;
}
```

## open_streaming_with_quota

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#open_streaming_with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, OpusDecoder, SliceReader};

fn example_open_streaming(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok(dec) = OpusDecoder::open_streaming_with_quota(SliceReader::new(ogg_bytes), quota) else {
        return;
    };
    let _vendor = dec.vendor();
}
```

## opus_head

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#opus_head)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_opus_head(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let head = dec.opus_head();
    let _ = (head.version, head.channels, head.pre_skip, head.mapping_family);
}
```

## opus_tags

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#opus_tags)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_opus_tags(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let tags = dec.opus_tags();
    let _count = tags.entries().len();
}
```

## gapless_info

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#gapless_info)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_gapless_info(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let gapless = dec.gapless_info();
    let _ = (gapless.pre_skip, gapless.end_trim_frames, gapless.valid_pcm_frames);
}
```

## loop_info

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#loop_info)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_loop_info(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    if let (Some(info), Some(total)) = (dec.loop_info(), dec.total_frames()) {
        let _span = info.resolve_for_total_frames(total);
    }
}
```

## output_gain_q8

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#output_gain_q8)

```rust
use dotrs_audio_codec::{opus_q8_gain_to_linear, OpusDecoder, SliceReader};

fn example_output_gain(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let gain_q8 = dec.output_gain_q8();
    let _linear = opus_q8_gain_to_linear(gain_q8);
}
```

## vendor

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#vendor)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_vendor(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let _vendor_name = dec.vendor();
}
```

## total_frames

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#total_frames)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_total_frames(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    if let Some(frames) = dec.total_frames() {
        let _seconds = frames / 48_000;
    }
}
```

## into_inner

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#into_inner)

```rust
use dotrs_audio_codec::{OpusDecoder, SliceReader};

fn example_into_inner(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let _reader: SliceReader<'_> = dec.into_inner();
}
```

## stream_info

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#stream_info)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_stream_info(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let info = dec.stream_info();
    let _ = (info.container, info.encoding, info.sample_rate, info.channels);
}
```

## position_frames

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#position_frames)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_position_frames(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let mut buf = [0.0f32; 960];
    let _ = dec.decode_frames_f32(&mut buf);
    let _pos = dec.position_frames();
}
```

## remaining_frames

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#remaining_frames)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_remaining_frames(ogg_bytes: &[u8]) {
    let Ok(dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let _rem = dec.remaining_frames();
}
```

## is_finished

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#is_finished)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_is_finished(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let mut buf = [0.0f32; 960];
    while !dec.is_finished() {
        let Ok(n) = dec.decode_frames_f32(&mut buf) else {
            break;
        };
        if n == 0 {
            break;
        }
    }
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#decode_frames_f32)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_decode_f32(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let mut pcm = [0.0f32; 960];
    let Ok(frames) = dec.decode_frames_f32(&mut pcm) else {
        return;
    };
    let _first = pcm.first().copied();
    let _ = frames;
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#decode_frames_i16)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_decode_i16(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let mut pcm = [0i16; 960];
    let Ok(frames) = dec.decode_frames_i16(&mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#decode_frames_i32)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_decode_i32(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let mut pcm = [0i32; 960];
    let Ok(frames) = dec.decode_frames_i32(&mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#decode_frames_f64)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_decode_f64(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let mut pcm = [0.0f64; 960];
    let Ok(frames) = dec.decode_frames_f64(&mut pcm) else {
        return;
    };
    let _ = frames;
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#seek_to_frame)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_seek(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let Ok(actual) = dec.seek_to_frame(4_800) else {
        return;
    };
    let _ = actual;
}
```

## reset

[仕様を見る](../../docs/codec_opus/OpusDecoder.md#reset)

```rust
use dotrs_audio_codec::{AudioDecoder, OpusDecoder, SliceReader};

fn example_reset(ogg_bytes: &[u8]) {
    let Ok(mut dec) = OpusDecoder::open(SliceReader::new(ogg_bytes)) else {
        return;
    };
    let _ = dec.seek_to_frame(960);
    if dec.reset().is_err() {
        return;
    }
    let _pos = dec.position_frames();
}
```
