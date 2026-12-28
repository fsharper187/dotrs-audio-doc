[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > AlacChannelTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/AlacChannelTypes.md)

# `AlacChannelTypes` コード例

[仕様を見る](../../../docs/codec_alac/types/AlacChannelTypes.md)

## for_channels

```rust
use dotrs_audio_codec::AlacChannelLayoutTag;

pub const fn layout_for_surround_51() -> Option<u32> {
    AlacChannelLayoutTag::for_channels(6)
}
```

## basic_usage

```rust
use dotrs_audio_codec::{AlacChannelLayoutTag, AlacChannelOrder, AlacEncodeOptions};

pub const fn configure_wave_order_stereo() -> (Option<u32>, AlacEncodeOptions) {
    let tag = AlacChannelLayoutTag::for_channels(2);
    let opts = AlacEncodeOptions::new().with_channel_order(AlacChannelOrder::WaveOrder);
    (tag, opts)
}
```
