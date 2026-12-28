[サンプル集トップ](../index.md) > [codec_qoa](./index.md) > QoaHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_qoa/QoaHelpers.md)

# QoaHelpers コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## decode_qoa_bytes_f32

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#decode_qoa_bytes_f32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_qoa_bytes_f32};

// QOA バイト列を全フレーム f32 へ一括デコードする
pub fn from_qoa_f32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_qoa_bytes_f32(data, &quota)
}
```

## decode_qoa_bytes_f64

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#decode_qoa_bytes_f64)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_qoa_bytes_f64};

// QOA バイト列を全フレーム f64 へ一括デコードする
pub fn from_qoa_f64(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f64>)> {
    let quota = CodecQuota::new();
    decode_qoa_bytes_f64(data, &quota)
}
```

## decode_qoa_bytes_i16

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#decode_qoa_bytes_i16)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_qoa_bytes_i16};

// QOA バイト列を全フレーム i16 へ一括デコードする
pub fn from_qoa_i16(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i16>)> {
    let quota = CodecQuota::new();
    decode_qoa_bytes_i16(data, &quota)
}
```

## decode_qoa_bytes_i32

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#decode_qoa_bytes_i32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_qoa_bytes_i32};

// QOA バイト列を全フレーム左詰め i32 へ一括デコードする
pub fn from_qoa_i32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_qoa_bytes_i32(data, &quota)
}
```

## encode_qoa_bytes_f32

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#encode_qoa_bytes_f32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, encode_qoa_bytes_f32};

// f32 波形を QOA バイト列へ一括エンコードする
pub fn to_qoa_f32(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let options = QoaEncodeOptions::new(48_000, 2);
    encode_qoa_bytes_f32(samples, &options)
}
```

## encode_qoa_bytes_f64

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#encode_qoa_bytes_f64)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, encode_qoa_bytes_f64};

// f64 波形を QOA バイト列へ一括エンコードする
pub fn to_qoa_f64(samples: &[f64]) -> CodecResult<Vec<u8>> {
    let options = QoaEncodeOptions::new(48_000, 2);
    encode_qoa_bytes_f64(samples, &options)
}
```

## encode_qoa_bytes_i16

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#encode_qoa_bytes_i16)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, encode_qoa_bytes_i16};

// i16 波形を QOA バイト列へ一括エンコードする
pub fn to_qoa_i16(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let options = QoaEncodeOptions::new(44_100, 1);
    encode_qoa_bytes_i16(samples, &options)
}
```

## encode_qoa_bytes_i32

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#encode_qoa_bytes_i32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, encode_qoa_bytes_i32};

// 左詰め i32 波形を QOA バイト列へ一括エンコードする
pub fn to_qoa_i32(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let options = QoaEncodeOptions::new(48_000, 2);
    encode_qoa_bytes_i32(samples, &options)
}
```

## write_qoa_file_f32

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#write_qoa_file_f32)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, write_qoa_file_f32};

// f32 波形を QOA ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_qoa_f32(path: impl AsPath, samples: &[f32]) -> CodecResult<()> {
    let options = QoaEncodeOptions::new(48_000, 2);
    write_qoa_file_f32(path, samples, &options)
}
```

## write_qoa_file_f64

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#write_qoa_file_f64)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, write_qoa_file_f64};

// f64 波形を QOA ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_qoa_f64(path: impl AsPath, samples: &[f64]) -> CodecResult<()> {
    let options = QoaEncodeOptions::new(48_000, 2);
    write_qoa_file_f64(path, samples, &options)
}
```

## write_qoa_file_i16

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#write_qoa_file_i16)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, write_qoa_file_i16};

// i16 波形を QOA ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_qoa_i16(path: impl AsPath, samples: &[i16]) -> CodecResult<()> {
    let options = QoaEncodeOptions::new(44_100, 2);
    write_qoa_file_i16(path, samples, &options)
}
```

## write_qoa_file_i32

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#write_qoa_file_i32)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, write_qoa_file_i32};

// 左詰め i32 波形を QOA ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_qoa_i32(path: impl AsPath, samples: &[i32]) -> CodecResult<()> {
    let options = QoaEncodeOptions::new(48_000, 2);
    write_qoa_file_i32(path, samples, &options)
}
```

## encode_qoa_bytes_with_options

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#encode_qoa_bytes_with_options)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{QoaEncodeOptions, encode_qoa_bytes_with_options};

// AudioError 返却ブリッジで f32 波形を QOA バイト列へ符号化する
pub fn bridge_encode_qoa(samples: &[f32]) -> Result<Vec<u8>, AudioError> {
    let options = QoaEncodeOptions::new(48_000, 2);
    encode_qoa_bytes_with_options(samples, &options)
}
```

## write_qoa_file_with_options

[仕様を見る](../../docs/codec_qoa/QoaHelpers.md#write_qoa_file_with_options)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{QoaEncodeOptions, write_qoa_file_with_options};

// AudioError 返却ブリッジで f32 波形を QOA ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn bridge_write_qoa(path: impl AsPath, samples: &[f32]) -> Result<(), AudioError> {
    let options = QoaEncodeOptions::new(48_000, 2);
    write_qoa_file_with_options(path, samples, &options)
}
```
