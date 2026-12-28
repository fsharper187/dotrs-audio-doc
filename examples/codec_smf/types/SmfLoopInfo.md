[サンプル集トップ](../../index.md) > [codec_smf](../index.md) > SmfLoopInfo ｜ [仕様リファレンスへ戻る](../../../docs/codec_smf/types/SmfLoopInfo.md)

# `SmfLoopInfo` コード例

## has_loop

[仕様へ戻る](../../../docs/codec_smf/types/SmfLoopInfo.md#has_loop)

```rust
use dotrs_audio::codec::SmfLoopInfo;

pub const fn check_loop_range(info: &SmfLoopInfo) -> Option<(u64, Option<u64>)> {
    if !info.has_loop() {
        return None;
    }
    match info.loop_start_frame {
        Some(start) => Some((start, info.loop_end_frame)),
        None => None,
    }
}
```
