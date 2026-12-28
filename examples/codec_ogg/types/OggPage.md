[サンプル集トップ](../../index.md) > [codec_ogg](../index.md) > OggPage ｜ [仕様リファレンスへ戻る](../../../docs/codec_ogg/types/OggPage.md)

# OggPage コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## compute_crc

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#compute_crc)

```rust
use dotrs_audio_codec::OggPage;

pub fn page_crc(page: &OggPage) -> u32 {
    page.compute_crc()
}
```

## verify_crc

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#verify_crc)

```rust
use dotrs_audio_codec::OggPage;

pub fn is_page_crc_valid(page: &OggPage) -> bool {
    page.verify_crc()
}
```

## encode_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#encode_bytes)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{
    CodecError, CodecErrorKind, CodecResult, OggPage, OggPageFlags, OggPageHeader,
};

pub fn encode_single_bos_page(serial: u32, payload: &[u8]) -> CodecResult<Vec<u8>> {
    let seg_len = u8::try_from(payload.len())
        .map_err(|_| CodecError::from_kind(CodecErrorKind::InvalidParameter))?;
    let segments = [seg_len];
    let header = OggPageHeader::create(
        OggPageFlags::BOS.union(OggPageFlags::EOS),
        0,
        serial,
        0,
        &segments,
    )?;
    let page = OggPage {
        offset: 0,
        header,
        body: payload.to_vec(),
    };
    Ok(page.encode_bytes())
}
```

## create

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#create)

```rust
use dotrs_audio_codec::{CodecResult, OggPageFlags, OggPageHeader};

pub fn create_bos_header(serial: u32, seg_len: u8) -> CodecResult<OggPageHeader> {
    let segments = [seg_len];
    OggPageHeader::create(OggPageFlags::BOS, 0, serial, 0, &segments)
}
```

## granule_position_raw

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#granule_position_raw)

```rust
use dotrs_audio_codec::OggPageHeader;

pub const fn raw_granule(header: &OggPageHeader) -> u64 {
    header.granule_position_raw()
}
```

## has_known_granule

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#has_known_granule)

```rust
use dotrs_audio_codec::OggPageHeader;

pub const fn known_granule(header: &OggPageHeader) -> bool {
    header.has_known_granule()
}
```

## segments

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#segments)

```rust
use dotrs_audio_codec::OggPageHeader;

pub fn segment_count(header: &OggPageHeader) -> usize {
    header.segments().len()
}
```

## body_byte_len

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#body_byte_len)

```rust
use dotrs_audio_codec::OggPageHeader;

pub fn body_length(header: &OggPageHeader) -> usize {
    header.body_byte_len()
}
```

## header_byte_len

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#header_byte_len)

```rust
use dotrs_audio_codec::OggPageHeader;

pub const fn header_length(header: &OggPageHeader) -> usize {
    header.header_byte_len()
}
```

## total_page_byte_len

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#total_page_byte_len)

```rust
use dotrs_audio_codec::OggPageHeader;

pub fn page_length(header: &OggPageHeader) -> usize {
    header.total_page_byte_len()
}
```

## encode_fixed_header

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#encode_fixed_header)

```rust
use dotrs_audio_codec::{OGG_PAGE_FIXED_HEADER_BYTES, OggPageHeader};

pub fn serialize_fixed_header(header: &OggPageHeader) -> [u8; OGG_PAGE_FIXED_HEADER_BYTES] {
    header.encode_fixed_header()
}
```

## parse_fixed_header

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#parse_fixed_header)

```rust
use dotrs_audio_codec::{CodecResult, OGG_PAGE_FIXED_HEADER_BYTES, OggPageHeader};

pub fn decode_fixed_header(
    raw: &[u8; OGG_PAGE_FIXED_HEADER_BYTES],
) -> CodecResult<OggPageHeader> {
    OggPageHeader::parse_fixed_header(raw, true)
}
```

## from_bits_retain

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#from_bits_retain)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn retain_raw_flags(bits: u8) -> OggPageFlags {
    OggPageFlags::from_bits_retain(bits)
}
```

## from_bits_strict

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#from_bits_strict)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn strict_flags(bits: u8) -> Option<OggPageFlags> {
    OggPageFlags::from_bits_strict(bits)
}
```

## bits

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#bits)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn raw_flag_bits(flags: OggPageFlags) -> u8 {
    flags.bits()
}
```

## is_continued

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#is_continued)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn check_continued(flags: OggPageFlags) -> bool {
    flags.is_continued()
}
```

## is_bos

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#is_bos)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn check_bos(flags: OggPageFlags) -> bool {
    flags.is_bos()
}
```

## is_eos

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#is_eos)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn check_eos(flags: OggPageFlags) -> bool {
    flags.is_eos()
}
```

## has_reserved_bits

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#has_reserved_bits)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn check_reserved(flags: OggPageFlags) -> bool {
    flags.has_reserved_bits()
}
```

## union

[仕様を見る](../../../docs/codec_ogg/types/OggPage.md#union)

```rust
use dotrs_audio_codec::OggPageFlags;

pub const fn bos_and_eos() -> OggPageFlags {
    OggPageFlags::BOS.union(OggPageFlags::EOS)
}
```
