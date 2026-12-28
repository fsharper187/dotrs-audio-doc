[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3BitIo ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3BitIo.md)

# Mp3BitIo コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## mp3bitreader_new

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_new)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn create_reader(buf: &[u8]) -> Mp3BitReader<'_> {
    Mp3BitReader::new(buf)
}
```

## mp3bitreader_bit_pos

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_bit_pos)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn current_position(buf: &[u8]) -> usize {
    let reader = Mp3BitReader::new(buf);
    reader.bit_pos()
}
```

## mp3bitreader_total_bits

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_total_bits)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn buffer_total_bits(buf: &[u8]) -> usize {
    let reader = Mp3BitReader::new(buf);
    reader.total_bits()
}
```

## mp3bitreader_remaining_bits

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_remaining_bits)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn remaining(buf: &[u8]) -> usize {
    let mut reader = Mp3BitReader::new(buf);
    let _ = reader.read_bits(4);
    reader.remaining_bits()
}
```

## mp3bitreader_remaining_bits_to

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_remaining_bits_to)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn remaining_in_region(buf: &[u8], end_bit: usize) -> usize {
    let reader = Mp3BitReader::new(buf);
    reader.remaining_bits_to(end_bit)
}
```

## mp3bitreader_seek_bit

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_seek_bit)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn jump_to_bit(buf: &[u8], target_bit: usize) -> usize {
    let mut reader = Mp3BitReader::new(buf);
    reader.seek_bit(target_bit);
    reader.bit_pos()
}
```

## mp3bitreader_advance_bits

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_advance_bits)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn skip_bits(buf: &[u8], count: usize) -> usize {
    let mut reader = Mp3BitReader::new(buf);
    reader.advance_bits(count);
    reader.bit_pos()
}
```

## mp3bitreader_read_bit

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bit)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn read_single_bit(buf: &[u8]) -> Option<u32> {
    let mut reader = Mp3BitReader::new(buf);
    reader.read_bit()
}
```

## mp3bitreader_read_bits

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bits)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn read_byte_and_nibble(buf: &[u8]) -> Option<(u32, u32)> {
    let mut reader = Mp3BitReader::new(buf);
    let hi = reader.read_bits(8)?;
    let lo = reader.read_bits(4)?;
    Some((hi, lo))
}
```

## mp3bitreader_peek_bits_zero_padded

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_peek_bits_zero_padded)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn peek_with_boundary(buf: &[u8], end_bit: usize) -> u32 {
    let reader = Mp3BitReader::new(buf);
    reader.peek_bits_zero_padded(6, end_bit)
}
```

## mp3bitreader_read_bits_clamped

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bits_clamped)

```rust
use dotrs_audio_codec::Mp3BitReader;

fn read_clamped(buf: &[u8], end_bit: usize) -> (u32, usize) {
    let mut reader = Mp3BitReader::new(buf);
    let value = reader.read_bits_clamped(5, end_bit);
    (value, reader.bit_pos())
}
```

## mp3bitreservoir_new

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_new)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn create_reservoir() -> Mp3BitReservoir {
    Mp3BitReservoir::new()
}
```

## mp3bitreservoir_clear

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_clear)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn clear_reservoir(reservoir: &mut Mp3BitReservoir) {
    reservoir.clear();
}
```

## mp3bitreservoir_len

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_len)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn reservoir_len(reservoir: &Mp3BitReservoir) -> usize {
    reservoir.len()
}
```

## mp3bitreservoir_is_empty

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_is_empty)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn reservoir_empty(reservoir: &Mp3BitReservoir) -> bool {
    reservoir.is_empty()
}
```

## mp3bitreservoir_as_slice

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_as_slice)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn reservoir_first_byte(reservoir: &Mp3BitReservoir) -> Option<u8> {
    reservoir.as_slice().first().copied()
}
```

## mp3bitreservoir_push_main_data

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_push_main_data)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn preload_main_data(main_data: &[u8]) -> usize {
    let mut reservoir = Mp3BitReservoir::new();
    reservoir.push_main_data(main_data);
    reservoir.len()
}
```

## mp3bitreservoir_prepare_frame

[仕様を見る](../../docs/codec_mp3/Mp3BitIo.md#mp3bitreservoir_prepare_frame)

```rust
use dotrs_audio_codec::Mp3BitReservoir;

fn prepare_frame_window(
    reservoir: &mut Mp3BitReservoir,
    main_data_begin: usize,
    main_data: &[u8],
) -> Option<usize> {
    let (_slice, start_offset) = reservoir.prepare_frame(main_data_begin, main_data)?;
    Some(start_offset)
}
```
