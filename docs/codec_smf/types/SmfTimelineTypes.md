[仕様トップ](../../index.md) > [codec_smf](../index.md) > SmfTimelineTypes ｜ [この型のコード例一覧へ](../../../examples/codec_smf/types/SmfTimelineTypes.md)

# `SmfTimelineTypes`

- クレート／公開経路：`dotrs_audio_codec::{SmfTimeline, ScheduledMidiEvent, TimedSmfEvent}` / `dotrs_audio::codec::{SmfTimeline, ScheduledMidiEvent, TimedSmfEvent}`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/timeline.rs`

`build_smf_timeline` の出力である決定論的タイムラインおよびスケジュール済みイベントを表す純粋データ型群です。収録公開シンボル数は計 3 件です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum ScheduledMidiEvent {
    GmReset,
    Channel(MidiChannelEvent),
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct TimedSmfEvent {
    pub frame: u64,
    pub tick: u64,
    pub event: ScheduledMidiEvent,
}

#[derive(Clone, Debug)]
pub struct SmfTimeline {
    pub sample_rate: u32,
    pub total_ticks: u64,
    pub total_frames: u64,
    pub loop_info: SmfLoopInfo,
    pub events: Vec<TimedSmfEvent>,
}
```

## 関連定数・トレイト実装

- `ScheduledMidiEvent`：導出：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`。
- `TimedSmfEvent`：導出：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`。
- `SmfTimeline`：導出：`Clone`, `Debug`。

## API 一覧

これらの型は公開固有メソッドを持たない純粋データ型です。

- `ScheduledMidiEvent`：レンダリング順に整列済みの単一イベント（`GmReset` または `Channel(MidiChannelEvent)`）。
- `TimedSmfEvent`：確定サンプルフレーム位置（`frame`）、絶対 tick（`tick`）、および `event` の組。
- `SmfTimeline`：`sample_rate`、`total_ticks`、`total_frames`、`loop_info`、および整列済み `events` ベクタを保持するタイムライン全体。

コード例は [basic_usage](../../../examples/codec_smf/types/SmfTimelineTypes.md#basic_usage) を参照してください。

## 関連リンク

- [SmfTimelineBuilder](../SmfTimelineBuilder.md)
- [SmfLoopInfo](./SmfLoopInfo.md)
- [SmfEventTypes](./SmfEventTypes.md)
