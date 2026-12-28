[サンプル集トップ](../index.md) > [codec_flac](./index.md) > FlacEncodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/FlacEncodeHelpers.md)

# FlacEncodeHelpers コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## encode_flac_bytes_f32

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, FlacEncodeOptions, encode_flac_bytes_f32};

pub fn save_bytes_f32(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new();
    encode_flac_bytes_f32(samples, &opts)
}
```

## encode_flac_bytes_f64

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, FlacEncodeOptions, encode_flac_bytes_f64};

pub fn save_bytes_f64(samples: &[f64]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new().with_bits_per_sample(24);
    encode_flac_bytes_f64(samples, &opts)
}
```

## encode_flac_bytes_i16

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, FlacEncodeOptions, encode_flac_bytes_i16};

pub fn save_bytes_i16(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new();
    encode_flac_bytes_i16(samples, &opts)
}
```

## encode_flac_bytes_i32

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, FlacEncodeOptions, encode_flac_bytes_i32};

pub fn save_bytes_left_shifted_i32(samples_q31: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new().with_bits_per_sample(24);
    encode_flac_bytes_i32(samples_q31, &opts)
}
```

## encode_flac_i32

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, FlacEncodeOptions, encode_flac_i32};

pub fn save_bytes_raw_i32(samples_raw: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = FlacEncodeOptions::new().with_bits_per_sample(24);
    encode_flac_i32(samples_raw, &opts)
}
```

## write_flac_file_f32

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#write_flac_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn save_file_f32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::FlacEncodeOptions::new();
    dotrs_audio_codec::write_flac_file_f32(path, samples, &opts)
}
```

## write_flac_file_f64

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#write_flac_file_f64)

```rust
#[cfg(feature = "fs")]
pub fn save_file_f64(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f64],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::FlacEncodeOptions::new().with_bits_per_sample(24);
    dotrs_audio_codec::write_flac_file_f64(path, samples, &opts)
}
```

## write_flac_file_i16

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#write_flac_file_i16)

```rust
#[cfg(feature = "fs")]
pub fn save_file_i16(
    path: impl dotrs::System::IO::AsPath,
    samples: &[i16],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::FlacEncodeOptions::new();
    dotrs_audio_codec::write_flac_file_i16(path, samples, &opts)
}
```

## write_flac_file_i32

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#write_flac_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn save_file_raw_i32(
    path: impl dotrs::System::IO::AsPath,
    samples_raw: &[i32],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::FlacEncodeOptions::new().with_bits_per_sample(24);
    dotrs_audio_codec::write_flac_file_i32(path, samples_raw, &opts)
}
```

## encode_flac_bytes_with_options

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_with_options)

```rust
#[cfg(feature = "codec-flac")]
pub fn bridge_encode_f32(
    samples: &[f32],
    options: &dotrs_audio_codec::FlacEncodeOptions,
) -> Result<alloc::vec::Vec<u8>, dotrs_audio::AudioError> {
    dotrs_audio::encode_flac_bytes_with_options(samples, options)
}
```

## encode_flac_i32_with_options

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#encode_flac_i32_with_options)

```rust
#[cfg(feature = "codec-flac")]
pub fn bridge_encode_raw_i32(
    samples_raw: &[i32],
    options: &dotrs_audio_codec::FlacEncodeOptions,
) -> Result<alloc::vec::Vec<u8>, dotrs_audio::AudioError> {
    dotrs_audio::encode_flac_i32_with_options(samples_raw, options)
}
```

## write_flac_file_with_options

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#write_flac_file_with_options)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn bridge_write_file_f32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
    options: &dotrs_audio_codec::FlacEncodeOptions,
) -> Result<(), dotrs_audio::AudioError> {
    dotrs_audio::write_flac_file_with_options(path, samples, options)
}
```

## write_flac_i32_file_with_options

[仕様を見る](../../docs/codec_flac/FlacEncodeHelpers.md#write_flac_i32_file_with_options)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn bridge_write_file_raw_i32(
    path: impl dotrs::System::IO::AsPath,
    samples_raw: &[i32],
    options: &dotrs_audio_codec::FlacEncodeOptions,
) -> Result<(), dotrs_audio::AudioError> {
    dotrs_audio::write_flac_i32_file_with_options(path, samples_raw, options)
}
```
