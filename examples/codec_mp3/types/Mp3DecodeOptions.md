[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > Mp3DecodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md)

# Mp3DecodeOptions コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## mp3decodeoptions_new

[仕様を見る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_new)

```rust
use dotrs_audio_codec::Mp3DecodeOptions;

fn default_options() -> Mp3DecodeOptions {
    Mp3DecodeOptions::new()
}
```

## mp3decodeoptions_with_gapless_trim

[仕様を見る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_with_gapless_trim)

```rust
use dotrs_audio_codec::Mp3DecodeOptions;

fn disable_gapless_trim() -> Mp3DecodeOptions {
    Mp3DecodeOptions::new().with_gapless_trim(false)
}
```

## mp3decodeoptions_with_quota

[仕様を見る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, Mp3DecodeOptions};

fn options_with_custom_quota() -> Mp3DecodeOptions {
    let quota = CodecQuota::new().with_max_channels(2);
    Mp3DecodeOptions::new().with_quota(quota)
}
```

## mp3decodeoptions_gapless_trim

[仕様を見る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_gapless_trim)

```rust
use dotrs_audio_codec::Mp3DecodeOptions;

fn is_trim_enabled(options: &Mp3DecodeOptions) -> bool {
    options.gapless_trim()
}
```

## mp3decodeoptions_quota

[仕様を見る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_quota)

```rust
use dotrs_audio_codec::{CodecQuota, Mp3DecodeOptions};

fn read_quota(options: &Mp3DecodeOptions) -> CodecQuota {
    options.quota()
}
```

## basic_usage

[仕様を見る](../../../docs/codec_mp3/types/Mp3DecodeOptions.md)

```rust
use dotrs_audio_codec::{
    CodecQuota, CodecResult, Mp3DecodeOptions, Mp3DecodedAudio,
    decode_mp3_bytes_f32_with_gapless,
};

fn decode_with_options(mp3_bytes: &[u8]) -> CodecResult<Mp3DecodedAudio<f32>> {
    let options = Mp3DecodeOptions::new()
        .with_gapless_trim(true)
        .with_quota(CodecQuota::new());
    decode_mp3_bytes_f32_with_gapless(mp3_bytes, &options)
}
```
