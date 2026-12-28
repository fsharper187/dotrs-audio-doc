[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisEncodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisEncodeHelpers.md)

# VorbisEncodeHelpers コード例

## encode_vorbis_bytes_f32

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, VorbisEncodeOptions, encode_vorbis_bytes_f32};

pub fn encode_f32(pcm: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = VorbisEncodeOptions::new().with_quality(0.6);
    encode_vorbis_bytes_f32(pcm, 48_000, 2, &opts)
}
```

## encode_vorbis_bytes_f64

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, VorbisEncodeOptions, encode_vorbis_bytes_f64};

pub fn encode_f64(pcm: &[f64]) -> CodecResult<Vec<u8>> {
    let opts = VorbisEncodeOptions::new();
    encode_vorbis_bytes_f64(pcm, 48_000, 2, &opts)
}
```

## encode_vorbis_bytes_i16

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, VorbisEncodeOptions, encode_vorbis_bytes_i16};

pub fn encode_i16(pcm: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = VorbisEncodeOptions::new();
    encode_vorbis_bytes_i16(pcm, 44_100, 2, &opts)
}
```

## encode_vorbis_bytes_i32

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, VorbisEncodeOptions, encode_vorbis_bytes_i32};

pub fn encode_i32(pcm: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = VorbisEncodeOptions::new();
    encode_vorbis_bytes_i32(pcm, 48_000, 2, &opts)
}
```

## write_vorbis_file_f32

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn save_f32_file(path: &str, pcm: &[f32]) -> dotrs_audio::codec::CodecResult<()> {
    use dotrs_audio::codec::{VorbisEncodeOptions, write_vorbis_file_f32};
    let opts = VorbisEncodeOptions::new().with_quality(0.5);
    write_vorbis_file_f32(path, pcm, 48_000, 2, &opts)
}
```

## write_vorbis_file_i16

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_i16)

```rust
#[cfg(feature = "fs")]
pub fn save_i16_file(path: &str, pcm: &[i16]) -> dotrs_audio::codec::CodecResult<()> {
    use dotrs_audio::codec::{VorbisEncodeOptions, write_vorbis_file_i16};
    let opts = VorbisEncodeOptions::new();
    write_vorbis_file_i16(path, pcm, 48_000, 2, &opts)
}
```

## encode_vorbis_bytes

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::encode_vorbis_bytes;
use dotrs_audio::{AudioError, AudioQuota};

pub fn bridge_encode_bytes(pcm: &[f32]) -> Result<Vec<u8>, AudioError> {
    let quota = AudioQuota::default();
    encode_vorbis_bytes(pcm, 48_000, 2, &quota)
}
```

## encode_vorbis_bytes_with_options

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_with_options)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{VorbisEncodeOptions, encode_vorbis_bytes_with_options};
use dotrs_audio::{AudioError, AudioQuota};

pub fn bridge_encode_with_loop(pcm: &[f32]) -> Result<Vec<u8>, AudioError> {
    let opts = VorbisEncodeOptions::new()
        .with_quality(0.7)
        .with_loop_region(1_024, 4_096);
    let quota = AudioQuota::default();
    encode_vorbis_bytes_with_options(pcm, 48_000, 2, &opts, &quota)
}
```

## encode_vorbis_file

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_file)

```rust
#[cfg(feature = "fs")]
pub fn bridge_save_file(path: &str, pcm: &[f32]) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::codec::encode_vorbis_file;
    let quota = AudioQuota::default();
    encode_vorbis_file(path, pcm, 48_000, 2, &quota)
}
```

## write_vorbis_file_with_options

[仕様を見る](../../docs/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn bridge_save_file_with_opts(
    path: &str,
    pcm: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::codec::{VorbisEncodeOptions, write_vorbis_file_with_options};
    let opts = VorbisEncodeOptions::new().with_quality(0.6);
    let quota = AudioQuota::default();
    write_vorbis_file_with_options(path, pcm, 48_000, 2, &opts, &quota)
}
```
