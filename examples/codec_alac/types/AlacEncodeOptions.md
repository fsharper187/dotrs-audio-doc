[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > AlacEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/AlacEncodeOptions.md)

# `AlacEncodeOptions` コード例

[仕様を見る](../../../docs/codec_alac/types/AlacEncodeOptions.md)

## new

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn default_opts() -> AlacEncodeOptions {
    AlacEncodeOptions::new()
}
```

## with_frame_length

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn opts_1024_frames() -> AlacEncodeOptions {
    AlacEncodeOptions::new().with_frame_length(1_024)
}
```

## with_fast_mode

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn fast_opts() -> AlacEncodeOptions {
    AlacEncodeOptions::new().with_fast_mode(true)
}
```

## with_channel_order

```rust
use dotrs_audio_codec::{AlacChannelOrder, AlacEncodeOptions};

pub const fn element_order_opts() -> AlacEncodeOptions {
    AlacEncodeOptions::new().with_channel_order(AlacChannelOrder::ElementOrder)
}
```

## with_include_channel_layout

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn without_chan_chunk() -> AlacEncodeOptions {
    AlacEncodeOptions::new().with_include_channel_layout(false)
}
```

## with_verify

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn with_verify_flag() -> AlacEncodeOptions {
    AlacEncodeOptions::new().with_verify(true)
}
```

## with_quota

```rust
use dotrs_audio_codec::{AlacEncodeOptions, CodecQuota};

pub const fn with_custom_quota() -> AlacEncodeOptions {
    AlacEncodeOptions::new().with_quota(CodecQuota::new())
}
```

## frame_length

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn get_frame_length() -> u32 {
    AlacEncodeOptions::new().frame_length()
}
```

## fast_mode

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn is_fast_mode() -> bool {
    AlacEncodeOptions::new().with_fast_mode(true).fast_mode()
}
```

## channel_order

```rust
use dotrs_audio_codec::{AlacChannelOrder, AlacEncodeOptions};

pub const fn get_channel_order() -> AlacChannelOrder {
    AlacEncodeOptions::new().channel_order()
}
```

## include_channel_layout

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn has_channel_layout() -> bool {
    AlacEncodeOptions::new().include_channel_layout()
}
```

## verify

```rust
use dotrs_audio_codec::AlacEncodeOptions;

pub const fn is_verify_enabled() -> bool {
    AlacEncodeOptions::new().with_verify(true).verify()
}
```

## quota

```rust
use dotrs_audio_codec::{AlacEncodeOptions, CodecQuota};

pub const fn get_quota() -> CodecQuota {
    AlacEncodeOptions::new().quota()
}
```
