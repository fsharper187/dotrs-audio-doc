[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacStereoMode ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacStereoMode.md)

# FlacStereoMode コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## basic_usage

[仕様を見る](../../../docs/codec_flac/types/FlacStereoMode.md)

```rust
use dotrs_audio_codec::{FlacEncodeOptions, FlacStereoMode};

pub const fn configure_stereo_modes() -> (FlacEncodeOptions, FlacEncodeOptions) {
    let adaptive = FlacEncodeOptions::new().with_stereo_mode(FlacStereoMode::default());
    let independent = FlacEncodeOptions::new().with_stereo_mode(FlacStereoMode::Independent);
    (adaptive, independent)
}
```

## channels

[仕様を見る](../../../docs/codec_flac/types/FlacStereoMode.md#channels)

```rust
use dotrs_audio_codec::FlacChannelAssignment;

pub const fn count_channels() -> (u8, u8) {
    let multi = FlacChannelAssignment::Independent(6);
    let mid_side = FlacChannelAssignment::MidSide;
    (multi.channels(), mid_side.channels())
}
```

## subframe_bps

[仕様を見る](../../../docs/codec_flac/types/FlacStereoMode.md#subframe_bps)

```rust
use dotrs_audio_codec::FlacChannelAssignment;

pub const fn side_channel_depth_24bit() -> (u32, u32) {
    let assign = FlacChannelAssignment::LeftSide;
    let left = assign.subframe_bps(0, 24);
    let side = assign.subframe_bps(1, 24);
    (left, side)
}
```
