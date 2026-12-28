[サンプル集トップ](../../index.md) > [sequencer](../index.md) > SequencerState ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/SequencerState.md)

# SequencerState コード例

## basic_usage

[仕様を見る](../../../docs/sequencer/types/SequencerState.md)

```rust
use dotrs_audio::SequencerState;

pub const fn is_active(state: SequencerState) -> bool {
    matches!(state, SequencerState::Playing)
}

pub const fn can_resume(state: SequencerState) -> bool {
    matches!(state, SequencerState::Paused)
}
```
