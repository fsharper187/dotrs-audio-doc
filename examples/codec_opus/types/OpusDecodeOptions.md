[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusDecodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusDecodeOptions.md)

# OpusDecodeOptions コード例

各セクションは [OpusDecodeOptions 仕様](../../../docs/codec_opus/types/OpusDecodeOptions.md) に対応します。

## new

[仕様を見る](../../../docs/codec_opus/types/OpusDecodeOptions.md#new)

```rust
use dotrs_audio_codec::OpusDecodeOptions;

fn example_new() {
    let opts = OpusDecodeOptions::new();
    let _resync = opts.resync_corrupt_pages();
}
```

## with_quota

[仕様を見る](../../../docs/codec_opus/types/OpusDecodeOptions.md#with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, OpusDecodeOptions};

fn example_with_quota() {
    let opts = OpusDecodeOptions::new().with_quota(CodecQuota::new());
    let _q = opts.quota();
}
```

## with_resync_corrupt_pages

[仕様を見る](../../../docs/codec_opus/types/OpusDecodeOptions.md#with_resync_corrupt_pages)

```rust
use dotrs_audio_codec::OpusDecodeOptions;

fn example_with_resync() {
    let opts = OpusDecodeOptions::new().with_resync_corrupt_pages(true);
    let _resync = opts.resync_corrupt_pages();
}
```

## quota

[仕様を見る](../../../docs/codec_opus/types/OpusDecodeOptions.md#quota)

```rust
use dotrs_audio_codec::OpusDecodeOptions;

fn example_quota() {
    let opts = OpusDecodeOptions::new();
    let _max_ch = opts.quota().max_channels();
}
```

## resync_corrupt_pages

[仕様を見る](../../../docs/codec_opus/types/OpusDecodeOptions.md#resync_corrupt_pages)

```rust
use dotrs_audio_codec::OpusDecodeOptions;

fn example_resync_corrupt_pages() {
    let opts = OpusDecodeOptions::new();
    let _enabled = opts.resync_corrupt_pages();
}
```

## basic_usage

[仕様を見る](../../../docs/codec_opus/types/OpusDecodeOptions.md)

```rust
use dotrs_audio_codec::{
    decode_opus_bytes_f32_with_loop, CodecQuota, OpusDecodeOptions, OpusDecodedAudio,
};

fn example_decoded_audio_alias(ogg_bytes: &[u8]) {
    let opts = OpusDecodeOptions::new().with_resync_corrupt_pages(false);
    let quota: CodecQuota = opts.quota();
    let Ok(decoded): Result<OpusDecodedAudio<f32>, _> =
        decode_opus_bytes_f32_with_loop(ogg_bytes, &quota)
    else {
        return;
    };
    let (info, loop_info, samples) = decoded;
    let _ = (info.sample_rate, loop_info, samples.len());
}
```
