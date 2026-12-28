[サンプル集トップ](../index.md) > [codec_alac](./index.md) > CafHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/CafHelpers.md)

# `CafHelpers` コード例

[仕様を見る](../../docs/codec_alac/CafHelpers.md)

## encode_caf_varint_u64

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::encode_caf_varint_u64;

pub fn encode_packet_size(size: u64) -> Vec<u8> {
    let mut out = Vec::new();
    encode_caf_varint_u64(size, &mut out);
    out
}
```

## read_caf_varint_u64

```rust
use dotrs_audio_codec::{CodecResult, read_caf_varint_u64};

pub fn decode_packet_size(encoded: &[u8]) -> CodecResult<(u64, usize)> {
    let mut pos = 0usize;
    let value = read_caf_varint_u64(encoded, &mut pos)?;
    Ok((value, pos))
}
```

## parse_caf_pakt

```rust
use dotrs_audio_codec::{
    CafAudioDescription, CafPacketTable, CodecQuota, CodecResult, parse_caf_pakt,
};

pub fn read_pakt_table(
    body: &[u8],
    desc: &CafAudioDescription,
) -> CodecResult<CafPacketTable> {
    let quota = CodecQuota::new();
    parse_caf_pakt(body, desc, &quota)
}
```

## parse_caf_container

```rust
use dotrs_audio_codec::{
    CodecQuota, CodecResult, ParsedCafContainer, SliceReader, parse_caf_container,
};

pub fn inspect_caf_bytes(bytes: &[u8]) -> CodecResult<ParsedCafContainer> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    parse_caf_container(&mut reader, &quota)
}
```

## decode_caf_bytes_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_caf_bytes_f32};

pub fn decode_all_f32(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_caf_bytes_f32(bytes, &quota)
}
```

## decode_caf_bytes_i16

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_caf_bytes_i16};

pub fn decode_all_i16(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i16>)> {
    let quota = CodecQuota::new();
    decode_caf_bytes_i16(bytes, &quota)
}
```

## decode_caf_bytes_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_caf_bytes_i32};

pub fn decode_all_i32_left(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_caf_bytes_i32(bytes, &quota)
}
```

## decode_caf_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_caf_i32};

pub fn decode_all_raw_i32(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_caf_i32(bytes, &quota)
}
```

## encode_caf_bytes_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CafEncodeOptions, CodecResult, encode_caf_bytes_f32};

pub fn encode_all_f32(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    encode_caf_bytes_f32(samples, &opts)
}
```

## encode_caf_bytes_i16

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CafEncodeOptions, CodecResult, encode_caf_bytes_i16};

pub fn encode_all_i16(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2);
    encode_caf_bytes_i16(samples, &opts)
}
```

## encode_caf_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CafEncodeOptions, CodecResult, encode_caf_i32};

pub fn encode_all_raw_i32(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    encode_caf_i32(samples, &opts)
}
```

## decode_caf_file_f32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn load_caf_f32(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<f32>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_caf_file_f32(path, &quota)
}
```

## decode_caf_file_i32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn load_caf_raw_i32(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<i32>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_caf_file_i32(path, &quota)
}
```

## write_caf_file_f32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn save_caf_f32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::CafEncodeOptions::new(48_000, 2);
    dotrs_audio_codec::write_caf_file_f32(path, samples, &opts)
}
```

## write_caf_file_i32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn save_caf_raw_i32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[i32],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    dotrs_audio_codec::write_caf_file_i32(path, samples, &opts)
}
```

## decode_caf_bytes

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_caf_bytes};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_decode_caf(bytes: &[u8]) -> Result<(AudioStreamInfo, Vec<f32>), AudioError> {
    let quota = AudioQuota::new();
    decode_caf_bytes(bytes, &quota)
}
```

## decode_caf_bytes_to_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_caf_bytes_to_f32};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_decode_caf_f32(bytes: &[u8]) -> Result<(AudioStreamInfo, Vec<f32>), AudioError> {
    let quota = AudioQuota::new();
    decode_caf_bytes_to_f32(bytes, &quota)
}
```

## decode_caf_bytes_to_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_caf_bytes_to_i32};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_decode_caf_i32(bytes: &[u8]) -> Result<(AudioStreamInfo, Vec<i32>), AudioError> {
    let quota = AudioQuota::new();
    decode_caf_bytes_to_i32(bytes, &quota)
}
```

## encode_caf_bytes

```rust
use dotrs_audio::codec::{decode_caf_bytes, encode_caf_bytes};
use dotrs_audio::AudioQuota;

pub fn roundtrip_caf_stereo(samples: &[f32]) -> bool {
    let quota = AudioQuota::new();
    let encoded = match encode_caf_bytes(samples, 48_000, 2, &quota) {
        Ok(bytes) => bytes,
        Err(_) => return false,
    };
    let Ok((info, decoded)) = decode_caf_bytes(&encoded, &quota) else {
        return false;
    };
    info.sample_rate == 48_000 && info.channels == 2 && !decoded.is_empty()
}
```

## encode_caf_bytes_with_options

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{CafEncodeOptions, encode_caf_bytes_with_options};

pub fn facade_encode_caf_24bit(samples: &[f32]) -> Result<Vec<u8>, AudioError> {
    let opts = CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    encode_caf_bytes_with_options(samples, &opts)
}
```

## encode_caf_i32_with_options

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{CafEncodeOptions, encode_caf_i32_with_options};

pub fn facade_encode_caf_i32_24bit(samples: &[i32]) -> Result<Vec<u8>, AudioError> {
    let opts = CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    encode_caf_i32_with_options(samples, &opts)
}
```

## decode_caf_file

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_load_caf(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::decode_caf_file(path, &quota)
}
```

## decode_caf_file_to_f32

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_load_caf_f32(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::decode_caf_file_to_f32(path, &quota)
}
```

## decode_caf_file_to_i32

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_load_caf_i32(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<i32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::decode_caf_file_to_i32(path, &quota)
}
```

## encode_caf_file

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_save_caf(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::encode_caf_file(path, samples, 48_000, 2, &quota)
}
```

## write_caf_file_with_options

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_save_caf_with_opts(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    let opts = dotrs_audio::codec::CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    dotrs_audio::codec::write_caf_file_with_options(path, samples, &opts)
}
```

## write_caf_i32_file_with_options

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_save_caf_i32_with_opts(
    path: impl dotrs::System::IO::AsPath,
    samples: &[i32],
) -> Result<(), dotrs_audio::AudioError> {
    let opts = dotrs_audio::codec::CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24);
    dotrs_audio::codec::write_caf_i32_file_with_options(path, samples, &opts)
}
```
