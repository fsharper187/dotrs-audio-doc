[サンプル集トップ](../../index.md) > [codec_wav](../index.md) > WavContainerMode ｜ [仕様リファレンスへ戻る](../../../docs/codec_wav/types/WavContainerMode.md)

# WavContainerMode コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec_wav/types/WavContainerMode.md)

```rust
use dotrs_audio::codec::{WavContainerMode, WavEncodeOptions, WaveSampleEncoding};

fn select_options(use_wave64: bool) -> WavEncodeOptions {
    let mode = if use_wave64 {
        WavContainerMode::Wave64
    } else {
        WavContainerMode::AutoRf64
    };
    WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat32Le).with_container_mode(mode)
}
```
