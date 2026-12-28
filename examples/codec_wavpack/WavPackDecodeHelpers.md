[サンプル集トップ](../index.md) > [codec_wavpack](./index.md) > WavPackDecodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md)

# `WavPackDecodeHelpers` コード例

## decode_wavpack_bytes_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_bytes_f32};

pub fn load_f32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_wavpack_bytes_f32(data, &quota).ok()
}
```

## decode_wavpack_bytes_i16

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_i16)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_bytes_i16};

pub fn load_i16(data: &[u8]) -> Option<(AudioStreamInfo, Vec<i16>)> {
    let quota = CodecQuota::new();
    decode_wavpack_bytes_i16(data, &quota).ok()
}
```

## decode_wavpack_bytes_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_bytes_i32};

pub fn load_left_i32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_wavpack_bytes_i32(data, &quota).ok()
}
```

## decode_wavpack_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_i32};

pub fn load_raw_i32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_wavpack_i32(data, &quota).ok()
}
```

## decode_wavpack_raw_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_raw_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_raw_f32};

pub fn load_raw_f32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_wavpack_raw_f32(data, &quota).ok()
}
```

## decode_wavpack_with_correction_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_with_correction_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_with_correction_f32};

pub fn load_corrected_f32(wv: &[u8], wvc: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_wavpack_with_correction_f32(wv, wvc, &quota).ok()
}
```

## decode_wavpack_with_correction_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_with_correction_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_wavpack_with_correction_i32};

pub fn load_corrected_i32(wv: &[u8], wvc: &[u8]) -> Option<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_wavpack_with_correction_i32(wv, wvc, &quota).ok()
}
```

## decode_wavpack_file_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_f32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn load_file_f32(path: &str) -> Option<usize> {
    let quota = dotrs_audio::codec::CodecQuota::new();
    let (_info, pcm) = dotrs_audio::codec::decode_wavpack_file_f32(path, &quota).ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_file_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_i32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn load_file_i32(path: &str) -> Option<usize> {
    let quota = dotrs_audio::codec::CodecQuota::new();
    let (_info, pcm) = dotrs_audio::codec::decode_wavpack_file_i32(path, &quota).ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_files_with_correction_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_f32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn load_pair_files_f32(wv_path: &str, wvc_path: &str) -> Option<usize> {
    let quota = dotrs_audio::codec::CodecQuota::new();
    let (_info, pcm) =
        dotrs_audio::codec::decode_wavpack_files_with_correction_f32(wv_path, wvc_path, &quota)
            .ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_files_with_correction_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_i32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn load_pair_files_i32(wv_path: &str, wvc_path: &str) -> Option<usize> {
    let quota = dotrs_audio::codec::CodecQuota::new();
    let (_info, pcm) =
        dotrs_audio::codec::decode_wavpack_files_with_correction_i32(wv_path, wvc_path, &quota)
            .ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_bytes

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{AudioStreamInfo, decode_wavpack_bytes};

pub fn facade_load_f32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = AudioQuota::default();
    decode_wavpack_bytes(data, &quota).ok()
}
```

## decode_wavpack_bytes_to_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_to_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{AudioStreamInfo, decode_wavpack_bytes_to_f32};

pub fn facade_load_f32_alias(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = AudioQuota::default();
    decode_wavpack_bytes_to_f32(data, &quota).ok()
}
```

## decode_wavpack_bytes_to_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_to_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{AudioStreamInfo, decode_wavpack_bytes_to_i32};

pub fn facade_load_i32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<i32>)> {
    let quota = AudioQuota::default();
    decode_wavpack_bytes_to_i32(data, &quota).ok()
}
```

## decode_wavpack_bytes_with_correction_to_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_with_correction_to_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{AudioStreamInfo, decode_wavpack_bytes_with_correction_to_f32};

pub fn facade_load_corrected_f32(wv: &[u8], wvc: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = AudioQuota::default();
    decode_wavpack_bytes_with_correction_to_f32(wv, wvc, &quota).ok()
}
```

## decode_wavpack_bytes_with_correction_to_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_with_correction_to_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{AudioStreamInfo, decode_wavpack_bytes_with_correction_to_i32};

pub fn facade_load_corrected_i32(wv: &[u8], wvc: &[u8]) -> Option<(AudioStreamInfo, Vec<i32>)> {
    let quota = AudioQuota::default();
    decode_wavpack_bytes_with_correction_to_i32(wv, wvc, &quota).ok()
}
```

## decode_wavpack_file_to_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_to_f32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_load_file_f32(path: &str) -> Option<usize> {
    let quota = dotrs_audio::AudioQuota::default();
    let (_info, pcm) = dotrs_audio::codec::decode_wavpack_file_to_f32(path, &quota).ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_file_to_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_to_i32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_load_file_i32(path: &str) -> Option<usize> {
    let quota = dotrs_audio::AudioQuota::default();
    let (_info, pcm) = dotrs_audio::codec::decode_wavpack_file_to_i32(path, &quota).ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_files_with_correction_to_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_to_f32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_load_pair_files_f32(wv_path: &str, wvc_path: &str) -> Option<usize> {
    let quota = dotrs_audio::AudioQuota::default();
    let (_info, pcm) =
        dotrs_audio::codec::decode_wavpack_files_with_correction_to_f32(wv_path, wvc_path, &quota)
            .ok()?;
    Some(pcm.len())
}
```

## decode_wavpack_files_with_correction_to_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_to_i32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_load_pair_files_i32(wv_path: &str, wvc_path: &str) -> Option<usize> {
    let quota = dotrs_audio::AudioQuota::default();
    let (_info, pcm) =
        dotrs_audio::codec::decode_wavpack_files_with_correction_to_i32(wv_path, wvc_path, &quota)
            .ok()?;
    Some(pcm.len())
}
```

## pump_wavpack_bytes_to_stream

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecodeHelpers.md#pump_wavpack_bytes_to_stream)

```rust
use dotrs_audio::codec::pump_wavpack_bytes_to_stream;
use dotrs_audio::{AudioOutputStream, AudioQuota};

pub fn feed_stream(wv_data: &[u8], stream: &mut AudioOutputStream) -> Option<usize> {
    let quota = AudioQuota::default();
    pump_wavpack_bytes_to_stream(wv_data, stream, 4_096, &quota).ok()
}
```
