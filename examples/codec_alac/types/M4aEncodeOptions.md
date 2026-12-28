[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > M4aEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/M4aEncodeOptions.md)

# `M4aEncodeOptions` コード例

[仕様を見る](../../../docs/codec_alac/types/M4aEncodeOptions.md)

## new

```rust
use dotrs_audio_codec::M4aEncodeOptions;

pub const fn default_m4a_opts() -> M4aEncodeOptions {
    M4aEncodeOptions::new(48_000, 2)
}
```

## with_bit_depth

```rust
use dotrs_audio_codec::M4aEncodeOptions;

pub const fn m4a_24bit() -> M4aEncodeOptions {
    M4aEncodeOptions::new(48_000, 2).with_bit_depth(24)
}
```

## with_alac_options

```rust
use dotrs_audio_codec::{AlacEncodeOptions, M4aEncodeOptions};

pub const fn m4a_fast_opts() -> M4aEncodeOptions {
    let alac = AlacEncodeOptions::new().with_fast_mode(true);
    M4aEncodeOptions::new(48_000, 2).with_alac_options(alac)
}
```

## with_quota

```rust
use dotrs_audio_codec::{CodecQuota, M4aEncodeOptions};

pub const fn m4a_with_quota() -> M4aEncodeOptions {
    M4aEncodeOptions::new(48_000, 2).with_quota(CodecQuota::new())
}
```

## sample_rate

```rust
use dotrs_audio_codec::M4aEncodeOptions;

pub const fn read_m4a_rate() -> u32 {
    M4aEncodeOptions::new(44_100, 2).sample_rate()
}
```

## channels

```rust
use dotrs_audio_codec::M4aEncodeOptions;

pub const fn read_m4a_channels() -> u16 {
    M4aEncodeOptions::new(48_000, 2).channels()
}
```

## bit_depth

```rust
use dotrs_audio_codec::M4aEncodeOptions;

pub const fn read_m4a_bit_depth() -> u8 {
    M4aEncodeOptions::new(48_000, 2).with_bit_depth(24).bit_depth()
}
```

## alac_options

```rust
use dotrs_audio_codec::{AlacEncodeOptions, M4aEncodeOptions};

pub const fn read_m4a_alac_opts() -> AlacEncodeOptions {
    M4aEncodeOptions::new(48_000, 2).alac_options()
}
```

## quota

```rust
use dotrs_audio_codec::{CodecQuota, M4aEncodeOptions};

pub const fn read_m4a_quota() -> CodecQuota {
    M4aEncodeOptions::new(48_000, 2).quota()
}
```
