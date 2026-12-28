[サンプル集トップ](../index.md) > [codec_alac](./index.md) > M4aEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/M4aEncoder.md)

# `M4aEncoder` コード例

[仕様を見る](../../docs/codec_alac/M4aEncoder.md)

## create

```rust
use dotrs_audio_codec::{CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn create_m4a_encoder() -> CodecResult<M4aEncoder<VecWriter>> {
    let opts = M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    M4aEncoder::create(writer, &opts)
}
```

## encode_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn encode_raw_i32_m4a(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_i32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## into_inner

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn finish_and_take_bytes(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## stream_info

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn read_encoder_sample_rate() -> CodecResult<u32> {
    let opts = M4aEncodeOptions::new(44_100, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let encoder = M4aEncoder::create(writer, &opts)?;
    Ok(encoder.stream_info().sample_rate)
}
```

## written_frames

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn count_m4a_frames_written(samples: &[f32]) -> CodecResult<u64> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    Ok(encoder.written_frames())
}
```

## is_finalized

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn check_m4a_finalized() -> CodecResult<bool> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.finalize()?;
    Ok(encoder.is_finalized())
}
```

## encode_frames_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn encode_f32_to_m4a(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_frames_i16

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn encode_i16_to_m4a(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_i16(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_frames_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn encode_i32_left_to_m4a(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_i32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_frames_f64

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn encode_f64_to_m4a(samples: &[f64]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f64(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_silence_frames

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter};

pub fn create_silent_m4a(frames: u64) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_silence_frames(frames)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## finalize

```rust
use dotrs_audio_codec::{
    AudioEncoder, AudioStreamInfo, CodecResult, M4aEncodeOptions, M4aEncoder, VecWriter,
};

pub fn finish_m4a_stream(samples: &[f32]) -> CodecResult<AudioStreamInfo> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = M4aEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    encoder.finalize()
}
```
