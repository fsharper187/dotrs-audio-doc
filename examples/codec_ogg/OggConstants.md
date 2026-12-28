[サンプル集トップ](../index.md) > [codec_ogg](./index.md) > OggConstants ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/OggConstants.md)

# OggConstants コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES

[仕様を見る](../../docs/codec_ogg/OggConstants.md#default_ogg_max_page_payload_bytes)

```rust
use dotrs_audio_codec::DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES;

pub const fn default_payload_limit() -> usize {
    DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES
}
```

## DEFAULT_OGG_STREAM_SERIAL

[仕様を見る](../../docs/codec_ogg/OggConstants.md#default_ogg_stream_serial)

```rust
use dotrs_audio_codec::DEFAULT_OGG_STREAM_SERIAL;

pub const fn default_serial() -> u32 {
    DEFAULT_OGG_STREAM_SERIAL
}
```

## OGG_CAPTURE_PATTERN

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_capture_pattern)

```rust
use dotrs_audio_codec::OGG_CAPTURE_PATTERN;

pub fn starts_with_ogg_magic(data: &[u8]) -> bool {
    data.get(..4) == Some(OGG_CAPTURE_PATTERN.as_slice())
}
```

## OGG_GRANULE_UNKNOWN

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_granule_unknown)

```rust
use dotrs_audio_codec::OGG_GRANULE_UNKNOWN;

pub const fn is_unknown_granule(granule: i64) -> bool {
    granule == OGG_GRANULE_UNKNOWN
}
```

## OGG_MAX_PAGE_BODY_BYTES

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_max_page_body_bytes)

```rust
use dotrs_audio_codec::OGG_MAX_PAGE_BODY_BYTES;

pub const fn max_body_size() -> usize {
    OGG_MAX_PAGE_BODY_BYTES
}
```

## OGG_MAX_PAGE_BYTES

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_max_page_bytes)

```rust
use dotrs_audio_codec::OGG_MAX_PAGE_BYTES;

pub const fn max_page_size() -> usize {
    OGG_MAX_PAGE_BYTES
}
```

## OGG_MAX_SEGMENT_LEN

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_max_segment_len)

```rust
use dotrs_audio_codec::OGG_MAX_SEGMENT_LEN;

pub const fn needs_continuation_segment(segment_len: usize) -> bool {
    segment_len == OGG_MAX_SEGMENT_LEN
}
```

## OGG_MAX_SEGMENTS

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_max_segments)

```rust
use dotrs_audio_codec::OGG_MAX_SEGMENTS;

pub const fn can_fit_segments(count: usize) -> bool {
    count <= OGG_MAX_SEGMENTS
}
```

## OGG_PAGE_FIXED_HEADER_BYTES

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_page_fixed_header_bytes)

```rust
use dotrs_audio_codec::OGG_PAGE_FIXED_HEADER_BYTES;

pub fn has_fixed_header(data: &[u8]) -> bool {
    data.len() >= OGG_PAGE_FIXED_HEADER_BYTES
}
```

## OGG_STREAM_STRUCTURE_VERSION

[仕様を見る](../../docs/codec_ogg/OggConstants.md#ogg_stream_structure_version)

```rust
use dotrs_audio_codec::OGG_STREAM_STRUCTURE_VERSION;

pub const fn is_supported_version(version: u8) -> bool {
    version == OGG_STREAM_STRUCTURE_VERSION
}
```
