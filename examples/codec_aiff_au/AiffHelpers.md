[サンプル集トップ](../index.md) > [codec_aiff_au](./index.md) > AiffHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/AiffHelpers.md)

# AiffHelpers コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## encode_aiff_bytes_f32

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_f32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, encode_aiff_bytes_f32,
};

// f32 ステレオ波形を IEEE Float32 BE AIFC バイト列へ一括エンコードする
pub fn to_aifc_f32(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::IeeeFloat32Be);
    encode_aiff_bytes_f32(samples, &options)
}
```

## encode_aiff_bytes_f64

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_f64)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, encode_aiff_bytes_f64,
};

// f64 波形を IEEE Float64 BE AIFC バイト列へ一括エンコードする
pub fn to_aifc_f64(samples: &[f64]) -> CodecResult<Vec<u8>> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::IeeeFloat64Be);
    encode_aiff_bytes_f64(samples, &options)
}
```

## encode_aiff_bytes_i16

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_i16)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, encode_aiff_bytes_i16,
};

// i16 モノラル波形を標準 16-bit BE AIFF バイト列へ一括エンコードする
pub fn to_aiff_i16(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let options = AiffEncodeOptions::new(44_100, 1, AiffSampleEncoding::LpcmI16Be);
    encode_aiff_bytes_i16(samples, &options)
}
```

## encode_aiff_bytes_i32

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_i32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, encode_aiff_bytes_i32,
};

// 左詰め i32 波形を 24-bit BE AIFF バイト列へ一括エンコードする
pub fn to_aiff_i24(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI24Be);
    encode_aiff_bytes_i32(samples, &options)
}
```

## write_aiff_file_f32

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#write_aiff_file_f32)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, write_aiff_file_f32,
};

// f32 波形を AIFF-C ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_aiff_f32(path: impl AsPath, samples: &[f32]) -> CodecResult<()> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::IeeeFloat32Be);
    write_aiff_file_f32(path, samples, &options)
}
```

## write_aiff_file_f64

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#write_aiff_file_f64)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, write_aiff_file_f64,
};

// f64 波形を AIFF-C ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_aiff_f64(path: impl AsPath, samples: &[f64]) -> CodecResult<()> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::IeeeFloat64Be);
    write_aiff_file_f64(path, samples, &options)
}
```

## write_aiff_file_i16

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#write_aiff_file_i16)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, write_aiff_file_i16,
};

// i16 波形を標準 AIFF ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_aiff_i16(path: impl AsPath, samples: &[i16]) -> CodecResult<()> {
    let options = AiffEncodeOptions::new(44_100, 2, AiffSampleEncoding::LpcmI16Be);
    write_aiff_file_i16(path, samples, &options)
}
```

## write_aiff_file_i32

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#write_aiff_file_i32)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, CodecResult, write_aiff_file_i32,
};

// 左詰め i32 波形を 32-bit BE AIFF ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_aiff_i32(path: impl AsPath, samples: &[i32]) -> CodecResult<()> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI32Be);
    write_aiff_file_i32(path, samples, &options)
}
```

## encode_aiff_bytes_with_options

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_with_options)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, encode_aiff_bytes_with_options,
};

// AudioError 返却ブリッジで f32 波形を AIFF バイト列へ符号化する
pub fn bridge_encode_aiff(samples: &[f32]) -> Result<Vec<u8>, AudioError> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI16Be);
    encode_aiff_bytes_with_options(samples, &options)
}
```

## write_aiff_file_with_options

[仕様を見る](../../docs/codec_aiff_au/AiffHelpers.md#write_aiff_file_with_options)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffSampleEncoding, write_aiff_file_with_options,
};

// AudioError 返却ブリッジで f32 波形を AIFF ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn bridge_write_aiff(path: impl AsPath, samples: &[f32]) -> Result<(), AudioError> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI16Be);
    write_aiff_file_with_options(path, samples, &options)
}
```
