[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > CafEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/CafEncodeOptions.md)

# `CafEncodeOptions` コード例

[仕様を見る](../../../docs/codec_alac/types/CafEncodeOptions.md)

## new

```rust
use dotrs_audio_codec::CafEncodeOptions;

pub const fn default_caf_opts() -> CafEncodeOptions {
    CafEncodeOptions::new(48_000, 2)
}
```

## with_alac_bit_depth

```rust
use dotrs_audio_codec::CafEncodeOptions;

pub const fn caf_alac_24bit() -> CafEncodeOptions {
    CafEncodeOptions::new(48_000, 2).with_alac_bit_depth(24)
}
```

## with_lpcm_encoding

```rust
use dotrs_audio_codec::{CafEncodeOptions, WaveSampleEncoding};

pub const fn caf_lpcm_f32_le() -> CafEncodeOptions {
    CafEncodeOptions::new(48_000, 2).with_lpcm_encoding(WaveSampleEncoding::IeeeFloat32Le)
}
```

## with_alac_options

```rust
use dotrs_audio_codec::{AlacEncodeOptions, CafEncodeOptions};

pub const fn caf_fast_alac() -> CafEncodeOptions {
    let alac = AlacEncodeOptions::new().with_fast_mode(true);
    CafEncodeOptions::new(48_000, 2).with_alac_options(alac)
}
```

## with_info

```rust
use dotrs_audio_codec::CafEncodeOptions;

pub fn caf_with_metadata() -> CafEncodeOptions {
    CafEncodeOptions::new(48_000, 2)
        .with_info("title", "Track")
        .with_info("artist", "Studio")
}
```

## with_quota

```rust
use dotrs_audio_codec::{CafEncodeOptions, CodecQuota};

pub const fn caf_with_quota() -> CafEncodeOptions {
    CafEncodeOptions::new(48_000, 2).with_quota(CodecQuota::new())
}
```

## sample_rate

```rust
use dotrs_audio_codec::CafEncodeOptions;

pub const fn read_rate() -> u32 {
    CafEncodeOptions::new(44_100, 2).sample_rate()
}
```

## channels

```rust
use dotrs_audio_codec::CafEncodeOptions;

pub const fn read_channels() -> u16 {
    CafEncodeOptions::new(48_000, 2).channels()
}
```

## encoding

```rust
use dotrs_audio_codec::{CafEncodeOptions, CafOutputEncoding};

pub const fn read_encoding() -> CafOutputEncoding {
    CafEncodeOptions::new(48_000, 2).encoding()
}
```

## alac_options

```rust
use dotrs_audio_codec::{AlacEncodeOptions, CafEncodeOptions};

pub const fn read_alac_opts() -> AlacEncodeOptions {
    CafEncodeOptions::new(48_000, 2).alac_options()
}
```

## quota

```rust
use dotrs_audio_codec::{CafEncodeOptions, CodecQuota};

pub const fn read_quota() -> CodecQuota {
    CafEncodeOptions::new(48_000, 2).quota()
}
```
