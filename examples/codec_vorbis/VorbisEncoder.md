[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisEncoder.md)

# VorbisEncoder コード例

## create

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#create)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn encode_samples(pcm: &[f32]) -> CodecResult<Vec<u8>> {
    let options = VorbisEncodeOptions::new().with_quality(0.6);
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 2, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## ident_header

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#ident_header)

```rust
use dotrs_audio::codec::{CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions};

pub fn inspect_ident() -> CodecResult<(u16, u16)> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let enc = OggVorbisEncoder::create(writer, 44_100, 2, &options)?;
    let ident = enc.ident_header();
    Ok((ident.blocksize_0, ident.blocksize_1))
}
```

## comments

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#comments)

```rust
use dotrs_audio::codec::{CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions};

pub fn inspect_comments() -> CodecResult<usize> {
    let options = VorbisEncodeOptions::new().with_comment("TITLE", "Demo Track");
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    Ok(enc.comments().len())
}
```

## short_blocks_emitted

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#short_blocks_emitted)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn count_short_blocks(pcm: &[f32]) -> CodecResult<u64> {
    let options = VorbisEncodeOptions::new().with_fixed_blocksize(256);
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    let _ = enc.finalize()?;
    Ok(enc.short_blocks_emitted())
}
```

## long_blocks_emitted

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#long_blocks_emitted)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn count_long_blocks(pcm: &[f32]) -> CodecResult<u64> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    let _ = enc.finalize()?;
    Ok(enc.long_blocks_emitted())
}
```

## into_inner

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn take_output_vec(pcm: &[f32]) -> CodecResult<Vec<u8>> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```

## stream_info

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#stream_info)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn check_output_rate() -> CodecResult<u32> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let enc = OggVorbisEncoder::create(writer, 48_000, 2, &options)?;
    Ok(enc.stream_info().sample_rate)
}
```

## written_frames

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#written_frames)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn count_written(pcm: &[f32]) -> CodecResult<u64> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    Ok(enc.written_frames())
}
```

## is_finalized

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#is_finalized)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn verify_finalized() -> CodecResult<bool> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.finalize()?;
    Ok(enc.is_finalized())
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#encode_frames_f32)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn push_f32(pcm: &[f32]) -> CodecResult<usize> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 2, &options)?;
    enc.encode_frames_f32(pcm)
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#encode_frames_i16)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn push_i16(pcm: &[i16]) -> CodecResult<usize> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 2, &options)?;
    enc.encode_frames_i16(pcm)
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#encode_frames_i32)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn push_i32(pcm: &[i32]) -> CodecResult<usize> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 2, &options)?;
    enc.encode_frames_i32(pcm)
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#encode_frames_f64)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn push_f64(pcm: &[f64]) -> CodecResult<usize> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 2, &options)?;
    enc.encode_frames_f64(pcm)
}
```

## finalize

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#finalize)

```rust
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, OggVorbisEncoder, VecWriter, VorbisEncodeOptions,
};

pub fn flush_stream(pcm: &[f32]) -> CodecResult<u64> {
    let options = VorbisEncodeOptions::new();
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = OggVorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    let info = enc.finalize()?;
    Ok(info.total_frames.unwrap_or(0))
}
```

## vorbisencoder_alias

[仕様を見る](../../docs/codec_vorbis/VorbisEncoder.md#vorbisencoder_alias)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AudioEncoder, CodecResult, VecWriter, VorbisEncodeOptions, VorbisEncoder,
};

pub fn encode_via_alias(pcm: &[f32]) -> CodecResult<Vec<u8>> {
    let options = VorbisEncodeOptions::new().with_quality(0.5);
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut enc = VorbisEncoder::create(writer, 48_000, 1, &options)?;
    let _ = enc.encode_frames_f32(pcm)?;
    let _ = enc.finalize()?;
    Ok(enc.into_inner().into_vec())
}
```
