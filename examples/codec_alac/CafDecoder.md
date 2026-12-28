[サンプル集トップ](../index.md) > [codec_alac](./index.md) > CafDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/CafDecoder.md)

# `CafDecoder` コード例

[仕様を見る](../../docs/codec_alac/CafDecoder.md)

## open

```rust
use dotrs_audio_codec::{CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn open_caf_from_bytes(bytes: &[u8]) -> CodecResult<CafDecoder<SliceReader<'_>>> {
    let quota = CodecQuota::new();
    CafDecoder::open(SliceReader::new(bytes), &quota)
}
```

## alac_config

```rust
use dotrs_audio_codec::{CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_caf_alac_depth(bytes: &[u8]) -> CodecResult<Option<u8>> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.alac_config().map(|cfg| cfg.bit_depth))
}
```

## info_entries

```rust
use dotrs_audio_codec::{CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn count_info_tags(bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.info_entries().len())
}
```

## channel_layout_tag

```rust
use dotrs_audio_codec::{CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_layout_tag(bytes: &[u8]) -> CodecResult<Option<u32>> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.channel_layout_tag())
}
```

## decode_i32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_raw_i32_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; frames.saturating_mul(ch)];
    decoder.decode_i32(&mut buf)
}
```

## into_inner

```rust
use dotrs_audio_codec::{CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn take_reader<'a>(bytes: &'a [u8]) -> CodecResult<SliceReader<'a>> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.into_inner())
}
```

## stream_info

```rust
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_sample_rate(bytes: &[u8]) -> CodecResult<u32> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.stream_info().sample_rate)
}
```

## position_frames

```rust
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn current_frame_pos(bytes: &[u8]) -> CodecResult<u64> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.position_frames())
}
```

## remaining_frames

```rust
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn check_remaining_frames(bytes: &[u8]) -> CodecResult<Option<u64>> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.remaining_frames())
}
```

## is_finished

```rust
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn check_eof(bytes: &[u8]) -> CodecResult<bool> {
    let quota = CodecQuota::new();
    let decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    Ok(decoder.is_finished())
}
```

## decode_frames_f32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_f32_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f32; frames.saturating_mul(ch)];
    decoder.decode_frames_f32(&mut buf)
}
```

## decode_frames_i16

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_i16_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0i16; frames.saturating_mul(ch)];
    decoder.decode_frames_i16(&mut buf)
}
```

## decode_frames_i32

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_i32_left_justified_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; frames.saturating_mul(ch)];
    decoder.decode_frames_i32(&mut buf)
}
```

## decode_frames_f64

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn read_f64_chunk(bytes: &[u8], frames: usize) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let mut decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    let ch = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f64; frames.saturating_mul(ch)];
    decoder.decode_frames_f64(&mut buf)
}
```

## seek_to_frame

```rust
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecQuota, CodecResult, SliceReader};

pub fn seek_caf_frame(bytes: &[u8], target: u64) -> CodecResult<u64> {
    let quota = CodecQuota::new();
    let mut decoder = CafDecoder::open(SliceReader::new(bytes), &quota)?;
    decoder.seek_to_frame(target)
}
```

## reset

```rust
use dotrs_audio_codec::{AudioDecoder, CafDecoder, CodecResult, SliceReader};

pub fn rewind_caf_decoder(decoder: &mut CafDecoder<SliceReader<'_>>) -> CodecResult<u64> {
    decoder.reset()?;
    Ok(decoder.position_frames())
}
```
