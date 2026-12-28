[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisBitIo ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisBitIo.md)

# VorbisBitIo コード例

## vorbisbitreader_new

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_new)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn create_reader(bytes: &[u8]) -> usize {
    let br = VorbisBitReader::new(bytes);
    br.total_bits()
}
```

## vorbisbitreader_total_bits

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_total_bits)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn packet_bits(bytes: &[u8]) -> usize {
    VorbisBitReader::new(bytes).total_bits()
}
```

## vorbisbitreader_bits_read

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_bits_read)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn consumed_bits(bytes: &[u8]) -> usize {
    let mut br = VorbisBitReader::new(bytes);
    let _ = br.read_bits(5);
    br.bits_read()
}
```

## vorbisbitreader_remaining_bits

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_remaining_bits)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn left_bits(bytes: &[u8]) -> usize {
    let mut br = VorbisBitReader::new(bytes);
    let _ = br.read_bits(3);
    br.remaining_bits()
}
```

## vorbisbitreader_is_eof

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_is_eof)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn check_eof() -> bool {
    let br = VorbisBitReader::new(&[]);
    br.is_eof()
}
```

## vorbisbitreader_read_bit

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bit)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn first_bit(bytes: &[u8]) -> Option<u8> {
    let mut br = VorbisBitReader::new(bytes);
    br.read_bit()
}
```

## vorbisbitreader_read_bool

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bool)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn first_flag(bytes: &[u8]) -> Option<bool> {
    let mut br = VorbisBitReader::new(bytes);
    br.read_bool()
}
```

## vorbisbitreader_read_bits

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bits)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn read_n_bits(bytes: &[u8]) -> Option<u32> {
    let mut br = VorbisBitReader::new(bytes);
    br.read_bits(12)
}
```

## vorbisbitreader_read_bits_u64

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bits_u64)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn read_wide(bytes: &[u8]) -> Option<u64> {
    let mut br = VorbisBitReader::new(bytes);
    br.read_bits_u64(40)
}
```

## vorbisbitreader_remaining_bytes

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitreader_remaining_bytes)

```rust
use dotrs_audio::codec::VorbisBitReader;

pub fn left_bytes(bytes: &[u8]) -> usize {
    let mut br = VorbisBitReader::new(bytes);
    let _ = br.read_bits(8);
    br.remaining_bytes()
}
```

## vorbisbitwriter_new

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_new)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn empty_writer() -> Vec<u8> {
    let bw = VorbisBitWriter::new();
    bw.into_bytes()
}
```

## vorbisbitwriter_with_capacity

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_with_capacity)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn preallocated_writer() -> Vec<u8> {
    let mut bw = VorbisBitWriter::with_capacity(32);
    bw.write_bits(0x55, 8);
    bw.into_bytes()
}
```

## vorbisbitwriter_clear

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_clear)

```rust
use dotrs_audio::codec::VorbisBitWriter;

pub fn reuse_writer() -> usize {
    let mut bw = VorbisBitWriter::new();
    bw.write_bits(0x0F, 4);
    bw.clear();
    bw.bits_written()
}
```

## vorbisbitwriter_bits_written

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_bits_written)

```rust
use dotrs_audio::codec::VorbisBitWriter;

pub fn written_bit_count() -> usize {
    let mut bw = VorbisBitWriter::new();
    bw.write_bits(0x13, 5);
    bw.bits_written()
}
```

## vorbisbitwriter_byte_len

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_byte_len)

```rust
use dotrs_audio::codec::VorbisBitWriter;

pub fn padded_byte_len() -> usize {
    let mut bw = VorbisBitWriter::new();
    bw.write_bits(0x1F, 5);
    bw.byte_len()
}
```

## vorbisbitwriter_write_bit

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bit)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn put_one_bit() -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    bw.write_bit(1);
    bw.into_bytes()
}
```

## vorbisbitwriter_write_bool

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bool)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn put_flag(flag: bool) -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    bw.write_bool(flag);
    bw.into_bytes()
}
```

## vorbisbitwriter_write_bits

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bits)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn put_u32_bits() -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    bw.write_bits(0x0ABC, 12);
    bw.into_bytes()
}
```

## vorbisbitwriter_write_bits_u64

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bits_u64)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn put_u64_bits() -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    bw.write_bits_u64(0x12_3456_789A, 40);
    bw.into_bytes()
}
```

## vorbisbitwriter_write_huffman_msb

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_huffman_msb)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn put_huffman() -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    bw.write_huffman_msb(0b1011, 4);
    bw.into_bytes()
}
```

## vorbisbitwriter_finish_into

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_finish_into)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn flush_into_buf() -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    let mut out = Vec::new();
    bw.write_bits(0x2A, 6);
    bw.finish_into(&mut out);
    out
}
```

## vorbisbitwriter_into_bytes

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_into_bytes)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisBitWriter;

pub fn finalize_bytes() -> Vec<u8> {
    let mut bw = VorbisBitWriter::new();
    bw.write_bits(0x15, 5);
    bw.into_bytes()
}
```

## vorbis_float32_pack

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbis_float32_pack)

```rust
use dotrs_audio::codec::vorbis_float32_pack;

pub fn pack_value(v: f32) -> u32 {
    vorbis_float32_pack(v)
}
```

## vorbis_float32_unpack

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbis_float32_unpack)

```rust
use dotrs_audio::codec::{vorbis_float32_pack, vorbis_float32_unpack};

pub fn roundtrip_float(v: f32) -> f32 {
    vorbis_float32_unpack(vorbis_float32_pack(v))
}
```

## vorbis_ilog

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbis_ilog)

```rust
use dotrs_audio::codec::vorbis_ilog;

pub fn ilog_signed(x: i64) -> u8 {
    vorbis_ilog(x)
}
```

## vorbis_ilog_u32

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#vorbis_ilog_u32)

```rust
use dotrs_audio::codec::vorbis_ilog_u32;

pub fn ilog_unsigned(x: u32) -> u8 {
    vorbis_ilog_u32(x)
}
```

## lookup1_values

[仕様を見る](../../docs/codec_vorbis/VorbisBitIo.md#lookup1_values)

```rust
use dotrs_audio::codec::lookup1_values;

pub fn lattice_axis_len() -> u32 {
    lookup1_values(289, 2)
}
```
