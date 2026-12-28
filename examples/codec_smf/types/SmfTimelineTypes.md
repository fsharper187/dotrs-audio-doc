[サンプル集トップ](../../index.md) > [codec_smf](../index.md) > SmfTimelineTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_smf/types/SmfTimelineTypes.md)

# `SmfTimelineTypes` コード例

## basic_usage

[仕様を見る](../../../docs/codec_smf/types/SmfTimelineTypes.md)

```rust
use dotrs_audio::codec::{ScheduledMidiEvent, SmfTimeline, TimedSmfEvent};

pub fn inspect_first_event(timeline: &SmfTimeline) -> (u32, u64, Option<(u64, u64, bool)>) {
    let first_summary = timeline.events.first().map(|ev: &TimedSmfEvent| {
        let is_reset = matches!(ev.event, ScheduledMidiEvent::GmReset);
        (ev.frame, ev.tick, is_reset)
    });
    (timeline.sample_rate, timeline.total_frames, first_summary)
}
```
