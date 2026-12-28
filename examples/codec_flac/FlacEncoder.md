[サンプル集トップ](../index.md) > [codec_flac](./index.md) > FlacEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/FlacEncoder.md)

# FlacEncoder コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## create

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#create)

```rust
use dotrs_audio_codec::{CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn create_encoder(options: &FlacEncodeOptions) -> CodecResult<FlacEncoder<VecWriter>> {
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    FlacEncoder::create(writer, options)
}
```

## encode_i32

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#encode_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn encode_raw_24bit(raw_samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new()
        .with_sample_rate(48_000)
        .with_channels(2)
        .with_bits_per_sample(24)
        .with_verify(true);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_i32(raw_samples)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## write_frames_i32

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#write_frames_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn write_raw_alias(raw_samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new().with_bits_per_sample(16);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.write_frames_i32(raw_samples)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## flac_stream_info

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#flac_stream_info)

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn inspect_final_md5(samples_i16: &[i16]) -> CodecResult<[u8; 16]> {
    let opts = FlacEncodeOptions::new();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_i16(samples_i16)?;
    let _ = enc.finalize()?;
    Ok(enc.flac_stream_info().md5_signature)
}
```

## into_inner

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn finish_and_take_bytes(samples_f32: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_f32(samples_f32)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## stream_info

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#stream_info)

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn read_encoder_sample_rate(options: &FlacEncodeOptions) -> CodecResult<u32> {
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let enc = FlacEncoder::create(writer, options)?;
    Ok(enc.stream_info().sample_rate)
}
```

## written_frames

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#written_frames)

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn count_written_frames(samples_f32: &[f32]) -> CodecResult<u64> {
    let opts = FlacEncodeOptions::new();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_f32(samples_f32)?;
    Ok(enc.written_frames())
}
```

## is_finalized

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#is_finalized)

```rust
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn check_finalized(samples_f32: &[f32]) -> CodecResult<bool> {
    let opts = FlacEncodeOptions::new();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_f32(samples_f32)?;
    let _ = enc.finalize()?;
    Ok(enc.is_finalized())
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#encode_frames_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn encode_f32(samples_f32: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_f32(samples_f32)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#encode_frames_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn encode_i16(samples_i16: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new();
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_i16(samples_i16)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#encode_frames_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn encode_left_shifted_i32(samples_q31: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new().with_bits_per_sample(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_i32(samples_q31)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#encode_frames_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioEncoder, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter};

pub fn encode_f64(samples_f64: &[f64]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new().with_bits_per_sample(24);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_f64(samples_f64)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## finalize

[仕様を見る](../../docs/codec_flac/FlacEncoder.md#finalize)

```rust
use dotrs_audio_codec::{
    AudioEncoder, AudioStreamInfo, CodecResult, FlacEncodeOptions, FlacEncoder, VecWriter,
};

pub fn encode_and_finalize(samples_i16: &[i16]) -> CodecResult<AudioStreamInfo> {
    let opts = FlacEncodeOptions::new()
        .with_seek_table(8, 4_096)
        .with_padding_bytes(128);
    let writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    let mut enc = FlacEncoder::create(writer, &opts)?;
    let _ = enc.encode_frames_i16(samples_i16)?;
    enc.finalize()
}
```
