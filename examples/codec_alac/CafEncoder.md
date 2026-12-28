[サンプル集トップ](../index.md) > [codec_alac](./index.md) > CafEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/CafEncoder.md)

# `CafEncoder` コード例

[仕様を見る](../../docs/codec_alac/CafEncoder.md)

## create

```rust
use dotrs_audio_codec::{CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn create_caf_encoder() -> CodecResult<CafEncoder<VecWriter>> {
    let opts = CafEncodeOptions::new(48_000, 2)
        .with_alac_bit_depth(24)
        .with_info("title", "Sample");
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    CafEncoder::create(writer, &opts)
}
```

## encode_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn write_raw_i32_caf(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_i32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## into_inner

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn extract_encoded_caf(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## stream_info

```rust
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn inspect_caf_output_rate() -> CodecResult<u32> {
    let opts = CafEncodeOptions::new(44_100, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let encoder = CafEncoder::create(writer, &opts)?;
    Ok(encoder.stream_info().sample_rate)
}
```

## written_frames

```rust
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn count_written_caf_frames(samples: &[f32]) -> CodecResult<u64> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    Ok(encoder.written_frames())
}
```

## is_finalized

```rust
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn check_caf_finalized() -> CodecResult<bool> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.finalize()?;
    Ok(encoder.is_finalized())
}
```

## encode_frames_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn encode_f32_to_caf(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_frames_i16

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn encode_i16_to_caf(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_i16(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_frames_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn encode_i32_left_justified_to_caf(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_i32(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_frames_f64

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn encode_f64_to_caf(samples: &[f64]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f64(samples)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## encode_silence_frames

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CafEncodeOptions, CafEncoder, CodecResult, VecWriter};

pub fn create_silent_caf(frames: u64) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_silence_frames(frames)?;
    let _ = encoder.finalize()?;
    Ok(encoder.into_inner().into_vec())
}
```

## finalize

```rust
use dotrs_audio_codec::{
    AudioEncoder, AudioStreamInfo, CafEncodeOptions, CafEncoder, CodecResult, VecWriter,
};

pub fn finish_caf_stream(samples: &[f32]) -> CodecResult<AudioStreamInfo> {
    let opts = CafEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut encoder = CafEncoder::create(writer, &opts)?;
    let _ = encoder.encode_frames_f32(samples)?;
    encoder.finalize()
}
```
