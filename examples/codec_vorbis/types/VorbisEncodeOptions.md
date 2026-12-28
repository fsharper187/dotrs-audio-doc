[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md)

# VorbisEncodeOptions コード例

## vorbisblockmode_resolve

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#vorbisblockmode_resolve)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBlockMode};

pub fn resolve_modes() -> CodecResult<(u16, u16, bool)> {
    VorbisBlockMode::Auto.resolve()
}
```

## new

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#new)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn default_quality() -> f32 {
    VorbisEncodeOptions::new().quality()
}
```

## with_quality

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_quality)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_quality() -> f32 {
    VorbisEncodeOptions::new().with_quality(0.8).quality()
}
```

## with_nominal_bitrate_hint

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_nominal_bitrate_hint)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_bitrate_hint() -> Option<u32> {
    VorbisEncodeOptions::new()
        .with_nominal_bitrate_hint(160_000)
        .nominal_bitrate_hint()
}
```

## with_block_mode

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_block_mode)

```rust
use dotrs_audio::codec::{VorbisBlockMode, VorbisEncodeOptions};

pub fn set_block_mode() -> VorbisBlockMode {
    VorbisEncodeOptions::new()
        .with_block_mode(VorbisBlockMode::Fixed(512))
        .block_mode()
}
```

## with_fixed_blocksize

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_fixed_blocksize)

```rust
use dotrs_audio::codec::{VorbisBlockMode, VorbisEncodeOptions};

pub fn set_fixed() -> VorbisBlockMode {
    VorbisEncodeOptions::new().with_fixed_blocksize(256).block_mode()
}
```

## with_hybrid_blocksizes

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_hybrid_blocksizes)

```rust
use dotrs_audio::codec::{VorbisBlockMode, VorbisEncodeOptions};

pub fn set_hybrid() -> VorbisBlockMode {
    VorbisEncodeOptions::new()
        .with_hybrid_blocksizes(256, 2_048)
        .block_mode()
}
```

## with_serial_number

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_serial_number)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_serial() -> u32 {
    VorbisEncodeOptions::new()
        .with_serial_number(0x1234_5678)
        .serial_number()
}
```

## with_vendor

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_vendor)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_vendor() -> bool {
    let opts = VorbisEncodeOptions::new().with_vendor("custom-app");
    opts.vendor() == Some("custom-app")
}
```

## with_comment

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_comment)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn add_comment() -> usize {
    let opts = VorbisEncodeOptions::new().with_comment("ARTIST", "dotrs");
    opts.comments().len()
}
```

## with_loop_start

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_start)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_loop_start() -> Option<u64> {
    VorbisEncodeOptions::new().with_loop_start(1_024).loop_start()
}
```

## with_loop_length

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_length)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_loop_length() -> Option<u64> {
    VorbisEncodeOptions::new().with_loop_length(8_192).loop_length()
}
```

## with_loop_end

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_end)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_loop_end() -> Option<u64> {
    VorbisEncodeOptions::new().with_loop_end(9_216).loop_end()
}
```

## with_loop_region

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_region)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_loop_region() -> (Option<u64>, Option<u64>, Option<u64>) {
    let opts = VorbisEncodeOptions::new().with_loop_region(1_024, 4_096);
    (opts.loop_start(), opts.loop_length(), opts.loop_end())
}
```

## with_loop_points

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_points)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_loop_points() -> (Option<u64>, Option<u64>, Option<u64>) {
    let opts = VorbisEncodeOptions::new().with_loop_points(1_024, 5_120);
    (opts.loop_start(), opts.loop_length(), opts.loop_end())
}
```

## with_max_page_payload_bytes

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_max_page_payload_bytes)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn set_page_cap() -> usize {
    VorbisEncodeOptions::new()
        .with_max_page_payload_bytes(8_192)
        .max_page_payload_bytes()
}
```

## with_quota

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, VorbisEncodeOptions};

pub fn set_quota() -> u32 {
    let opts = VorbisEncodeOptions::new().with_quota(CodecQuota::new());
    opts.quota().max_sample_rate()
}
```

## quality

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#quality)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_quality(opts: &VorbisEncodeOptions) -> f32 {
    opts.quality()
}
```

## nominal_bitrate_hint

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#nominal_bitrate_hint)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_hint(opts: &VorbisEncodeOptions) -> Option<u32> {
    opts.nominal_bitrate_hint()
}
```

## block_mode

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#block_mode)

```rust
use dotrs_audio::codec::{VorbisBlockMode, VorbisEncodeOptions};

pub fn get_mode(opts: &VorbisEncodeOptions) -> VorbisBlockMode {
    opts.block_mode()
}
```

## serial_number

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#serial_number)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_serial(opts: &VorbisEncodeOptions) -> u32 {
    opts.serial_number()
}
```

## vendor

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#vendor)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_vendor(opts: &VorbisEncodeOptions) -> Option<&str> {
    opts.vendor()
}
```

## comments

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#comments)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_comment_len(opts: &VorbisEncodeOptions) -> usize {
    opts.comments().len()
}
```

## loop_start

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#loop_start)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_loop_start(opts: &VorbisEncodeOptions) -> Option<u64> {
    opts.loop_start()
}
```

## loop_length

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#loop_length)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_loop_length(opts: &VorbisEncodeOptions) -> Option<u64> {
    opts.loop_length()
}
```

## loop_end

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#loop_end)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_loop_end(opts: &VorbisEncodeOptions) -> Option<u64> {
    opts.loop_end()
}
```

## max_page_payload_bytes

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#max_page_payload_bytes)

```rust
use dotrs_audio::codec::VorbisEncodeOptions;

pub fn get_page_cap(opts: &VorbisEncodeOptions) -> usize {
    opts.max_page_payload_bytes()
}
```

## quota

[仕様を見る](../../../docs/codec_vorbis/types/VorbisEncodeOptions.md#quota)

```rust
use dotrs_audio::codec::{CodecQuota, VorbisEncodeOptions};

pub fn get_quota(opts: &VorbisEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
