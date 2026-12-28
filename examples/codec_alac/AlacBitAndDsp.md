[サンプル集トップ](../index.md) > [codec_alac](./index.md) > AlacBitAndDsp ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/AlacBitAndDsp.md)

# `AlacBitAndDsp` コード例

[仕様を見る](../../docs/codec_alac/AlacBitAndDsp.md)

## alacbitreader_new

```rust
use dotrs_audio_codec::AlacBitReader;

pub fn create_reader_len(bytes: &[u8]) -> usize {
    let reader = AlacBitReader::new(bytes);
    reader.remaining_bits()
}
```

## remaining_bits

```rust
use dotrs_audio_codec::AlacBitReader;

pub fn check_remaining(bytes: &[u8]) -> usize {
    let mut reader = AlacBitReader::new(bytes);
    let _ = reader.read_bit();
    reader.remaining_bits()
}
```

## bit_position

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn check_position(bytes: &[u8]) -> CodecResult<usize> {
    let mut reader = AlacBitReader::new(bytes);
    let _ = reader.read_bits(5)?;
    Ok(reader.bit_position())
}
```

## read_bit

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn read_first_flag(bytes: &[u8]) -> CodecResult<bool> {
    let mut reader = AlacBitReader::new(bytes);
    Ok(reader.read_bit()? == 1)
}
```

## read_bits

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn read_element_tag(bytes: &[u8]) -> CodecResult<u32> {
    let mut reader = AlacBitReader::new(bytes);
    reader.read_bits(3)
}
```

## read_signed_bits

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn read_signed_12(bytes: &[u8]) -> CodecResult<i32> {
    let mut reader = AlacBitReader::new(bytes);
    reader.read_signed_bits(12)
}
```

## align_to_byte

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn align_after_header(bytes: &[u8]) -> CodecResult<usize> {
    let mut reader = AlacBitReader::new(bytes);
    let _ = reader.read_bits(3)?;
    reader.align_to_byte()?;
    Ok(reader.bit_position())
}
```

## skip_bytes

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn skip_dse_payload(bytes: &[u8], count: usize) -> CodecResult<usize> {
    let mut reader = AlacBitReader::new(bytes);
    reader.skip_bytes(count)?;
    Ok(reader.remaining_bits())
}
```

## read_unary_ones

```rust
use dotrs_audio_codec::{AlacBitReader, CodecResult};

pub fn read_prefix_ones(bytes: &[u8]) -> CodecResult<(u32, bool)> {
    let mut reader = AlacBitReader::new(bytes);
    reader.read_unary_ones(9)
}
```

## alacbitwriter_new

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn empty_writer_bits() -> usize {
    let writer = AlacBitWriter::new();
    writer.bit_len()
}
```

## with_capacity

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn create_preallocated_writer() -> AlacBitWriter {
    AlacBitWriter::with_capacity(64)
}
```

## clear

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn reuse_writer(writer: &mut AlacBitWriter) -> usize {
    writer.write_bits(0b1010, 4);
    writer.clear();
    writer.bit_len()
}
```

## bit_len

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn count_written_bits() -> usize {
    let mut writer = AlacBitWriter::new();
    writer.write_bits(0x1F, 5);
    writer.write_bit(1);
    writer.bit_len()
}
```

## byte_len_aligned

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn count_aligned_bytes() -> usize {
    let mut writer = AlacBitWriter::new();
    writer.write_bits(0x7F, 9);
    writer.byte_len_aligned()
}
```

## write_bits

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::AlacBitWriter;

pub fn pack_header_bits() -> Vec<u8> {
    let mut writer = AlacBitWriter::new();
    writer.write_bits(1, 3);
    writer.write_bits(0, 4);
    writer.into_bytes()
}
```

## write_bit

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::AlacBitWriter;

pub fn pack_single_flag(flag: bool) -> Vec<u8> {
    let mut writer = AlacBitWriter::new();
    writer.write_bit(if flag { 1 } else { 0 });
    writer.into_bytes()
}
```

## write_signed_bits

```rust
use dotrs_audio_codec::{AlacBitReader, AlacBitWriter, CodecResult};

pub fn roundtrip_signed_16(value: i32) -> CodecResult<i32> {
    let mut writer = AlacBitWriter::new();
    writer.write_signed_bits(value, 16);
    let bytes = writer.into_bytes();
    let mut reader = AlacBitReader::new(&bytes);
    reader.read_signed_bits(16)
}
```

## align_to_byte_zero

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn pad_to_byte() -> usize {
    let mut writer = AlacBitWriter::new();
    writer.write_bits(0b111, 3);
    writer.align_to_byte_zero();
    writer.bit_len()
}
```

## into_bytes

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::AlacBitWriter;

pub fn finalize_owned() -> Vec<u8> {
    let mut writer = AlacBitWriter::with_capacity(8);
    writer.write_bits(0xAB, 8);
    writer.into_bytes()
}
```

## finish_slice

```rust
use dotrs_audio_codec::AlacBitWriter;

pub fn inspect_finished_slice(writer: &mut AlacBitWriter) -> Option<u8> {
    writer.write_bits(0xC0, 8);
    let slice = writer.finish_slice();
    slice.first().copied()
}
```

## validate_alac_config

```rust
use dotrs_audio_codec::{AlacConfig, CodecQuota, CodecResult, validate_alac_config};

pub fn verify_default_config() -> CodecResult<()> {
    let config = AlacConfig::new(48_000, 2, 24);
    let quota = CodecQuota::new();
    validate_alac_config(&config, &quota)
}
```

## sign_extend

```rust
use dotrs_audio_codec::sign_extend;

pub fn extend_12bit_negative() -> i32 {
    sign_extend(0x0F00, 12)
}
```

## mix_stereo_pair

```rust
use dotrs_audio_codec::mix_stereo_pair;

pub fn encode_stereo_sample(l: i32, r: i32) -> (i32, i32) {
    mix_stereo_pair(l, r, 2, 2)
}
```

## unmix_stereo_pair

```rust
use dotrs_audio_codec::{mix_stereo_pair, unmix_stereo_pair};

pub fn roundtrip_stereo_sample(l: i32, r: i32) -> bool {
    let (u, v) = mix_stereo_pair(l, r, 2, 1);
    unmix_stereo_pair(u, v, 2, 1) == (l, r)
}
```

## split_shifted_lsb

```rust
use dotrs_audio_codec::split_shifted_lsb;

pub fn split_24bit_samples(samples: &[i32; 2]) -> ([i32; 2], [u16; 2]) {
    let mut upper = [0i32; 2];
    let mut lower = [0u16; 2];
    split_shifted_lsb(samples, 1, &mut upper, &mut lower);
    (upper, lower)
}
```

## combine_shifted_lsb

```rust
use dotrs_audio_codec::combine_shifted_lsb;

pub fn rebuild_24bit_sample(upper: i32, lower: u16) -> i32 {
    combine_shifted_lsb(upper, lower, 1)
}
```

## standard_slot_to_pcm

```rust
use dotrs_audio_codec::standard_slot_to_pcm;

pub fn lookup_51_map() -> &'static [usize] {
    standard_slot_to_pcm(6)
}
```
