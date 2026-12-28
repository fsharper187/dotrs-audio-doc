[サンプル集トップ](../../index.md) > [codec_ogg](../index.md) > OggDemuxOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_ogg/types/OggDemuxOptions.md)

# OggDemuxOptions コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#new)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn default_demux_options() -> OggDemuxOptions {
    OggDemuxOptions::new()
}
```

## with_target_serial

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_target_serial)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn select_serial(serial: u32) -> OggDemuxOptions {
    OggDemuxOptions::new().with_target_serial(Some(serial))
}
```

## with_strict_sequence

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_strict_sequence)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn allow_sequence_gaps() -> OggDemuxOptions {
    OggDemuxOptions::new().with_strict_sequence(false)
}
```

## with_strict_flags

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_strict_flags)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn allow_reserved_flags() -> OggDemuxOptions {
    OggDemuxOptions::new().with_strict_flags(false)
}
```

## with_allow_chained_streams

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_allow_chained_streams)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn enable_chained_streams() -> OggDemuxOptions {
    OggDemuxOptions::new().with_allow_chained_streams(true)
}
```

## with_resync_corrupt_pages

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_resync_corrupt_pages)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn enable_resync() -> OggDemuxOptions {
    OggDemuxOptions::new().with_resync_corrupt_pages(true)
}
```

## with_max_packet_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_max_packet_bytes)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn limit_packet_bytes(max_bytes: usize) -> OggDemuxOptions {
    OggDemuxOptions::new().with_max_packet_bytes(max_bytes)
}
```

## with_max_resync_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_max_resync_bytes)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn limit_resync_bytes(max_bytes: usize) -> OggDemuxOptions {
    OggDemuxOptions::new().with_max_resync_bytes(max_bytes)
}
```

## with_max_skipped_pages

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_max_skipped_pages)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn limit_skipped_pages(max_pages: usize) -> OggDemuxOptions {
    OggDemuxOptions::new().with_max_skipped_pages(max_pages)
}
```

## with_quota

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, OggDemuxOptions};

pub const fn attach_quota(quota: CodecQuota) -> OggDemuxOptions {
    OggDemuxOptions::new().with_quota(quota)
}
```

## target_serial

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#target_serial)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_target_serial(options: &OggDemuxOptions) -> Option<u32> {
    options.target_serial()
}
```

## strict_sequence

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#strict_sequence)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_strict_sequence(options: &OggDemuxOptions) -> bool {
    options.strict_sequence()
}
```

## strict_flags

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#strict_flags)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_strict_flags(options: &OggDemuxOptions) -> bool {
    options.strict_flags()
}
```

## allow_chained_streams

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#allow_chained_streams)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_allow_chained(options: &OggDemuxOptions) -> bool {
    options.allow_chained_streams()
}
```

## resync_corrupt_pages

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#resync_corrupt_pages)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_resync(options: &OggDemuxOptions) -> bool {
    options.resync_corrupt_pages()
}
```

## max_packet_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#max_packet_bytes)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_max_packet_bytes(options: &OggDemuxOptions) -> usize {
    options.max_packet_bytes()
}
```

## max_resync_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#max_resync_bytes)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_max_resync_bytes(options: &OggDemuxOptions) -> usize {
    options.max_resync_bytes()
}
```

## max_skipped_pages

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#max_skipped_pages)

```rust
use dotrs_audio_codec::OggDemuxOptions;

pub const fn get_max_skipped_pages(options: &OggDemuxOptions) -> usize {
    options.max_skipped_pages()
}
```

## quota

[仕様を見る](../../../docs/codec_ogg/types/OggDemuxOptions.md#quota)

```rust
use dotrs_audio_codec::{CodecQuota, OggDemuxOptions};

pub const fn get_quota(options: &OggDemuxOptions) -> CodecQuota {
    options.quota()
}
```
