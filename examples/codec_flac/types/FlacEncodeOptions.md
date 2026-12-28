[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacEncodeOptions.md)

# FlacEncodeOptions コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#new)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn default_encode_options() -> FlacEncodeOptions {
    FlacEncodeOptions::new()
}
```

## with_sample_rate

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_sample_rate)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_sample_rate_48k() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_sample_rate(48_000)
}
```

## with_channels

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_channels)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_mono() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_channels(1)
}
```

## with_bits_per_sample

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_bits_per_sample)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_24bit() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_bits_per_sample(24)
}
```

## with_compression_level

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_compression_level)

```rust
use dotrs_audio_codec::{FlacCompressionLevel, FlacEncodeOptions};

pub const fn set_level8() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_compression_level(FlacCompressionLevel::Level8)
}
```

## with_block_size

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_block_size)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_block_size() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_block_size(2_048)
}
```

## with_max_lpc_order

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_max_lpc_order)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_lpc_order() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_max_lpc_order(12)
}
```

## with_qlp_precision

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_qlp_precision)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_qlp_precision() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_qlp_precision(12)
}
```

## with_max_partition_order

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_max_partition_order)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_partition_order() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_max_partition_order(6)
}
```

## with_stereo_mode

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_stereo_mode)

```rust
use dotrs_audio_codec::{FlacEncodeOptions, FlacStereoMode};

pub const fn set_mid_side() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_stereo_mode(FlacStereoMode::MidSide)
}
```

## with_seek_table

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_seek_table)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_seek_table() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_seek_table(16, 4_096)
}
```

## with_vorbis_comment

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_vorbis_comment)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub fn add_title_tag(title: &str) -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_vorbis_comment("TITLE", title)
}
```

## with_vendor_string

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_vendor_string)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub fn set_vendor(vendor: &str) -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_vendor_string(vendor)
}
```

## with_padding_bytes

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_padding_bytes)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn set_padding() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_padding_bytes(512)
}
```

## with_verify

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_verify)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn enable_self_verify() -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_verify(true)
}
```

## with_quota

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, FlacEncodeOptions};

pub const fn set_quota(quota: CodecQuota) -> FlacEncodeOptions {
    FlacEncodeOptions::new().with_quota(quota)
}
```

## sample_rate

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#sample_rate)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_sample_rate(opts: &FlacEncodeOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#channels)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_channels(opts: &FlacEncodeOptions) -> u16 {
    opts.channels()
}
```

## bits_per_sample

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#bits_per_sample)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_bps(opts: &FlacEncodeOptions) -> u8 {
    opts.bits_per_sample()
}
```

## compression_level

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#compression_level)

```rust
use dotrs_audio_codec::{FlacCompressionLevel, FlacEncodeOptions};

pub const fn get_level(opts: &FlacEncodeOptions) -> FlacCompressionLevel {
    opts.compression_level()
}
```

## effective_block_size

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#effective_block_size)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_effective_bs(opts: &FlacEncodeOptions) -> u16 {
    opts.effective_block_size()
}
```

## effective_max_lpc_order

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#effective_max_lpc_order)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_effective_lpc(opts: &FlacEncodeOptions) -> u8 {
    opts.effective_max_lpc_order()
}
```

## qlp_precision

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#qlp_precision)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_qlp_precision(opts: &FlacEncodeOptions) -> Option<u8> {
    opts.qlp_precision()
}
```

## effective_max_partition_order

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#effective_max_partition_order)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_effective_part_order(opts: &FlacEncodeOptions) -> u8 {
    opts.effective_max_partition_order()
}
```

## effective_stereo_mode

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#effective_stereo_mode)

```rust
use dotrs_audio_codec::{FlacEncodeOptions, FlacStereoMode};

pub const fn get_effective_stereo(opts: &FlacEncodeOptions) -> FlacStereoMode {
    opts.effective_stereo_mode()
}
```

## seek_point_capacity

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#seek_point_capacity)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_seek_capacity(opts: &FlacEncodeOptions) -> usize {
    opts.seek_point_capacity()
}
```

## seek_interval_frames

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#seek_interval_frames)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_seek_interval(opts: &FlacEncodeOptions) -> u64 {
    opts.seek_interval_frames()
}
```

## vendor_string

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#vendor_string)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub fn get_vendor(opts: &FlacEncodeOptions) -> Option<&str> {
    opts.vendor_string()
}
```

## vorbis_comments

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#vorbis_comments)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub fn count_comments(opts: &FlacEncodeOptions) -> usize {
    opts.vorbis_comments().len()
}
```

## padding_bytes

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#padding_bytes)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn get_padding(opts: &FlacEncodeOptions) -> u32 {
    opts.padding_bytes()
}
```

## verify

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#verify)

```rust
use dotrs_audio_codec::FlacEncodeOptions;

pub const fn is_verify_enabled(opts: &FlacEncodeOptions) -> bool {
    opts.verify()
}
```

## quota

[仕様を見る](../../../docs/codec_flac/types/FlacEncodeOptions.md#quota)

```rust
use dotrs_audio_codec::{CodecQuota, FlacEncodeOptions};

pub const fn get_quota(opts: &FlacEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
