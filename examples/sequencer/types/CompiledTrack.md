[サンプル集トップ](../../index.md) > [sequencer](../index.md) > CompiledTrack ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/CompiledTrack.md)

# CompiledTrack / TrackTarget コード例

## is_chiptune

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#is_chiptune)

```rust
use dotrs_audio::TrackTarget;

pub const fn check_chiptune(target: TrackTarget) -> bool {
    target.is_chiptune()
}
```

## is_synth_slot

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#is_synth_slot)

```rust
use dotrs_audio::TrackTarget;

pub const fn check_synth_slot(target: TrackTarget) -> bool {
    target.is_synth_slot()
}
```

## synth_slot_index

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#synth_slot_index)

```rust
use dotrs_audio::TrackTarget;

pub const fn slot_number(target: TrackTarget) -> Option<usize> {
    target.synth_slot_index()
}
```

## from_parts

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#from_parts)

```rust
extern crate alloc;

use alloc::vec;
use dotrs_audio::{CompiledTrack, NotePitch, SeqEvent, TimedEvent, TrackTarget};

pub fn build_manual_track() -> CompiledTrack {
    let ev = TimedEvent::new(
        0,
        SeqEvent::NoteOn {
            pitch: NotePitch::Midi(60),
            gate_ticks: 84,
            velocity: 12,
            legato: false,
        },
    );
    CompiledTrack::from_parts(TrackTarget::ChiptunePulse1, vec![ev], 96, Some(0))
}
```

## target

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#target)

```rust
use dotrs_audio::{CompiledTrack, TrackTarget};

pub const fn read_target(track: &CompiledTrack) -> TrackTarget {
    track.target()
}
```

## events

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#events)

```rust
use dotrs_audio::{CompiledTrack, TimedEvent};

pub fn first_event(track: &CompiledTrack) -> Option<&TimedEvent> {
    track.events().first()
}
```

## total_ticks

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#total_ticks)

```rust
use dotrs_audio::CompiledTrack;

pub const fn read_total_ticks(track: &CompiledTrack) -> u64 {
    track.total_ticks()
}
```

## loop_start_tick

[仕様を見る](../../../docs/sequencer/types/CompiledTrack.md#loop_start_tick)

```rust
use dotrs_audio::CompiledTrack;

pub const fn read_loop_start(track: &CompiledTrack) -> Option<u64> {
    track.loop_start_tick()
}
```
