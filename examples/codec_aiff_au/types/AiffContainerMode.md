[サンプル集トップ](../../index.md) > [codec_aiff_au](../index.md) > AiffContainerMode ｜ [仕様リファレンスへ戻る](../../../docs/codec_aiff_au/types/AiffContainerMode.md)

# AiffContainerMode コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## basic_usage

[仕様を見る](../../../docs/codec_aiff_au/types/AiffContainerMode.md)

```rust
use dotrs_audio::codec::{AiffContainerMode, AiffEncodeOptions, AiffSampleEncoding};

// 符号化形式とコンテナモードの選択例
pub const fn describe_mode(mode: AiffContainerMode, enc: AiffSampleEncoding) -> bool {
    match mode {
        AiffContainerMode::Aifc => true,
        AiffContainerMode::Aiff => enc.is_uncompressed_be_lpcm(),
        AiffContainerMode::Auto => {
            let _opts = AiffEncodeOptions::new(48_000, 2, enc).with_container_mode(mode);
            true
        }
    }
}
```
