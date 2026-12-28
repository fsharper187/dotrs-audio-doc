[サンプル集トップ](../index.md) > [codec_flac](./index.md) > FlacDecodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/FlacDecodeHelpers.md)

# FlacDecodeHelpers コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## decode_flac_bytes_f32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_flac_bytes_f32};

pub fn load_f32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_flac_bytes_f32(data, &quota)
}
```

## decode_flac_bytes_f64

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_flac_bytes_f64};

pub fn load_f64(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f64>)> {
    let quota = CodecQuota::new();
    decode_flac_bytes_f64(data, &quota)
}
```

## decode_flac_bytes_i16

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_flac_bytes_i16};

pub fn load_i16(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i16>)> {
    let quota = CodecQuota::new();
    decode_flac_bytes_i16(data, &quota)
}
```

## decode_flac_bytes_i32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_flac_bytes_i32};

pub fn load_left_shifted_i32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_flac_bytes_i32(data, &quota)
}
```

## decode_flac_i32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecQuota, CodecResult, FlacStreamInfo, decode_flac_i32};

pub fn load_raw_i32(data: &[u8]) -> CodecResult<(FlacStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_flac_i32(data, &quota)
}
```

## decode_flac_i32_with_options

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_i32_with_options)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{
    CodecResult, FlacDecodeOptions, FlacStreamInfo, decode_flac_i32_with_options,
};

pub fn load_raw_i32_no_md5(data: &[u8]) -> CodecResult<(FlacStreamInfo, Vec<i32>)> {
    let opts = FlacDecodeOptions::new().with_verify_md5(false);
    decode_flac_i32_with_options(data, &opts)
}
```

## decode_flac_file_f32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn load_file_f32(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<f32>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_flac_file_f32(path, &quota)
}
```

## decode_flac_file_i16

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_file_i16)

```rust
#[cfg(feature = "fs")]
pub fn load_file_i16(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<i16>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_flac_file_i16(path, &quota)
}
```

## decode_flac_file_i32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn load_file_raw_i32(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::FlacStreamInfo, alloc::vec::Vec<i32>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_flac_file_i32(path, &quota)
}
```

## decode_flac_bytes_to_f32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_to_f32)

```rust
#[cfg(feature = "codec-flac")]
pub fn bridge_load_f32(
    data: &[u8],
    quota: &dotrs_audio::AudioQuota,
) -> Result<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    dotrs_audio::decode_flac_bytes_to_f32(data, quota)
}
```

## decode_flac_bytes_to_i32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_to_i32)

```rust
#[cfg(feature = "codec-flac")]
pub fn bridge_load_raw_i32(
    data: &[u8],
    quota: &dotrs_audio::AudioQuota,
) -> Result<(dotrs_audio_codec::FlacStreamInfo, alloc::vec::Vec<i32>), dotrs_audio::AudioError> {
    dotrs_audio::decode_flac_bytes_to_i32(data, quota)
}
```

## decode_flac_file_to_f32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_file_to_f32)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn bridge_load_file_f32(
    path: impl dotrs::System::IO::AsPath,
    quota: &dotrs_audio::AudioQuota,
) -> Result<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    dotrs_audio::decode_flac_file_to_f32(path, quota)
}
```

## decode_flac_file_to_i32

[仕様を見る](../../docs/codec_flac/FlacDecodeHelpers.md#decode_flac_file_to_i32)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn bridge_load_file_raw_i32(
    path: impl dotrs::System::IO::AsPath,
    quota: &dotrs_audio::AudioQuota,
) -> Result<(dotrs_audio_codec::FlacStreamInfo, alloc::vec::Vec<i32>), dotrs_audio::AudioError> {
    dotrs_audio::decode_flac_file_to_i32(path, quota)
}
```
