[サンプル集トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackCompressionLevel ｜ [仕様リファレンスへ戻る](../../../docs/codec_wavpack/types/WavPackCompressionLevel.md)

# `WavPackCompressionLevel` コード例

## basic_usage

[仕様を見る](../../../docs/codec_wavpack/types/WavPackCompressionLevel.md)

```rust
use dotrs_audio::codec::{WavPackCompressionLevel, WavPackEncodeOptions};

pub fn build_with_level() -> (WavPackCompressionLevel, WavPackEncodeOptions) {
    let default_level = WavPackCompressionLevel::default();
    let opts = WavPackEncodeOptions::new(48_000, 2)
        .with_compression_level(WavPackCompressionLevel::High);
    (default_level, opts)
}
```
