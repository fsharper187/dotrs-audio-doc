[サンプル集トップ](../index.md) > [codec_wavpack](./index.md) > WavPackEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_wavpack/WavPackEncoder.md)

# `WavPackEncoder` / `WavPackHybridPairEncoder` コード例

## wavpackencoder_create

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_create)

```rust
use dotrs_audio::codec::{VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn create_mono_encoder() -> Option<WavPackEncoder<VecWriter>> {
    let opts = WavPackEncodeOptions::new(48_000, 1);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    WavPackEncoder::create(writer, &opts).ok()
}
```

## wavpackencoder_encode_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn encode_raw_i32(samples: &[i32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_i32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_encode_raw_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_raw_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn encode_raw_f32(samples: &[f32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_float32();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_raw_f32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_into_inner

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_into_inner)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn finish_and_extract(samples: &[i16]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(44_100, 1);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_frames_i16(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_stream_info

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_stream_info)

```rust
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn inspect_encoder_info() -> Option<(u32, u16)> {
    let opts = WavPackEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let enc = WavPackEncoder::create(writer, &opts).ok()?;
    let info = enc.stream_info();
    Some((info.sample_rate, info.channels))
}
```

## wavpackencoder_written_frames

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_written_frames)

```rust
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn count_written(samples: &[i16]) -> Option<u64> {
    let opts = WavPackEncodeOptions::new(48_000, 1);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_frames_i16(samples).ok()?;
    Some(enc.written_frames())
}
```

## wavpackencoder_is_finalized

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_is_finalized)

```rust
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn check_finalized() -> Option<(bool, bool)> {
    let opts = WavPackEncodeOptions::new(48_000, 1);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let before = enc.is_finalized();
    let _ = enc.finalize().ok()?;
    let after = enc.is_finalized();
    Some((before, after))
}
```

## wavpackencoder_encode_frames_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn encode_f32_pcm(samples: &[f32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_frames_f32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_encode_frames_i16

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_i16)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn encode_i16_pcm(samples: &[i16]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(44_100, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_frames_i16(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_encode_frames_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn encode_left_i32_pcm(samples: &[i32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_frames_i32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_encode_frames_f64

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_f64)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioEncoder, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn encode_f64_pcm(samples: &[f64]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    let _ = enc.encode_frames_f64(samples).ok()?;
    let _ = enc.finalize().ok()?;
    Some(enc.into_inner().into_vec())
}
```

## wavpackencoder_finalize

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackencoder_finalize)

```rust
use dotrs_audio::codec::{AudioEncoder, AudioStreamInfo, VecWriter, WavPackEncodeOptions, WavPackEncoder};

pub fn finalize_empty_stream() -> Option<AudioStreamInfo> {
    let opts = WavPackEncodeOptions::new(48_000, 2);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = WavPackEncoder::create(writer, &opts).ok()?;
    enc.finalize().ok()
}
```

## wavpackhybridpairencoder_create

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_create)

```rust
use dotrs_audio::codec::{
    VecWriter, WavPackEncodeMode, WavPackEncodeOptions, WavPackHybridPairEncoder,
};

pub fn create_hybrid_encoder() -> Option<WavPackHybridPairEncoder<VecWriter, VecWriter>> {
    let mode = WavPackEncodeMode::hybrid_bps(4.0, true);
    let opts = WavPackEncodeOptions::new(48_000, 2).with_mode(mode);
    let limit = opts.quota().max_memory_encode_bytes();
    WavPackHybridPairEncoder::create(VecWriter::new(limit), VecWriter::new(limit), &opts).ok()
}
```

## wavpackhybridpairencoder_encode_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_encode_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    VecWriter, WavPackEncodeMode, WavPackEncodeOptions, WavPackHybridPairEncoder,
};

pub fn encode_hybrid_i32(samples: &[i32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 1)
        .with_bits_per_sample(16)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, false));
    let limit = opts.quota().max_memory_encode_bytes();
    let mut enc =
        WavPackHybridPairEncoder::create(VecWriter::new(limit), VecWriter::new(limit), &opts)
            .ok()?;
    let _ = enc.encode_i32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    let (wv, wvc) = enc.into_inner();
    Some((wv.into_vec(), wvc.into_vec()))
}
```

## wavpackhybridpairencoder_encode_frames_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_encode_frames_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    VecWriter, WavPackEncodeMode, WavPackEncodeOptions, WavPackHybridPairEncoder,
};

pub fn encode_hybrid_f32(samples: &[f32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 2)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, true));
    let limit = opts.quota().max_memory_encode_bytes();
    let mut enc =
        WavPackHybridPairEncoder::create(VecWriter::new(limit), VecWriter::new(limit), &opts)
            .ok()?;
    let _ = enc.encode_frames_f32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    let (wv, wvc) = enc.into_inner();
    Some((wv.into_vec(), wvc.into_vec()))
}
```

## wavpackhybridpairencoder_finalize

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_finalize)

```rust
use dotrs_audio::codec::{
    AudioStreamInfo, VecWriter, WavPackEncodeMode, WavPackEncodeOptions, WavPackHybridPairEncoder,
};

pub fn finalize_hybrid_stream(samples: &[f32]) -> Option<AudioStreamInfo> {
    let opts = WavPackEncodeOptions::new(48_000, 1)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, false));
    let limit = opts.quota().max_memory_encode_bytes();
    let mut enc =
        WavPackHybridPairEncoder::create(VecWriter::new(limit), VecWriter::new(limit), &opts)
            .ok()?;
    let _ = enc.encode_frames_f32(samples).ok()?;
    enc.finalize().ok()
}
```

## wavpackhybridpairencoder_into_inner

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_into_inner)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    VecWriter, WavPackEncodeMode, WavPackEncodeOptions, WavPackHybridPairEncoder,
};

pub fn extract_hybrid_bytes(samples: &[f32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 1)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, false));
    let limit = opts.quota().max_memory_encode_bytes();
    let mut enc =
        WavPackHybridPairEncoder::create(VecWriter::new(limit), VecWriter::new(limit), &opts)
            .ok()?;
    let _ = enc.encode_frames_f32(samples).ok()?;
    let _ = enc.finalize().ok()?;
    let (wv, wvc) = enc.into_inner();
    Some((wv.into_vec(), wvc.into_vec()))
}
```
