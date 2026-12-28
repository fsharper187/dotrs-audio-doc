[サンプル集トップ](../index.md) > [codec_wavpack](./index.md) > WavPackEncodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md)

# `WavPackEncodeHelpers` コード例

## encode_wavpack_bytes_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_bytes_f32};

pub fn encode_f32(pcm: &[f32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 2);
    encode_wavpack_bytes_f32(pcm, &opts).ok()
}
```

## encode_wavpack_bytes_i16

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_i16)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_bytes_i16};

pub fn encode_i16(pcm: &[i16]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(44_100, 2);
    encode_wavpack_bytes_i16(pcm, &opts).ok()
}
```

## encode_wavpack_bytes_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_bytes_i32};

pub fn encode_left_i32(pcm: &[i32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    encode_wavpack_bytes_i32(pcm, &opts).ok()
}
```

## encode_wavpack_hybrid_pair_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeMode, WavPackEncodeOptions, encode_wavpack_hybrid_pair_f32};

pub fn encode_pair_f32(pcm: &[f32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 2)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, true));
    encode_wavpack_hybrid_pair_f32(pcm, &opts).ok()
}
```

## encode_wavpack_hybrid_pair_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeMode, WavPackEncodeOptions, encode_wavpack_hybrid_pair_i32};

pub fn encode_pair_i32(pcm: &[i32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 1)
        .with_bits_per_sample(16)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, false));
    encode_wavpack_hybrid_pair_i32(pcm, &opts).ok()
}
```

## encode_wavpack_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_i32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_i32};

pub fn encode_raw_i32(pcm: &[i32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    encode_wavpack_i32(pcm, &opts).ok()
}
```

## encode_wavpack_raw_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_raw_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_raw_f32};

pub fn encode_raw_f32(pcm: &[f32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_float32();
    encode_wavpack_raw_f32(pcm, &opts).ok()
}
```

## write_wavpack_file_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_file_f32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn save_f32(path: &str, pcm: &[f32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 2);
    dotrs_audio::codec::write_wavpack_file_f32(path, pcm, &opts).is_ok()
}
```

## write_wavpack_file_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_file_i32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn save_i32(path: &str, pcm: &[i32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    dotrs_audio::codec::write_wavpack_file_i32(path, pcm, &opts).is_ok()
}
```

## write_wavpack_hybrid_files_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_files_f32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn save_hybrid_f32(wv_path: &str, wvc_path: &str, pcm: &[f32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 2)
        .with_mode(dotrs_audio::codec::WavPackEncodeMode::hybrid_bps(4.0, true));
    dotrs_audio::codec::write_wavpack_hybrid_files_f32(wv_path, wvc_path, pcm, &opts).is_ok()
}
```

## write_wavpack_hybrid_files_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_files_i32)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn save_hybrid_i32(wv_path: &str, wvc_path: &str, pcm: &[i32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 1)
        .with_bits_per_sample(16)
        .with_mode(dotrs_audio::codec::WavPackEncodeMode::hybrid_bps(4.0, false));
    dotrs_audio::codec::write_wavpack_hybrid_files_i32(wv_path, wvc_path, pcm, &opts).is_ok()
}
```

## encode_wavpack_bytes

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::encode_wavpack_bytes;

pub fn facade_encode_f32(pcm: &[f32]) -> Option<Vec<u8>> {
    let quota = AudioQuota::default();
    encode_wavpack_bytes(pcm, 48_000, 2, &quota).ok()
}
```

## encode_wavpack_bytes_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_with_options)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_bytes_with_options};

pub fn facade_encode_with_opts(pcm: &[f32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 2);
    encode_wavpack_bytes_with_options(pcm, &opts).ok()
}
```

## encode_wavpack_i32_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_i32_with_options)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{WavPackEncodeOptions, encode_wavpack_i32_with_options};

pub fn facade_encode_i32(pcm: &[i32]) -> Option<Vec<u8>> {
    let opts = WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    encode_wavpack_i32_with_options(pcm, &opts).ok()
}
```

## encode_wavpack_hybrid_pair_bytes_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_bytes_with_options)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    WavPackEncodeMode, WavPackEncodeOptions, encode_wavpack_hybrid_pair_bytes_with_options,
};

pub fn facade_encode_pair_f32(pcm: &[f32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 2)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, true));
    encode_wavpack_hybrid_pair_bytes_with_options(pcm, &opts).ok()
}
```

## encode_wavpack_hybrid_pair_i32_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_i32_with_options)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    WavPackEncodeMode, WavPackEncodeOptions, encode_wavpack_hybrid_pair_i32_with_options,
};

pub fn facade_encode_pair_i32(pcm: &[i32]) -> Option<(Vec<u8>, Vec<u8>)> {
    let opts = WavPackEncodeOptions::new(48_000, 1)
        .with_bits_per_sample(16)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, false));
    encode_wavpack_hybrid_pair_i32_with_options(pcm, &opts).ok()
}
```

## encode_wavpack_file

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_file)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_save_default(path: &str, pcm: &[f32]) -> bool {
    let quota = dotrs_audio::AudioQuota::default();
    dotrs_audio::codec::encode_wavpack_file(path, pcm, 48_000, 2, &quota).is_ok()
}
```

## write_wavpack_file_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_file_with_options)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_save_f32(path: &str, pcm: &[f32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 2);
    dotrs_audio::codec::write_wavpack_file_with_options(path, pcm, &opts).is_ok()
}
```

## write_wavpack_i32_file_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_i32_file_with_options)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_save_i32(path: &str, pcm: &[i32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 1).with_bits_per_sample(24);
    dotrs_audio::codec::write_wavpack_i32_file_with_options(path, pcm, &opts).is_ok()
}
```

## write_wavpack_hybrid_files_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_files_with_options)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_save_hybrid_f32(wv_path: &str, wvc_path: &str, pcm: &[f32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 2)
        .with_mode(dotrs_audio::codec::WavPackEncodeMode::hybrid_bps(4.0, true));
    dotrs_audio::codec::write_wavpack_hybrid_files_with_options(wv_path, wvc_path, pcm, &opts)
        .is_ok()
}
```

## write_wavpack_hybrid_i32_files_with_options

[仕様へ戻る](../../docs/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_i32_files_with_options)

```rust
#[cfg(all(feature = "codec-wavpack", feature = "fs"))]
pub fn facade_save_hybrid_i32(wv_path: &str, wvc_path: &str, pcm: &[i32]) -> bool {
    let opts = dotrs_audio::codec::WavPackEncodeOptions::new(48_000, 1)
        .with_bits_per_sample(16)
        .with_mode(dotrs_audio::codec::WavPackEncodeMode::hybrid_bps(4.0, false));
    dotrs_audio::codec::write_wavpack_hybrid_i32_files_with_options(wv_path, wvc_path, pcm, &opts)
        .is_ok()
}
```
