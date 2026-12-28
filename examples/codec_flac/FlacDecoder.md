[サンプル集トップ](../index.md) > [codec_flac](./index.md) > FlacDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/FlacDecoder.md)

# FlacDecoder コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## open

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#open)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn open_flac_bytes(bytes: &[u8]) -> CodecResult<FlacDecoder<SliceReader<'_>>> {
    let quota = CodecQuota::new();
    FlacDecoder::open(SliceReader::new(bytes), &quota)
}
```

## open_with_options

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#open_with_options)

```rust
use dotrs_audio_codec::{CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn open_without_md5(bytes: &[u8]) -> CodecResult<FlacDecoder<SliceReader<'_>>> {
    let opts = FlacDecodeOptions::new().with_verify_md5(false);
    FlacDecoder::open_with_options(SliceReader::new(bytes), &opts)
}
```

## open_seekable

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#open_seekable)

```rust
use dotrs_audio_codec::{CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn open_seekable_bytes(bytes: &[u8]) -> CodecResult<FlacDecoder<SliceReader<'_>>> {
    let opts = FlacDecodeOptions::new();
    FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)
}
```

## decode_i32

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#decode_i32)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn read_raw_chunk(bytes: &[u8], out_interleaved: &mut [i32]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    dec.decode_i32(out_interleaved)
}
```

## flac_stream_info

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#flac_stream_info)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn read_bits_per_sample(bytes: &[u8]) -> CodecResult<u8> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec.flac_stream_info().bits_per_sample)
}
```

## stream_info_copy

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#stream_info_copy)

```rust
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn copy_stream_info(bytes: &[u8]) -> CodecResult<AudioStreamInfo> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec.stream_info_copy())
}
```

## seek_points

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#seek_points)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn count_seek_points(bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec.seek_points().len())
}
```

## vorbis_comments

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#vorbis_comments)

```rust
use alloc::string::String;
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn read_title_tag(bytes: &[u8]) -> CodecResult<Option<String>> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec
        .vorbis_comments()
        .and_then(|vc| vc.get_first("TITLE"))
        .map(String::from))
}
```

## first_frame_offset

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#first_frame_offset)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn read_first_frame_offset(bytes: &[u8]) -> CodecResult<u64> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec.first_frame_offset())
}
```

## options

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#options)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn is_md5_enabled(bytes: &[u8]) -> CodecResult<bool> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec.options().verify_md5())
}
```

## into_inner

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#into_inner)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacDecoder, SliceReader};

pub fn take_reader(bytes: &[u8]) -> CodecResult<SliceReader<'_>> {
    let quota = CodecQuota::new();
    let dec = FlacDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(dec.into_inner())
}
```

## stream_info

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#stream_info)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn read_sample_rate(bytes: &[u8]) -> CodecResult<u32> {
    let opts = FlacDecodeOptions::new();
    let dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    Ok(dec.stream_info().sample_rate)
}
```

## position_frames

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#position_frames)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn current_position(bytes: &[u8]) -> CodecResult<u64> {
    let opts = FlacDecodeOptions::new();
    let dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    Ok(dec.position_frames())
}
```

## remaining_frames

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#remaining_frames)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn check_remaining(bytes: &[u8]) -> CodecResult<Option<u64>> {
    let opts = FlacDecodeOptions::new();
    let dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    Ok(dec.remaining_frames())
}
```

## is_finished

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#is_finished)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn check_finished(bytes: &[u8]) -> CodecResult<bool> {
    let opts = FlacDecodeOptions::new();
    let dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    Ok(dec.is_finished())
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#decode_frames_f32)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn read_f32_chunk(bytes: &[u8], out: &mut [f32]) -> CodecResult<usize> {
    let opts = FlacDecodeOptions::new();
    let mut dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    dec.decode_frames_f32(out)
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#decode_frames_i16)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn read_i16_chunk(bytes: &[u8], out: &mut [i16]) -> CodecResult<usize> {
    let opts = FlacDecodeOptions::new();
    let mut dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    dec.decode_frames_i16(out)
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#decode_frames_i32)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn read_left_shifted_i32_chunk(bytes: &[u8], out: &mut [i32]) -> CodecResult<usize> {
    let opts = FlacDecodeOptions::new();
    let mut dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    dec.decode_frames_i32(out)
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#decode_frames_f64)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn read_f64_chunk(bytes: &[u8], out: &mut [f64]) -> CodecResult<usize> {
    let opts = FlacDecodeOptions::new();
    let mut dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    dec.decode_frames_f64(out)
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_flac/FlacDecoder.md#seek_to_frame)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, FlacDecodeOptions, FlacDecoder, SliceReader};

pub fn seek_and_read_f32(bytes: &[u8], target_frame: u64, out: &mut [f32]) -> CodecResult<(u64, usize)> {
    let opts = FlacDecodeOptions::new();
    let mut dec = FlacDecoder::open_seekable(SliceReader::new(bytes), &opts)?;
    let actual = dec.seek_to_frame(target_frame)?;
    let read = dec.decode_frames_f32(out)?;
    Ok((actual, read))
}
```
