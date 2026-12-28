[サンプル集トップ](../index.md) > [codec_alac](./index.md) > M4aHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/M4aHelpers.md)

# `M4aHelpers` コード例

[仕様を見る](../../docs/codec_alac/M4aHelpers.md)

## read_box_header

```rust
use dotrs_audio_codec::{BmffBoxHeader, CodecResult, SliceReader, read_box_header};

pub fn peek_first_box(bytes: &[u8]) -> CodecResult<Option<BmffBoxHeader>> {
    let mut reader = SliceReader::new(bytes);
    read_box_header(&mut reader, bytes.len() as u64)
}
```

## parse_moov_audio_tracks

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecQuota, CodecResult, ParsedAudioTrack, parse_moov_audio_tracks};

pub fn inspect_moov(moov_body: &[u8]) -> CodecResult<Vec<ParsedAudioTrack>> {
    let quota = CodecQuota::new();
    parse_moov_audio_tracks(moov_body, &quota)
}
```

## probe_m4a_tracks_core

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aTrackInfo, SliceReader, probe_m4a_tracks_core};

pub fn list_tracks_core(bytes: &[u8]) -> CodecResult<Vec<M4aTrackInfo>> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    probe_m4a_tracks_core(&mut reader, &quota)
}
```

## probe_m4a_tracks

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aTrackInfo, SliceReader, probe_m4a_tracks};

pub fn list_tracks_stream(bytes: &[u8]) -> CodecResult<Vec<M4aTrackInfo>> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    probe_m4a_tracks(&mut reader, &quota)
}
```

## probe_m4a_tracks_from_bytes

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecQuota, CodecResult, M4aTrackInfo, probe_m4a_tracks_from_bytes};

pub fn list_tracks_bytes(bytes: &[u8]) -> CodecResult<Vec<M4aTrackInfo>> {
    let quota = CodecQuota::new();
    probe_m4a_tracks_from_bytes(bytes, &quota)
}
```

## probe_m4a_tracks_from_file

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn list_tracks_file(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<alloc::vec::Vec<dotrs_audio_codec::M4aTrackInfo>> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::probe_m4a_tracks_from_file(path, &quota)
}
```

## decode_m4a_bytes_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_m4a_bytes_f32};

pub fn decode_m4a_all_f32(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_m4a_bytes_f32(bytes, &quota)
}
```

## decode_m4a_bytes_i16

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_m4a_bytes_i16};

pub fn decode_m4a_all_i16(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i16>)> {
    let quota = CodecQuota::new();
    decode_m4a_bytes_i16(bytes, &quota)
}
```

## decode_m4a_bytes_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_m4a_bytes_i32};

pub fn decode_m4a_all_i32_left(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_m4a_bytes_i32(bytes, &quota)
}
```

## decode_m4a_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_m4a_i32};

pub fn decode_m4a_all_raw_i32(bytes: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    let quota = CodecQuota::new();
    decode_m4a_i32(bytes, &quota)
}
```

## encode_m4a_bytes_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, M4aEncodeOptions, encode_m4a_bytes_f32};

pub fn encode_m4a_all_f32(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    encode_m4a_bytes_f32(samples, &opts)
}
```

## encode_m4a_bytes_i16

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, M4aEncodeOptions, encode_m4a_bytes_i16};

pub fn encode_m4a_all_i16(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2);
    encode_m4a_bytes_i16(samples, &opts)
}
```

## encode_m4a_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, M4aEncodeOptions, encode_m4a_i32};

pub fn encode_m4a_all_raw_i32(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let opts = M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    encode_m4a_i32(samples, &opts)
}
```

## decode_m4a_file_f32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn load_m4a_f32(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<f32>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_m4a_file_f32(path, &quota)
}
```

## decode_m4a_file_i32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn load_m4a_raw_i32(
    path: impl dotrs::System::IO::AsPath,
) -> dotrs_audio_codec::CodecResult<(dotrs_audio_codec::AudioStreamInfo, alloc::vec::Vec<i32>)> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::decode_m4a_file_i32(path, &quota)
}
```

