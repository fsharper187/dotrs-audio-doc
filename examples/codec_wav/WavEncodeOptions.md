[サンプル集トップ](../index.md) > [codec_wav](./index.md) > WavEncodeOptions ｜ [仕様リファレンスへ戻る](../../docs/codec_wav/WavEncodeOptions.md)

# WavEncodeOptions コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## new

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#new)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI16Le);
```

## with_container_mode

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_container_mode)

```rust
use dotrs_audio::codec::{WavContainerMode, WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat32Le)
    .with_container_mode(WavContainerMode::Wave64);
```

## with_encoding

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_encoding)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI16Le)
    .with_encoding(WaveSampleEncoding::LpcmI24Le);
```

## with_sample_rate

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_sample_rate)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(44_100, 2, WaveSampleEncoding::LpcmI16Le)
    .with_sample_rate(96_000);
```

## with_channels

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_channels)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI16Le)
    .with_channels(6);
```

## with_extensible

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_extensible)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI24Le)
    .with_extensible(true);
```

## with_valid_bits_per_sample

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_valid_bits_per_sample)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI32Le)
    .with_valid_bits_per_sample(24);
```

## with_channel_mask

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_channel_mask)

```rust
use dotrs_audio::codec::{AudioStreamInfo, WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 6, WaveSampleEncoding::LpcmI24Le)
    .with_channel_mask(AudioStreamInfo::default_channel_mask(6));
```

## with_adpcm_samples_per_block

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_adpcm_samples_per_block)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(44_100, 1, WaveSampleEncoding::ImaAdpcm)
    .with_adpcm_samples_per_block(505);
```

## with_quota

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, WavEncodeOptions, WaveSampleEncoding};

const OPTS: WavEncodeOptions = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::LpcmI16Le)
    .with_quota(CodecQuota::new().with_max_memory_encode_bytes(32 * 1024 * 1024));
```

## container_mode

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#container_mode)

```rust
use dotrs_audio::codec::{WavContainerMode, WavEncodeOptions};

fn mode(opts: &WavEncodeOptions) -> WavContainerMode {
    opts.container_mode()
}
```

## encoding

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#encoding)

```rust
use dotrs_audio::codec::{WavEncodeOptions, WaveSampleEncoding};

fn enc(opts: &WavEncodeOptions) -> WaveSampleEncoding {
    opts.encoding()
}
```

## sample_rate

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#sample_rate)

```rust
use dotrs_audio::codec::WavEncodeOptions;

fn sr(opts: &WavEncodeOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#channels)

```rust
use dotrs_audio::codec::WavEncodeOptions;

fn ch(opts: &WavEncodeOptions) -> u16 {
    opts.channels()
}
```

## is_extensible

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#is_extensible)

```rust
use dotrs_audio::codec::WavEncodeOptions;

fn ext(opts: &WavEncodeOptions) -> bool {
    opts.is_extensible()
}
```

## valid_bits_per_sample

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#valid_bits_per_sample)

```rust
use dotrs_audio::codec::WavEncodeOptions;

fn valid_bits(opts: &WavEncodeOptions) -> Option<u16> {
    opts.valid_bits_per_sample()
}
```

## channel_mask

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#channel_mask)

```rust
use dotrs_audio::codec::WavEncodeOptions;

fn mask(opts: &WavEncodeOptions) -> Option<u32> {
    opts.channel_mask()
}
```

## adpcm_samples_per_block

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#adpcm_samples_per_block)

```rust
use dotrs_audio::codec::WavEncodeOptions;

fn adpcm_spb(opts: &WavEncodeOptions) -> Option<u16> {
    opts.adpcm_samples_per_block()
}
```

## quota

[仕様を見る](../../docs/codec_wav/WavEncodeOptions.md#quota)

```rust
use dotrs_audio::codec::{CodecQuota, WavEncodeOptions};

fn active_quota(opts: &WavEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
