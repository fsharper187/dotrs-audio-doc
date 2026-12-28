[サンプル集トップ](../../index.md) > [codec_smf](../index.md) > SmfEventTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_smf/types/SmfEventTypes.md)

# `SmfEventTypes` コード例

## midichannelevent_channel

[仕様へ戻る](../../../docs/codec_smf/types/SmfEventTypes.md#midichannelevent_channel)

```rust
use dotrs_audio::codec::MidiChannelEvent;

pub const fn extract_channel(ev: &MidiChannelEvent) -> u8 {
    ev.channel()
}
```

## smfeventkind_is_gm_system_on

[仕様へ戻る](../../../docs/codec_smf/types/SmfEventTypes.md#smfeventkind_is_gm_system_on)

```rust
extern crate alloc;
use alloc::vec;
use dotrs_audio::codec::SmfEventKind;

pub fn check_gm_reset() -> bool {
    let ev = SmfEventKind::SysEx(vec![0x7E, 0x7F, 0x09, 0x01, 0xF7]);
    ev.is_gm_system_on()
}
```

## smftrackevent_channel

[仕様へ戻る](../../../docs/codec_smf/types/SmfEventTypes.md#smftrackevent_channel)

```rust
use dotrs_audio::codec::{MidiChannelEvent, SmfTrackEvent};

pub const fn make_note_on(delta_ticks: u32, channel: u8, note: u8, velocity: u8) -> SmfTrackEvent {
    SmfTrackEvent::channel(
        delta_ticks,
        MidiChannelEvent::NoteOn {
            channel,
            note,
            velocity,
        },
    )
}
```

## smftrackevent_meta

[仕様へ戻る](../../../docs/codec_smf/types/SmfEventTypes.md#smftrackevent_meta)

```rust
use dotrs_audio::codec::{SMF_DEFAULT_TEMPO_US_PER_QN, SmfMetaEvent, SmfTrackEvent};

pub const fn make_default_tempo_event() -> SmfTrackEvent {
    SmfTrackEvent::meta(0, SmfMetaEvent::SetTempo(SMF_DEFAULT_TEMPO_US_PER_QN))
}
```
