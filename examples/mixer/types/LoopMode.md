[サンプル集トップ](../../index.md) > [mixer](../index.md) > LoopMode ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/LoopMode.md)

# LoopMode コード例

## create

[仕様を見る](../../../docs/mixer/types/LoopMode.md#create)

```rust
use dotrs_audio::{AudioError, LoopMode, LoopRange};

pub fn make_range_loop_mode(start_frame: usize, end_frame: usize) -> Result<LoopMode, AudioError> {
    let range = LoopRange::create(start_frame, end_frame)?;
    Ok(LoopMode::LoopRange(range))
}
```

## start_frame

[仕様を見る](../../../docs/mixer/types/LoopMode.md#start_frame)

```rust
use dotrs_audio::LoopRange;

pub const fn read_loop_start(range: LoopRange) -> usize {
    range.start_frame()
}
```

## end_frame

[仕様を見る](../../../docs/mixer/types/LoopMode.md#end_frame)

```rust
use dotrs_audio::LoopRange;

pub const fn read_loop_end(range: LoopRange) -> usize {
    range.end_frame()
}
```

## len_frames

[仕様を見る](../../../docs/mixer/types/LoopMode.md#len_frames)

```rust
use dotrs_audio::LoopRange;

pub const fn read_loop_length(range: LoopRange) -> usize {
    range.len_frames()
}
```
