[サンプル集トップ](../../index.md) > [sequencer](../index.md) > SequencerLoopMode ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/SequencerLoopMode.md)

# SequencerLoopMode コード例

## basic_usage

[仕様を見る](../../../docs/sequencer/types/SequencerLoopMode.md)

```rust
use dotrs_audio::SequencerLoopMode;

pub const fn describe_loops(mode: SequencerLoopMode) -> Option<u32> {
    match mode {
        SequencerLoopMode::OneShot => Some(1),
        SequencerLoopMode::LoopCount(count) => Some(count),
        SequencerLoopMode::Infinite => None,
    }
}
```
