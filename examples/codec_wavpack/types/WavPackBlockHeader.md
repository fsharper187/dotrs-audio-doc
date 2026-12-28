[サンプル集トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackBlockHeader ｜ [仕様リファレンスへ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md)

# `WavPackBlockHeader` コード例

## parse_bytes

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#parse_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, WAVPACK_HEADER_BYTES, WavPackBlockHeader};

pub fn parse_raw_header(raw: &[u8; WAVPACK_HEADER_BYTES]) -> Option<WavPackBlockHeader> {
    let quota = CodecQuota::new();
    WavPackBlockHeader::parse_bytes(raw, &quota).ok()
}
```

## read_from

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#read_from)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackBlockHeader};

pub fn read_header_from_slice(bytes: &[u8]) -> Option<WavPackBlockHeader> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    WavPackBlockHeader::read_from(&mut reader, &quota).ok()
}
```

## to_bytes

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#to_bytes)

```rust
use dotrs_audio::codec::{WAVPACK_HEADER_BYTES, WavPackBlockHeader};

pub fn serialize_header(header: &WavPackBlockHeader) -> [u8; WAVPACK_HEADER_BYTES] {
    header.to_bytes()
}
```

## body_bytes

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#body_bytes)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn get_body_len(header: &WavPackBlockHeader) -> usize {
    header.body_bytes()
}
```

## bytes_stored

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#bytes_stored)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn get_bytes_stored(header: &WavPackBlockHeader) -> u8 {
    header.bytes_stored()
}
```

## is_mono_flag

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_mono_flag)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_mono(header: &WavPackBlockHeader) -> bool {
    header.is_mono_flag()
}
```

## is_hybrid

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_hybrid)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_hybrid(header: &WavPackBlockHeader) -> bool {
    header.is_hybrid()
}
```

## is_joint_stereo

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_joint_stereo)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_joint_stereo(header: &WavPackBlockHeader) -> bool {
    header.is_joint_stereo()
}
```

## is_hybrid_shape

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_hybrid_shape)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_hybrid_shape(header: &WavPackBlockHeader) -> bool {
    header.is_hybrid_shape()
}
```

## is_float

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_float)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_float(header: &WavPackBlockHeader) -> bool {
    header.is_float()
}
```

## is_int32_data

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_int32_data)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_int32_data(header: &WavPackBlockHeader) -> bool {
    header.is_int32_data()
}
```

## is_initial_block

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_initial_block)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_initial_block(header: &WavPackBlockHeader) -> bool {
    header.is_initial_block()
}
```

## is_final_block

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_final_block)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_final_block(header: &WavPackBlockHeader) -> bool {
    header.is_final_block()
}
```

## is_false_stereo

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#is_false_stereo)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn check_false_stereo(header: &WavPackBlockHeader) -> bool {
    header.is_false_stereo()
}
```

## shift_lsb

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#shift_lsb)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn get_shift_lsb(header: &WavPackBlockHeader) -> u8 {
    header.shift_lsb()
}
```

## max_magnitude

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#max_magnitude)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn get_max_magnitude(header: &WavPackBlockHeader) -> u8 {
    header.max_magnitude()
}
```

## sample_rate_index

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#sample_rate_index)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn get_srate_index(header: &WavPackBlockHeader) -> u8 {
    header.sample_rate_index()
}
```

## standard_sample_rate

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackBlockHeader.md#standard_sample_rate)

```rust
use dotrs_audio::codec::WavPackBlockHeader;

pub fn get_standard_srate(header: &WavPackBlockHeader) -> Option<u32> {
    header.standard_sample_rate()
}
```
