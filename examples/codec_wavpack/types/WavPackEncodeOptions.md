[サンプル集トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md)

# `WavPackEncodeOptions` コード例

## new

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#new)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn default_stereo_opts() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2)
}
```

## with_sample_format

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_sample_format)

```rust
use dotrs_audio::codec::{WavPackEncodeOptions, WavPackSampleFormat};

pub const fn opts_24bit() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2)
        .with_sample_format(WavPackSampleFormat::Lpcm { bits_per_sample: 24 })
}
```

## with_bits_per_sample

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_bits_per_sample)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn opts_with_bits() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(44_100, 2).with_bits_per_sample(24)
}
```

## with_float32

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_float32)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn opts_float32() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2).with_float32()
}
```

## with_mode

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_mode)

```rust
use dotrs_audio::codec::{WavPackEncodeMode, WavPackEncodeOptions};

pub fn opts_hybrid() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2)
        .with_mode(WavPackEncodeMode::hybrid_bps(4.0, true))
}
```

## with_compression_level

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_compression_level)

```rust
use dotrs_audio::codec::{WavPackCompressionLevel, WavPackEncodeOptions};

pub const fn opts_high_compression() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2)
        .with_compression_level(WavPackCompressionLevel::High)
}
```

## with_joint_stereo

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_joint_stereo)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn opts_without_joint_stereo() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2).with_joint_stereo(false)
}
```

## with_false_stereo_detection

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_false_stereo_detection)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn opts_false_stereo_detect() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2).with_false_stereo_detection(true)
}
```

## with_block_frames

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_block_frames)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn opts_custom_block() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2).with_block_frames(2_048)
}
```

## with_channel_mask

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_channel_mask)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn opts_stereo_mask() -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2).with_channel_mask(0x03)
}
```

## with_quota

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, WavPackEncodeOptions};

pub const fn opts_with_quota(quota: CodecQuota) -> WavPackEncodeOptions {
    WavPackEncodeOptions::new(48_000, 2).with_quota(quota)
}
```

## sample_rate

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#sample_rate)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn read_sample_rate(opts: &WavPackEncodeOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#channels)

```rust
use dotrs_audio::codec::WavPackEncodeOptions;

pub const fn read_channels(opts: &WavPackEncodeOptions) -> u16 {
    opts.channels()
}
```

## sample_format

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#sample_format)

```rust
use dotrs_audio::codec::{WavPackEncodeOptions, WavPackSampleFormat};

pub const fn read_sample_format(opts: &WavPackEncodeOptions) -> WavPackSampleFormat {
    opts.sample_format()
}
```

## mode

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#mode)

```rust
use dotrs_audio::codec::{WavPackEncodeMode, WavPackEncodeOptions};

pub const fn read_mode(opts: &WavPackEncodeOptions) -> WavPackEncodeMode {
    opts.mode()
}
```

## compression_level

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#compression_level)

```rust
use dotrs_audio::codec::{WavPackCompressionLevel, WavPackEncodeOptions};

pub const fn read_level(opts: &WavPackEncodeOptions) -> WavPackCompressionLevel {
    opts.compression_level()
}
```

## quota

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeOptions.md#quota)

```rust
use dotrs_audio::codec::{CodecQuota, WavPackEncodeOptions};

pub const fn read_quota(opts: &WavPackEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
