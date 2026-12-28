[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisDecoder.md)

# VorbisDecoder コード例

## open

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#open)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn decode_head_frames(ogg_bytes: &[u8]) -> CodecResult<(u32, u16, usize)> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let info = *decoder.stream_info();
    let ch = info.channels as usize;
    let mut buf = vec![0.0_f32; ch.saturating_mul(256)];
    let frames = decoder.decode_frames_f32(&mut buf)?;
    let _first = buf.first().copied().unwrap_or(0.0_f32);
    Ok((info.sample_rate, info.channels, frames))
}
```

## open_with_quota

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#open_with_quota)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecResult, SliceReader, VorbisDecoder};

pub fn open_with_custom_quota(ogg_bytes: &[u8]) -> CodecResult<u32> {
    let quota = CodecQuota::new().with_max_sample_rate(96_000);
    let decoder = VorbisDecoder::open_with_quota(SliceReader::new(ogg_bytes), quota)?;
    Ok(decoder.stream_info().sample_rate)
}
```

## open_with_options

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#open_with_options)

```rust
use dotrs_audio::codec::{
    CodecQuota, CodecResult, SliceReader, VorbisDecodeOptions, VorbisDecoder,
};

pub fn open_strict_decoder(ogg_bytes: &[u8]) -> CodecResult<u16> {
    let options = VorbisDecodeOptions::new()
        .with_quota(CodecQuota::new())
        .with_allow_chained_streams(false)
        .with_resync_corrupt_pages(true);
    let decoder = VorbisDecoder::open_with_options(SliceReader::new(ogg_bytes), &options)?;
    Ok(decoder.blocksize_1())
}
```

## open_streaming_with_quota

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#open_streaming_with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, SliceReader, VorbisDecoder};

pub fn open_sequential(ogg_bytes: &[u8]) -> CodecResult<(u16, u16)> {
    let decoder = VorbisDecoder::open_streaming_with_quota(
        SliceReader::new(ogg_bytes),
        CodecQuota::new(),
    )?;
    Ok((decoder.blocksize_0(), decoder.blocksize_1()))
}
```

## comments

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#comments)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn comment_count(ogg_bytes: &[u8]) -> CodecResult<usize> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.comments().len())
}
```

## loop_info

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#loop_info)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_loop_range(ogg_bytes: &[u8]) -> CodecResult<Option<(u64, u64)>> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let total = match decoder.total_frames() {
        Some(t) => t,
        None => return Ok(None),
    };
    Ok(decoder.loop_info().and_then(|l| l.resolve_for_total_frames(total)))
}
```

## vendor

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#vendor)

```rust
use alloc::string::String;
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_vendor(ogg_bytes: &[u8]) -> CodecResult<String> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(String::from(decoder.vendor()))
}
```

## nominal_bitrate

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#nominal_bitrate)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_nominal_bitrate(ogg_bytes: &[u8]) -> CodecResult<i32> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.nominal_bitrate())
}
```

## maximum_bitrate

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#maximum_bitrate)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_maximum_bitrate(ogg_bytes: &[u8]) -> CodecResult<i32> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.maximum_bitrate())
}
```

## minimum_bitrate

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#minimum_bitrate)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_minimum_bitrate(ogg_bytes: &[u8]) -> CodecResult<i32> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.minimum_bitrate())
}
```

## blocksize_0

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#blocksize_0)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_short_blocksize(ogg_bytes: &[u8]) -> CodecResult<u16> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.blocksize_0())
}
```

## blocksize_1

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#blocksize_1)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_long_blocksize(ogg_bytes: &[u8]) -> CodecResult<u16> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.blocksize_1())
}
```

## total_frames

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#total_frames)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn read_total_frames(ogg_bytes: &[u8]) -> CodecResult<Option<u64>> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.total_frames())
}
```

## into_inner

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#into_inner)

```rust
use dotrs_audio::codec::{CodecResult, SliceReader, VorbisDecoder};

pub fn recover_reader(ogg_bytes: &[u8]) -> CodecResult<usize> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let reader = decoder.into_inner();
    Ok(reader.remaining_len())
}
```

## stream_info

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#stream_info)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn read_rate_and_channels(ogg_bytes: &[u8]) -> CodecResult<(u32, u16)> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let info = decoder.stream_info();
    Ok((info.sample_rate, info.channels))
}
```

## position_frames

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#position_frames)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn position_after_chunk(ogg_bytes: &[u8]) -> CodecResult<u64> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0_f32; ch.saturating_mul(128)];
    let _ = decoder.decode_frames_f32(&mut buf)?;
    Ok(decoder.position_frames())
}
```

## remaining_frames

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn check_remaining(ogg_bytes: &[u8]) -> CodecResult<Option<u64>> {
    let decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    Ok(decoder.remaining_frames())
}
```

## is_finished

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#is_finished)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn drain_all(ogg_bytes: &[u8]) -> CodecResult<bool> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0_f32; ch.saturating_mul(512)];
    while !decoder.is_finished() {
        let got = decoder.decode_frames_f32(&mut buf)?;
        if got == 0 {
            break;
        }
    }
    Ok(decoder.is_finished())
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#decode_frames_f32)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn read_f32_block(ogg_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0_f32; ch.saturating_mul(256)];
    decoder.decode_frames_f32(&mut buf)
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#decode_frames_i16)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn read_i16_block(ogg_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0_i16; ch.saturating_mul(256)];
    decoder.decode_frames_i16(&mut buf)
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#decode_frames_i32)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn read_i32_block(ogg_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0_i32; ch.saturating_mul(256)];
    decoder.decode_frames_i32(&mut buf)
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#decode_frames_f64)

```rust
use alloc::vec;
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn read_f64_block(ogg_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0_f64; ch.saturating_mul(256)];
    decoder.decode_frames_f64(&mut buf)
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_vorbis/VorbisDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult, SliceReader, VorbisDecoder};

pub fn seek_middle(ogg_bytes: &[u8]) -> CodecResult<u64> {
    let mut decoder = VorbisDecoder::open(SliceReader::new(ogg_bytes))?;
    let target = decoder.total_frames().unwrap_or(0) / 2;
    decoder.seek_to_frame(target)
}
```
