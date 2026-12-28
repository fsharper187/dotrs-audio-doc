[サンプル集トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackSampleFormat ｜ [仕様リファレンスへ戻る](../../../docs/codec_wavpack/types/WavPackSampleFormat.md)

# `WavPackSampleFormat` コード例

## basic_usage

[仕様を見る](../../../docs/codec_wavpack/types/WavPackSampleFormat.md)

```rust
use dotrs_audio::codec::{WavPackEncodeOptions, WavPackSampleFormat};

pub const fn select_sample_formats() -> (WavPackEncodeOptions, WavPackEncodeOptions) {
    let pcm24 = WavPackEncodeOptions::new(48_000, 2)
        .with_sample_format(WavPackSampleFormat::Lpcm { bits_per_sample: 24 });
    let flt32 = WavPackEncodeOptions::new(48_000, 2)
        .with_sample_format(WavPackSampleFormat::Float32);
    (pcm24, flt32)
}
```
