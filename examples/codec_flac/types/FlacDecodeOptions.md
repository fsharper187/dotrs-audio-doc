[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacDecodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacDecodeOptions.md)

# FlacDecodeOptions コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../../docs/codec_flac/types/FlacDecodeOptions.md#new)

```rust
use dotrs_audio_codec::FlacDecodeOptions;

pub const fn default_options() -> FlacDecodeOptions {
    FlacDecodeOptions::new()
}
```

## with_verify_md5

[仕様を見る](../../../docs/codec_flac/types/FlacDecodeOptions.md#with_verify_md5)

```rust
use dotrs_audio_codec::FlacDecodeOptions;

pub const fn disable_md5() -> FlacDecodeOptions {
    FlacDecodeOptions::new().with_verify_md5(false)
}
```

## with_quota

[仕様を見る](../../../docs/codec_flac/types/FlacDecodeOptions.md#with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, FlacDecodeOptions};

pub const fn with_custom_quota(quota: CodecQuota) -> FlacDecodeOptions {
    FlacDecodeOptions::new().with_quota(quota)
}
```

## verify_md5

[仕様を見る](../../../docs/codec_flac/types/FlacDecodeOptions.md#verify_md5)

```rust
use dotrs_audio_codec::FlacDecodeOptions;

pub const fn check_verify_md5(opts: &FlacDecodeOptions) -> bool {
    opts.verify_md5()
}
```

## quota

[仕様を見る](../../../docs/codec_flac/types/FlacDecodeOptions.md#quota)

```rust
use dotrs_audio_codec::{CodecQuota, FlacDecodeOptions};

pub const fn read_quota(opts: &FlacDecodeOptions) -> CodecQuota {
    opts.quota()
}
```
