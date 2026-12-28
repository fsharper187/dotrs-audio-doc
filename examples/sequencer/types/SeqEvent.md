[サンプル集トップ](../../index.md) > [sequencer](../index.md) > SeqEvent ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/SeqEvent.md)

# SeqEvent / TimedEvent コード例

## new

[仕様を見る](../../../docs/sequencer/types/SeqEvent.md#new)

```rust
use dotrs_audio::{NotePitch, SeqEvent, TimedEvent};

pub const fn make_note_event() -> TimedEvent {
    TimedEvent::new(
        0,
        SeqEvent::NoteOn {
            pitch: NotePitch::Midi(60),
            gate_ticks: 84,
            velocity: 12,
            legato: false,
        },
    )
}

pub const fn make_filter_event() -> TimedEvent {
    TimedEvent::new(
        96,
        SeqEvent::SetSynthFilter {
            mode: 1,
            cutoff_hz: 1800,
            q_x100: 120,
        },
    )
}
```
