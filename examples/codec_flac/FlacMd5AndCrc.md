[サンプル集トップ](../index.md) > [codec_flac](./index.md) > FlacMd5AndCrc ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/FlacMd5AndCrc.md)

# FlacMd5AndCrc コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#new)

```rust
use dotrs_audio_codec::FlacMd5;

pub const fn init_md5() -> FlacMd5 {
    FlacMd5::new()
}
```

## reset

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#reset)

```rust
use dotrs_audio_codec::FlacMd5;

pub fn reuse_md5(first: &[u8], second: &[u8]) -> ([u8; 16], [u8; 16]) {
    let mut md5 = FlacMd5::new();
    md5.update(first);
    let d1 = md5.finalize();
    md5.reset();
    md5.update(second);
    let d2 = md5.finalize();
    (d1, d2)
}
```

## update

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#update)

```rust
use dotrs_audio_codec::FlacMd5;

pub fn hash_chunks(chunks: &[&[u8]]) -> [u8; 16] {
    let mut md5 = FlacMd5::new();
    for chunk in chunks {
        md5.update(chunk);
    }
    md5.finalize()
}
```

## update_samples_i32

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#update_samples_i32)

```rust
use dotrs_audio_codec::FlacMd5;

pub fn hash_raw_24bit_samples(samples: &[i32]) -> [u8; 16] {
    let mut md5 = FlacMd5::new();
    md5.update_samples_i32(samples, 24);
    md5.finalize()
}
```

## finalize

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#finalize)

```rust
use dotrs_audio_codec::FlacMd5;

pub fn non_destructive_digest(part_a: &[u8], part_b: &[u8]) -> ([u8; 16], [u8; 16]) {
    let mut md5 = FlacMd5::new();
    md5.update(part_a);
    let mid = md5.finalize();
    md5.update(part_b);
    let total = md5.finalize();
    (mid, total)
}
```

## hash

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#hash)

```rust
use dotrs_audio_codec::FlacMd5;

pub fn oneshot_md5(data: &[u8]) -> [u8; 16] {
    FlacMd5::hash(data)
}
```

## flac_crc8_byte

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#flac_crc8_byte)

```rust
use dotrs_audio_codec::flac_crc8_byte;

pub fn fold_crc8(bytes: &[u8]) -> u8 {
    let mut crc = 0u8;
    for &b in bytes {
        crc = flac_crc8_byte(crc, b);
    }
    crc
}
```

## flac_crc8

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#flac_crc8)

```rust
use dotrs_audio_codec::flac_crc8;

pub fn header_crc8(header_without_crc: &[u8]) -> u8 {
    flac_crc8(header_without_crc)
}
```

## flac_crc16_byte

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#flac_crc16_byte)

```rust
use dotrs_audio_codec::flac_crc16_byte;

pub fn fold_crc16(bytes: &[u8]) -> u16 {
    let mut crc = 0u16;
    for &b in bytes {
        crc = flac_crc16_byte(crc, b);
    }
    crc
}
```

## flac_crc16

[仕様を見る](../../docs/codec_flac/FlacMd5AndCrc.md#flac_crc16)

```rust
use dotrs_audio_codec::flac_crc16;

pub fn frame_crc16(frame_bytes: &[u8]) -> u16 {
    flac_crc16(frame_bytes)
}
```
