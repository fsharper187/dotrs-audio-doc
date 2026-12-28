[サンプル集トップ](../index.md) > [codec_ogg](./index.md) > OggCrc32 ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/OggCrc32.md)

# OggCrc32 コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## OGG_CRC32_POLY

[仕様を見る](../../docs/codec_ogg/OggCrc32.md#ogg_crc32_poly)

```rust
use dotrs_audio_codec::OGG_CRC32_POLY;

pub const fn ogg_polynomial() -> u32 {
    OGG_CRC32_POLY
}
```

## OGG_CRC32_TABLE

[仕様を見る](../../docs/codec_ogg/OggCrc32.md#ogg_crc32_table)

```rust
use dotrs_audio_codec::OGG_CRC32_TABLE;

pub fn lookup_crc_entry(index: u8) -> u32 {
    OGG_CRC32_TABLE.get(usize::from(index)).copied().unwrap_or(0)
}
```

## ogg_crc32_byte

[仕様を見る](../../docs/codec_ogg/OggCrc32.md#ogg_crc32_byte)

```rust
use dotrs_audio_codec::ogg_crc32_byte;

pub fn feed_single_byte(crc: u32, byte: u8) -> u32 {
    ogg_crc32_byte(crc, byte)
}
```

## ogg_crc32_update

[仕様を見る](../../docs/codec_ogg/OggCrc32.md#ogg_crc32_update)

```rust
use dotrs_audio_codec::ogg_crc32_update;

pub fn crc_two_chunks(first: &[u8], second: &[u8]) -> u32 {
    let mid = ogg_crc32_update(0, first);
    ogg_crc32_update(mid, second)
}
```

## ogg_crc32

[仕様を見る](../../docs/codec_ogg/OggCrc32.md#ogg_crc32)

```rust
use dotrs_audio_codec::ogg_crc32;

pub fn crc_of_slice(data: &[u8]) -> u32 {
    ogg_crc32(data)
}
```

## compute_ogg_page_crc

[仕様を見る](../../docs/codec_ogg/OggCrc32.md#compute_ogg_page_crc)

```rust
use dotrs_audio_codec::{OGG_PAGE_FIXED_HEADER_BYTES, compute_ogg_page_crc};

pub fn calc_page_checksum(
    fixed_header: &[u8; OGG_PAGE_FIXED_HEADER_BYTES],
    segments: &[u8],
    body: &[u8],
) -> u32 {
    compute_ogg_page_crc(fixed_header, segments, body)
}
```
