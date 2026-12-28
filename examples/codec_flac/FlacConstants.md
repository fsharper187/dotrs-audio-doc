[サンプル集トップ](../index.md) > [codec_flac](./index.md) > FlacConstants ｜ [仕様リファレンスへ戻る](../../docs/codec_flac/FlacConstants.md)

# FlacConstants コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## FLAC_DEFAULT_VENDOR_STRING

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_default_vendor_string)

```rust
use dotrs_audio_codec::FLAC_DEFAULT_VENDOR_STRING;

pub const fn default_vendor() -> &'static str {
    FLAC_DEFAULT_VENDOR_STRING
}
```

## FLAC_MAGIC

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_magic)

```rust
use dotrs_audio_codec::FLAC_MAGIC;

pub fn starts_with_flac_magic(data: &[u8]) -> bool {
    data.get(..4) == Some(FLAC_MAGIC.as_slice())
}
```

## FLAC_MAX_CHANNELS

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_max_channels)

```rust
use dotrs_audio_codec::FLAC_MAX_CHANNELS;

pub const fn is_valid_channel_count(channels: u16) -> bool {
    channels >= 1 && channels <= FLAC_MAX_CHANNELS
}
```

## FLAC_MAX_METADATA_BLOCK_BYTES

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_max_metadata_block_bytes)

```rust
use dotrs_audio_codec::FLAC_MAX_METADATA_BLOCK_BYTES;

pub const fn fits_metadata_block(byte_len: usize) -> bool {
    byte_len <= FLAC_MAX_METADATA_BLOCK_BYTES
}
```

## FLAC_MAX_SAMPLE_RATE

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_max_sample_rate)

```rust
use dotrs_audio_codec::FLAC_MAX_SAMPLE_RATE;

pub const fn is_valid_sample_rate(sample_rate: u32) -> bool {
    sample_rate >= 1 && sample_rate <= FLAC_MAX_SAMPLE_RATE
}
```

## FLAC_SEEKPOINT_BYTES

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_seekpoint_bytes)

```rust
use dotrs_audio_codec::FLAC_SEEKPOINT_BYTES;

pub const fn seektable_byte_len(point_count: usize) -> Option<usize> {
    point_count.checked_mul(FLAC_SEEKPOINT_BYTES)
}
```

## FLAC_SEEKPOINT_PLACEHOLDER

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_seekpoint_placeholder)

```rust
use dotrs_audio_codec::FLAC_SEEKPOINT_PLACEHOLDER;

pub const fn is_placeholder_sample(sample_number: u64) -> bool {
    sample_number == FLAC_SEEKPOINT_PLACEHOLDER
}
```

## FLAC_STREAMINFO_BYTES

[仕様を見る](../../docs/codec_flac/FlacConstants.md#flac_streaminfo_bytes)

```rust
use dotrs_audio_codec::FLAC_STREAMINFO_BYTES;

pub const fn empty_streaminfo_buf() -> [u8; FLAC_STREAMINFO_BYTES] {
    [0u8; FLAC_STREAMINFO_BYTES]
}
```
