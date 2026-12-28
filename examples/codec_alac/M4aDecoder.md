[サンプル集トップ](../index.md) > [codec_alac](./index.md) > M4aDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/M4aDecoder.md)

# `M4aDecoder` コード例

[仕様を見る](../../docs/codec_alac/M4aDecoder.md)

## open

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn open_first_alac_track(bytes: &[u8]) -> CodecResult<M4aDecoder<SliceReader<'_>>> {
    let quota = CodecQuota::new();
    M4aDecoder::open(SliceReader::new(bytes), &quota)
}
```

## open_track

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn open_second_audio_track(bytes: &[u8]) -> CodecResult<M4aDecoder<SliceReader<'_>>> {
    let quota = CodecQuota::new();
    M4aDecoder::open_track(SliceReader::new(bytes), 1, &quota)
}
```

## alac_config

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn read_m4a_bit_depth(bytes: &[u8]) -> CodecResult<u8> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.alac_config().bit_depth)
}
```

## track_info

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn read_active_track_id(bytes: &[u8]) -> CodecResult<u32> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.track_info().track_id)
}
```

## tracks

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn count_m4a_audio_tracks(bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.tracks().len())
}
```

## decode_i32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn decode_m4a_raw_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; frames.saturating_mul(ch)];
    decoder.decode_i32(&mut buf)
}
```

## into_inner

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn release_m4a_reader<'a>(bytes: &'a [u8]) -> CodecResult<SliceReader<'a>> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.into_inner())
}
```

## stream_info

```rust
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn read_m4a_channels(bytes: &[u8]) -> CodecResult<u16> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.stream_info().channels)
}
```

## position_frames

```rust
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn read_m4a_position(bytes: &[u8]) -> CodecResult<u64> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.position_frames())
}
```

## remaining_frames

```rust
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn read_m4a_remaining(bytes: &[u8]) -> CodecResult<Option<u64>> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.remaining_frames())
}
```

## is_finished

```rust
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn check_m4a_finished(bytes: &[u8]) -> CodecResult<bool> {
    let quota = CodecQuota::new();
    let decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.is_finished())
}
```

## decode_frames_f32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn decode_m4a_f32_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f32; frames.saturating_mul(ch)];
    decoder.decode_frames_f32(&mut buf)
}
```

## decode_frames_i16

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn decode_m4a_i16_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0i16; frames.saturating_mul(ch)];
    decoder.decode_frames_i16(&mut buf)
}
```

## decode_frames_i32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn decode_m4a_i32_left_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; frames.saturating_mul(ch)];
    decoder.decode_frames_i32(&mut buf)
}
```

## decode_frames_f64

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn decode_m4a_f64_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f64; frames.saturating_mul(ch)];
    decoder.decode_frames_f64(&mut buf)
}
```

## seek_to_frame

```rust
use dotrs_audio_codec::{AudioDecoder, CodecQuota, CodecResult, M4aDecoder, SliceReader};

pub fn seek_m4a_frame(bytes: &[u8], target: u64) -> CodecResult<u64> {
    let quota = CodecQuota::new();
    let mut decoder = M4aDecoder::open(SliceReader::new(bytes), &quota)?;
    decoder.seek_to_frame(target)
}
```

## reset

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, M4aDecoder, SliceReader};

pub fn rewind_m4a_decoder(decoder: &mut M4aDecoder<SliceReader<'_>>) -> CodecResult<u64> {
    decoder.reset()?;
    Ok(decoder.position_frames())
}
```
