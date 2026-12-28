[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisDecodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisDecodeHelpers.md)

# VorbisDecodeHelpers コード例

## decode_vorbis_bytes_f32

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_vorbis_bytes_f32};

pub fn decode_all_f32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_vorbis_bytes_f32(data, &quota)
}
```

## decode_vorbis_bytes_f32_with_loop

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f32_with_loop)

```rust
use dotrs_audio::codec::{
    CodecQuota, CodecResult, VorbisDecodedAudio, decode_vorbis_bytes_f32_with_loop,
};

pub fn decode_with_loop(data: &[u8]) -> CodecResult<VorbisDecodedAudio<f32>> {
    let quota = CodecQuota::new();
    decode_vorbis_bytes_f32_with_loop(data, &quota)
}
```

## decode_vorbis_bytes_f64

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_vorbis_bytes_f64};

pub fn decode_all_f64(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f64>)> {
    let quota = CodecQuota::new();
    decode_vorbis_bytes_f64(data, &quota)
}
```

## decode_vorbis_bytes_i16

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_vorbis_bytes_i16};

pub fn decode_all_i16(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i16>)> {
    let quota = CodecQuota::new();
    decode_vorbis_bytes_i16(data, &quota)
}
```

## decode_vorbis_bytes_i32

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_vorbis_bytes_i32};

pub fn decode_all_i32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_vorbis_bytes_i32(data, &quota)
}
```

## decode_vorbis_file_f32

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn load_file_f32(path: &str) -> dotrs_audio::codec::CodecResult<usize> {
    use dotrs_audio::codec::{CodecQuota, decode_vorbis_file_f32};
    let quota = CodecQuota::new();
    let (_info, samples) = decode_vorbis_file_f32(path, &quota)?;
    Ok(samples.len())
}
```

## decode_vorbis_file_f32_with_loop

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_f32_with_loop)

```rust
#[cfg(feature = "fs")]
pub fn load_file_loop(path: &str) -> dotrs_audio::codec::CodecResult<Option<u64>> {
    use dotrs_audio::codec::{CodecQuota, decode_vorbis_file_f32_with_loop};
    let quota = CodecQuota::new();
    let (_info, loop_info, _samples) = decode_vorbis_file_f32_with_loop(path, &quota)?;
    Ok(loop_info.map(|l| l.start_frame))
}
```

## decode_vorbis_bytes_to_f32

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_to_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_vorbis_bytes_to_f32};
use dotrs_audio::{AudioError, AudioQuota};

pub fn bridge_decode_bytes(data: &[u8]) -> Result<(AudioStreamInfo, Vec<f32>), AudioError> {
    let quota = AudioQuota::default();
    decode_vorbis_bytes_to_f32(data, &quota)
}
```

## decode_vorbis_bytes_with_loop

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_with_loop)

```rust
use dotrs_audio::codec::{VorbisDecodedAudio, decode_vorbis_bytes_with_loop};
use dotrs_audio::{AudioError, AudioQuota};

pub fn bridge_decode_bytes_loop(data: &[u8]) -> Result<VorbisDecodedAudio<f32>, AudioError> {
    let quota = AudioQuota::default();
    decode_vorbis_bytes_with_loop(data, &quota)
}
```

## decode_vorbis_file_to_f32

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_to_f32)

```rust
#[cfg(feature = "fs")]
pub fn bridge_decode_file(path: &str) -> Result<usize, dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::codec::decode_vorbis_file_to_f32;
    let quota = AudioQuota::default();
    let (_info, samples) = decode_vorbis_file_to_f32(path, &quota)?;
    Ok(samples.len())
}
```

## decode_vorbis_file_with_loop

[仕様を見る](../../docs/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_with_loop)

```rust
#[cfg(feature = "fs")]
pub fn bridge_decode_file_loop(path: &str) -> Result<Option<u64>, dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::codec::decode_vorbis_file_with_loop;
    let quota = AudioQuota::default();
    let (_info, loop_info, _samples) = decode_vorbis_file_with_loop(path, &quota)?;
    Ok(loop_info.map(|l| l.start_frame))
}
```
