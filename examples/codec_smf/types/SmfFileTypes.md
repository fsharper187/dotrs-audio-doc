[サンプル集トップ](../../index.md) > [codec_smf](../index.md) > SmfFileTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_smf/types/SmfFileTypes.md)

# `SmfFileTypes` コード例

## smffile_new

[仕様へ戻る](../../../docs/codec_smf/types/SmfFileTypes.md#smffile_new)

```rust
use dotrs_audio::codec::{SmfFile, SmfFormat, SmfTimeDivision};

pub const fn create_empty_smf() -> SmfFile {
    SmfFile::new(SmfFormat::Format1, SmfTimeDivision::TicksPerQuarter(480))
}
```

## smftrack_new

[仕様へ戻る](../../../docs/codec_smf/types/SmfFileTypes.md#smftrack_new)

```rust
use dotrs_audio::codec::SmfTrack;

pub const fn create_empty_track() -> SmfTrack {
    SmfTrack::new()
}
```

## smftrack_push

[仕様へ戻る](../../../docs/codec_smf/types/SmfFileTypes.md#smftrack_push)

```rust
use dotrs_audio::codec::{MidiChannelEvent, SmfMetaEvent, SmfTrack, SmfTrackEvent};

pub fn build_simple_track() -> SmfTrack {
    let mut track = SmfTrack::new();
    track.push(SmfTrackEvent::channel(
        0,
        MidiChannelEvent::NoteOn {
            channel: 0,
            note: 60,
            velocity: 100,
        },
    ));
    track.push(SmfTrackEvent::channel(
        480,
        MidiChannelEvent::NoteOff {
            channel: 0,
            note: 60,
            velocity: 0,
        },
    ));
    track.push(SmfTrackEvent::meta(0, SmfMetaEvent::EndOfTrack));
    track
}
```
