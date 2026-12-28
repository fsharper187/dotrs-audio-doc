[サンプル集トップ](../../index.md) > [codec_smf](../index.md) > SmfDecodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md)

# `SmfDecodeOptions` / `SmfTimbreProfile` コード例

## smfdecodeoptions_new

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_new)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn default_options() -> SmfDecodeOptions {
    SmfDecodeOptions::new()
}
```

## smfdecodeoptions_with_sample_rate

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_sample_rate)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn options_44k() -> SmfDecodeOptions {
    SmfDecodeOptions::new().with_sample_rate(44_100)
}
```

## smfdecodeoptions_with_timbre_profile

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_timbre_profile)

```rust
use dotrs_audio::codec::{SmfDecodeOptions, SmfTimbreProfile};

pub const fn options_chiptune() -> SmfDecodeOptions {
    SmfDecodeOptions::new().with_timbre_profile(SmfTimbreProfile::ChiptuneNes)
}
```

## smfdecodeoptions_with_max_voices

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_max_voices)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn options_64_voices() -> SmfDecodeOptions {
    SmfDecodeOptions::new().with_max_voices(64)
}
```

## smfdecodeoptions_with_master_gain

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_master_gain)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn options_quiet() -> SmfDecodeOptions {
    SmfDecodeOptions::new().with_master_gain(0.5)
}
```

## smfdecodeoptions_with_quota

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, SmfDecodeOptions};

pub const fn options_with_quota(quota: CodecQuota) -> SmfDecodeOptions {
    SmfDecodeOptions::new().with_quota(quota)
}
```

## smfdecodeoptions_sample_rate

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_sample_rate)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn get_rate(opts: &SmfDecodeOptions) -> u32 {
    opts.sample_rate()
}
```

## smfdecodeoptions_timbre_profile

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_timbre_profile)

```rust
use dotrs_audio::codec::{SmfDecodeOptions, SmfTimbreProfile};

pub const fn get_profile(opts: &SmfDecodeOptions) -> SmfTimbreProfile {
    opts.timbre_profile()
}
```

## smfdecodeoptions_max_voices

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_max_voices)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn get_max_voices(opts: &SmfDecodeOptions) -> usize {
    opts.max_voices()
}
```

## smfdecodeoptions_master_gain

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_master_gain)

```rust
use dotrs_audio::codec::SmfDecodeOptions;

pub const fn get_master_gain(opts: &SmfDecodeOptions) -> f32 {
    opts.master_gain()
}
```

## smfdecodeoptions_quota

[仕様へ戻る](../../../docs/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_quota)

```rust
use dotrs_audio::codec::{CodecQuota, SmfDecodeOptions};

pub const fn get_quota(opts: &SmfDecodeOptions) -> CodecQuota {
    opts.quota()
}
```
