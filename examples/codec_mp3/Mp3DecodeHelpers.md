[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3DecodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3DecodeHelpers.md)

# Mp3DecodeHelpers コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## decode_mp3_bytes_f32

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f32)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, decode_mp3_bytes_f32};

fn load_mp3_f32(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let (_info, samples) = decode_mp3_bytes_f32(mp3_bytes, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_bytes_f32_with_gapless

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f32_with_gapless)

```rust
use dotrs_audio_codec::{CodecResult, Mp3DecodeOptions, decode_mp3_bytes_f32_with_gapless};

fn load_mp3_gapless(mp3_bytes: &[u8]) -> CodecResult<(bool, usize)> {
    let options = Mp3DecodeOptions::new().with_gapless_trim(true);
    let (_info, gapless, samples) = decode_mp3_bytes_f32_with_gapless(mp3_bytes, &options)?;
    Ok((gapless.has_gapless_tag, samples.len()))
}
```

## decode_mp3_bytes_f64

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f64)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, decode_mp3_bytes_f64};

fn load_mp3_f64(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let (_info, samples) = decode_mp3_bytes_f64(mp3_bytes, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_bytes_i16

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_i16)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, decode_mp3_bytes_i16};

fn load_mp3_i16(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let (_info, samples) = decode_mp3_bytes_i16(mp3_bytes, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_bytes_i32

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_i32)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, decode_mp3_bytes_i32};

fn load_mp3_i32(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let (_info, samples) = decode_mp3_bytes_i32(mp3_bytes, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_file_f32

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_f32)

```rust
#[cfg(feature = "fs")]
fn load_mp3_file(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<usize> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    let (_info, samples) = dotrs_audio_codec::decode_mp3_file_f32(path, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_file_f32_with_gapless

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_f32_with_gapless)

```rust
#[cfg(feature = "fs")]
fn load_mp3_file_gapless(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(bool, usize)> {
    let options = dotrs_audio_codec::Mp3DecodeOptions::new().with_gapless_trim(true);
    let (_info, gapless, samples) =
        dotrs_audio_codec::decode_mp3_file_f32_with_gapless(path, &options)?;
    Ok((gapless.has_gapless_tag, samples.len()))
}
```

## decode_mp3_bytes_to_f32

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_to_f32)

```rust
#[cfg(feature = "codec-mp3")]
fn bridge_bytes_f32(mp3_bytes: &[u8]) -> Result<usize, dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    let (_info, samples) = dotrs_audio::codec_bridge::decode_mp3_bytes_to_f32(mp3_bytes, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_bytes_with_gapless

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_with_gapless)

```rust
#[cfg(feature = "codec-mp3")]
fn bridge_bytes_gapless(mp3_bytes: &[u8]) -> Result<(u32, usize), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    let (_info, gapless, samples) =
        dotrs_audio::codec_bridge::decode_mp3_bytes_with_gapless(mp3_bytes, true, &quota)?;
    Ok((gapless.lead_in_trim_frames, samples.len()))
}
```

## decode_mp3_file_to_f32

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_to_f32)

```rust
#[cfg(all(feature = "codec-mp3", feature = "fs"))]
fn bridge_file_f32(
    path: impl dotrs::System::IO::AsPath,
) -> Result<usize, dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    let (_info, samples) = dotrs_audio::codec_bridge::decode_mp3_file_to_f32(path, &quota)?;
    Ok(samples.len())
}
```

## decode_mp3_file_with_gapless

[仕様を見る](../../docs/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_with_gapless)

```rust
#[cfg(all(feature = "codec-mp3", feature = "fs"))]
fn bridge_file_gapless(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(u32, usize), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    let (_info, gapless, samples) =
        dotrs_audio::codec_bridge::decode_mp3_file_with_gapless(path, true, &quota)?;
    Ok((gapless.tail_trim_frames, samples.len()))
}
```
