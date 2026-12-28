[仕様トップ](../../index.md) > [codec_smf](../index.md) > SmfFileTypes ｜ [この型のコード例一覧へ](../../../examples/codec_smf/types/SmfFileTypes.md)

# `SmfFileTypes`

- クレート／公開経路：`dotrs_audio_codec::{SmfFile, SmfFormat, SmfTimeDivision, SmfTrack}` / `dotrs_audio::codec::{SmfFile, SmfFormat, SmfTimeDivision, SmfTrack}`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/events.rs`

SMF ファイル全体とトラック・フォーマット種別・タイムディビジョンを表すデータ型群です。収録公開シンボル数は計 4 件です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SmfFormat {
    Format0,
    Format1,
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SmfTimeDivision {
    TicksPerQuarter(u16),
    Smpte { fps_neg: i8, ticks_per_frame: u8 },
}

#[derive(Clone, Debug, Default, Eq, PartialEq)]
pub struct SmfTrack {
    pub events: Vec<SmfTrackEvent>,
}

#[derive(Clone, Debug, Eq, PartialEq)]
pub struct SmfFile {
    pub format: SmfFormat,
    pub division: SmfTimeDivision,
    pub tracks: Vec<SmfTrack>,
}
```

## 関連定数・トレイト実装

- `SmfFormat`：`Format0`（単一トラック形式）、`Format1`（同時演奏マルチトラック形式）。導出：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`。
- `SmfTimeDivision`：`TicksPerQuarter(u16)`（PPQN / TPQN）、`Smpte { fps_neg: i8, ticks_per_frame: u8 }`（`fps_neg` は `-24`、`-25`、`-29`、`-30` のいずれか）。導出：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`。
- `SmfTrack`：導出：`Clone`, `Debug`, `Default`, `Eq`, `PartialEq`。
- `SmfFile`：導出：`Clone`, `Debug`, `Eq`, `PartialEq`。

## API 一覧

### smffile_new

- 対象型：`SmfFile`
- シグネチャ：`pub const fn new(format: SmfFormat, division: SmfTimeDivision) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：指定したフォーマット・タイムディビジョンで空の `SmfFile` を構築します。
- [コード例へ](../../../examples/codec_smf/types/SmfFileTypes.md#smffile_new)

### smftrack_new

- 対象型：`SmfTrack`
- シグネチャ：`pub const fn new() -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：空の `SmfTrack` を構築します。
- [コード例へ](../../../examples/codec_smf/types/SmfFileTypes.md#smftrack_new)

### smftrack_push

- 対象型：`SmfTrack`
- シグネチャ：`pub fn push(&mut self, event: SmfTrackEvent)`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：トラックのイベント列末尾へ `event` を追加します。
- [コード例へ](../../../examples/codec_smf/types/SmfFileTypes.md#smftrack_push)

## 関連リンク

- [SmfEventTypes](./SmfEventTypes.md)
- [SmfParserAndWriter](../SmfParserAndWriter.md)
- [SmfTimelineBuilder](../SmfTimelineBuilder.md)
- [SmfDecoder](../SmfDecoder.md)
