[仕様トップ](../../index.md) > [codec_smf](../index.md) > SmfEventTypes ｜ [この型のコード例一覧へ](../../../examples/codec_smf/types/SmfEventTypes.md)

# `SmfEventTypes`

- クレート／公開経路：`dotrs_audio_codec::{SmfTrackEvent, SmfEventKind, MidiChannelEvent, SmfMetaEvent}` / `dotrs_audio::codec::{SmfTrackEvent, SmfEventKind, MidiChannelEvent, SmfMetaEvent}`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/events.rs`

SMF トラック内のデルタタイム付きイベント、チャンネルボイスイベント、メタイベント、SysEx イベントを表す型群です。収録公開シンボル数は計 4 件です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum MidiChannelEvent {
    NoteOff { channel: u8, note: u8, velocity: u8 },
    NoteOn { channel: u8, note: u8, velocity: u8 },
    PolyPressure { channel: u8, note: u8, pressure: u8 },
    ControlChange { channel: u8, controller: u8, value: u8 },
    ProgramChange { channel: u8, program: u8 },
    ChannelPressure { channel: u8, pressure: u8 },
    PitchBend { channel: u8, value: u16 },
}

#[derive(Clone, Debug, Eq, PartialEq)]
pub enum SmfMetaEvent {
    SetTempo(u32),
    TimeSignature {
        numerator: u8,
        denominator_pow2: u8,
        clocks_per_click: u8,
        thirty_seconds_per_quarter: u8,
    },
    KeySignature {
        sharps_flats: i8,
        is_minor: bool,
    },
    Text(Vec<u8>),
    TrackName(Vec<u8>),
    Marker(Vec<u8>),
    CuePoint(Vec<u8>),
    EndOfTrack,
    Other {
        meta_type: u8,
        data: Vec<u8>,
    },
}

#[derive(Clone, Debug, Eq, PartialEq)]
pub enum SmfEventKind {
    Channel(MidiChannelEvent),
    Meta(SmfMetaEvent),
    SysEx(Vec<u8>),
}

#[derive(Clone, Debug, Eq, PartialEq)]
pub struct SmfTrackEvent {
    pub delta_ticks: u32,
    pub kind: SmfEventKind,
}
```

## 関連定数・トレイト実装

- `MidiChannelEvent::PitchBend` の `value` は 14-bit（`0..=16383`、中央値 `8192`）。
- `SmfEventKind::SysEx` は `0xF0` / `0xF7` 以降の生バイト列を格納します。

## API 一覧

### midichannelevent_channel

- 対象型：`MidiChannelEvent`
- シグネチャ：`pub const fn channel(&self) -> u8`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`channel & 0x0F` で対象 MIDI チャンネル番号（`0..=15`）を返します。
- [コード例へ](../../../examples/codec_smf/types/SmfEventTypes.md#midichannelevent_channel)

### smfeventkind_is_gm_system_on

- 対象型：`SmfEventKind`
- シグネチャ：`pub fn is_gm_system_on(&self) -> bool`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：GM System On リセット（`bytes.len() >= 5` かつ先頭 5 バイトが `[0x7E, _, 0x09, 0x01, 0xF7]`）かどうかを判定します。
- [コード例へ](../../../examples/codec_smf/types/SmfEventTypes.md#smfeventkind_is_gm_system_on)

### smftrackevent_channel

- 対象型：`SmfTrackEvent`
- シグネチャ：`pub const fn channel(delta_ticks: u32, event: MidiChannelEvent) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：チャンネルボイスイベントを持つ `SmfTrackEvent` を生成します。
- [コード例へ](../../../examples/codec_smf/types/SmfEventTypes.md#smftrackevent_channel)

### smftrackevent_meta

- 対象型：`SmfTrackEvent`
- シグネチャ：`pub const fn meta(delta_ticks: u32, event: SmfMetaEvent) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：メタイベントを持つ `SmfTrackEvent` を生成します。
- [コード例へ](../../../examples/codec_smf/types/SmfEventTypes.md#smftrackevent_meta)

## 関連リンク

- [SmfFileTypes](./SmfFileTypes.md)
- [SmfTimelineTypes](./SmfTimelineTypes.md)
- [SmfParserAndWriter](../SmfParserAndWriter.md)