## write_m4a_file_f32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn save_m4a_f32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::M4aEncodeOptions::new(48_000, 2);
    dotrs_audio_codec::write_m4a_file_f32(path, samples, &opts)
}
```

## write_m4a_file_i32

```rust
#[cfg(all(feature = "alac", feature = "fs"))]
pub fn save_m4a_raw_i32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[i32],
) -> dotrs_audio_codec::CodecResult<()> {
    let opts = dotrs_audio_codec::M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    dotrs_audio_codec::write_m4a_file_i32(path, samples, &opts)
}
```

## probe_m4a_bytes_with_quota

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{M4aTrackInfo, probe_m4a_bytes_with_quota};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_probe_m4a(bytes: &[u8]) -> Result<Vec<M4aTrackInfo>, AudioError> {
    let quota = AudioQuota::new();
    probe_m4a_bytes_with_quota(bytes, &quota)
}
```

## decode_m4a_bytes

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_m4a_bytes};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_decode_m4a(bytes: &[u8]) -> Result<(AudioStreamInfo, Vec<f32>), AudioError> {
    let quota = AudioQuota::new();
    decode_m4a_bytes(bytes, &quota)
}
```

## decode_m4a_bytes_to_f32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_m4a_bytes_to_f32};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_decode_m4a_f32(bytes: &[u8]) -> Result<(AudioStreamInfo, Vec<f32>), AudioError> {
    let quota = AudioQuota::new();
    decode_m4a_bytes_to_f32(bytes, &quota)
}
```

## decode_m4a_bytes_to_i32

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_m4a_bytes_to_i32};
use dotrs_audio::{AudioError, AudioQuota};

pub fn facade_decode_m4a_i32(bytes: &[u8]) -> Result<(AudioStreamInfo, Vec<i32>), AudioError> {
    let quota = AudioQuota::new();
    decode_m4a_bytes_to_i32(bytes, &quota)
}
```

## encode_m4a_bytes

```rust
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{decode_m4a_bytes, encode_m4a_bytes};

pub fn roundtrip_m4a_stereo(samples: &[f32]) -> bool {
    let quota = AudioQuota::new();
    let encoded = match encode_m4a_bytes(samples, 48_000, 2, &quota) {
        Ok(bytes) => bytes,
        Err(_) => return false,
    };
    let Ok((info, decoded)) = decode_m4a_bytes(&encoded, &quota) else {
        return false;
    };
    info.sample_rate == 48_000 && info.channels == 2 && !decoded.is_empty()
}
```

## encode_m4a_bytes_with_options

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{M4aEncodeOptions, encode_m4a_bytes_with_options};

pub fn facade_encode_m4a_24bit(samples: &[f32]) -> Result<Vec<u8>, AudioError> {
    let opts = M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    encode_m4a_bytes_with_options(samples, &opts)
}
```

## encode_m4a_i32_with_options

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{M4aEncodeOptions, encode_m4a_i32_with_options};

pub fn facade_encode_m4a_i32_24bit(samples: &[i32]) -> Result<Vec<u8>, AudioError> {
    let opts = M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    encode_m4a_i32_with_options(samples, &opts)
}
```

## probe_m4a_file_with_quota

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_probe_m4a_file(
    path: impl dotrs::System::IO::AsPath,
) -> Result<alloc::vec::Vec<dotrs_audio::codec::M4aTrackInfo>, dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::probe_m4a_file_with_quota(path, &quota)
}
```

## decode_m4a_file

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_load_m4a(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::decode_m4a_file(path, &quota)
}
```

## decode_m4a_file_to_f32

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_load_m4a_f32(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::decode_m4a_file_to_f32(path, &quota)
}
```

## decode_m4a_file_to_i32

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_load_m4a_i32(
    path: impl dotrs::System::IO::AsPath,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<i32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::decode_m4a_file_to_i32(path, &quota)
}
```

## encode_m4a_file

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_save_m4a(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::encode_m4a_file(path, samples, 48_000, 2, &quota)
}
```

## write_m4a_file_with_options

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_save_m4a_with_opts(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    let opts = dotrs_audio::codec::M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    dotrs_audio::codec::write_m4a_file_with_options(path, samples, &opts)
}
```

## write_m4a_i32_file_with_options

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn facade_save_m4a_i32_with_opts(
    path: impl dotrs::System::IO::AsPath,
    samples: &[i32],
) -> Result<(), dotrs_audio::AudioError> {
    let opts = dotrs_audio::codec::M4aEncodeOptions::new(48_000, 2).with_bit_depth(24);
    dotrs_audio::codec::write_m4a_i32_file_with_options(path, samples, &opts)
}
```
