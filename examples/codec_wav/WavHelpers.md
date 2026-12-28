[サンプル集トップ](../index.md) > [codec_wav](./index.md) > WavHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_wav/WavHelpers.md)

# WavHelpers コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## encode_wav_bytes_f32

[仕様を見る](../../docs/codec_wav/WavHelpers.md#encode_wav_bytes_f32)

```rust
#[cfg(feature = "codec-wav")]
fn to_wav_f32(samples: &[f32]) -> dotrs_audio::codec::CodecResult<alloc::vec::Vec<u8>> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, encode_wav_bytes_f32};

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat32Le);
    encode_wav_bytes_f32(samples, &opts)
}
```

## encode_wav_bytes_f64

[仕様を見る](../../docs/codec_wav/WavHelpers.md#encode_wav_bytes_f64)

```rust
#[cfg(feature = "codec-wav")]
fn to_wav_f64(samples: &[f64]) -> dotrs_audio::codec::CodecResult<alloc::vec::Vec<u8>> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, encode_wav_bytes_f64};

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat64Le);
    encode_wav_bytes_f64(samples, &opts)
}
```

## encode_wav_bytes_i16

[仕様を見る](../../docs/codec_wav/WavHelpers.md#encode_wav_bytes_i16)

```rust
#[cfg(feature = "codec-wav")]
fn to_wav_i16(samples: &[i16]) -> dotrs_audio::codec::CodecResult<alloc::vec::Vec<u8>> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, encode_wav_bytes_i16};

    let opts = WavEncodeOptions::new(44_100, 2, WaveSampleEncoding::LpcmI16Le);
    encode_wav_bytes_i16(samples, &opts)
}
```

## encode_wav_bytes_i32

[仕様を見る](../../docs/codec_wav/WavHelpers.md#encode_wav_bytes_i32)

```rust
#[cfg(feature = "codec-wav")]
fn to_wav_i32(samples: &[i32]) -> dotrs_audio::codec::CodecResult<alloc::vec::Vec<u8>> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, encode_wav_bytes_i32};

    let opts = WavEncodeOptions::new(96_000, 2, WaveSampleEncoding::LpcmI24Le);
    encode_wav_bytes_i32(samples, &opts)
}
```

## write_wav_file_f32

[仕様を見る](../../docs/codec_wav/WavHelpers.md#write_wav_file_f32)

```rust
#[cfg(all(feature = "codec-wav", feature = "fs"))]
fn save_wav_f32(path: &str, samples: &[f32]) -> dotrs_audio::codec::CodecResult<()> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, write_wav_file_f32};

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat32Le);
    write_wav_file_f32(path, samples, &opts)
}
```

## write_wav_file_f64

[仕様を見る](../../docs/codec_wav/WavHelpers.md#write_wav_file_f64)

```rust
#[cfg(all(feature = "codec-wav", feature = "fs"))]
fn save_wav_f64(path: &str, samples: &[f64]) -> dotrs_audio::codec::CodecResult<()> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, write_wav_file_f64};

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat64Le);
    write_wav_file_f64(path, samples, &opts)
}
```

## write_wav_file_i16

[仕様を見る](../../docs/codec_wav/WavHelpers.md#write_wav_file_i16)

```rust
#[cfg(all(feature = "codec-wav", feature = "fs"))]
fn save_wav_i16(path: &str, samples: &[i16]) -> dotrs_audio::codec::CodecResult<()> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, write_wav_file_i16};

    let opts = WavEncodeOptions::new(44_100, 2, WaveSampleEncoding::LpcmI16Le);
    write_wav_file_i16(path, samples, &opts)
}
```

## write_wav_file_i32

[仕様を見る](../../docs/codec_wav/WavHelpers.md#write_wav_file_i32)

```rust
#[cfg(all(feature = "codec-wav", feature = "fs"))]
fn save_wav_i32(path: &str, samples: &[i32]) -> dotrs_audio::codec::CodecResult<()> {
    use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding, write_wav_file_i32};

    let opts = WavEncodeOptions::new(96_000, 2, WaveSampleEncoding::LpcmI24Le);
    write_wav_file_i32(path, samples, &opts)
}
```

## encode_wav_bytes_with_options

[仕様を見る](../../docs/codec_wav/WavHelpers.md#encode_wav_bytes_with_options)

```rust
#[cfg(feature = "codec-wav")]
fn to_wav_bridge(samples: &[f32]) -> Result<alloc::vec::Vec<u8>, dotrs_audio::AudioError> {
    use dotrs_audio::codec::{
        WavContainerMode, WavEncodeOptions, WaveSampleEncoding, encode_wav_bytes_with_options,
    };

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI24Le)
        .with_container_mode(WavContainerMode::AutoRf64);
    encode_wav_bytes_with_options(samples, &opts)
}
```

## write_wav_file_with_options

[仕様を見る](../../docs/codec_wav/WavHelpers.md#write_wav_file_with_options)

```rust
#[cfg(all(feature = "codec-wav", feature = "fs"))]
fn save_wav_bridge(path: &str, samples: &[f32]) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::codec::{
        WavContainerMode, WavEncodeOptions, WaveSampleEncoding, write_wav_file_with_options,
    };

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI24Le)
        .with_container_mode(WavContainerMode::AutoRf64);
    write_wav_file_with_options(path, samples, &opts)
}
```
