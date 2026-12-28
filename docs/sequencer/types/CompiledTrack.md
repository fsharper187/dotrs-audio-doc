[仕様トップ](../../index.md) > [sequencer](../index.md) > CompiledTrack ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/CompiledTrack.md)

# CompiledTrack / TrackTarget

[`SongScore`](../SongScore.md) に格納される単一トラック `CompiledTrack` と、その駆動先音源を示す `TrackTarget` のリファレンスです。

* **再エクスポート：** `dotrs_audio::{CompiledTrack, TrackTarget}` / `dotrs_audio_synth::{CompiledTrack, TrackTarget}`
* **定義元：** `crates/dotrs-audio-synth/src/seq/score.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 関連する型

* [`SongScore`](../SongScore.md) — `CompiledTrack` の集合
* [`TimedEvent` / `SeqEvent`](./SeqEvent.md) — トラック内イベント列
* [`SongBuilder` / `TrackBuilder`](../SongBuilder.md) — トラック構築ビルダ
* [`SynthSequencer`](../SynthSequencer.md) — `MAX_SYNTH_SEQ_SLOTS` 定数定義先

## `TrackTarget` 定義と公開メソッド

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Hash)]
pub enum TrackTarget {
    ChiptunePulse1,
    ChiptunePulse2,
    ChiptuneTriangle,
    ChiptuneNoise,
    ChiptuneDpcm,
    SynthSlot(u8),
}
```

### is_chiptune

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#is_chiptune)

```rust
pub const fn is_chiptune(self) -> bool
```

`SynthSlot` 以外の `ChiptuneSynth` 系ターゲットの場合に `true` を返します。

### is_synth_slot

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#is_synth_slot)

```rust
pub const fn is_synth_slot(self) -> bool
```

`SynthSlot` バリアントの場合に `true` を返します。

### synth_slot_index

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#synth_slot_index)

```rust
pub const fn synth_slot_index(self) -> Option<usize>
```

`SynthSlot(slot)` かつ `(slot as usize) < MAX_SYNTH_SEQ_SLOTS`（`8`）の場合に `Some(slot as usize)` を返します。それ以外は `None` を返します。

## `CompiledTrack` 定義と公開メソッド

```rust
#[derive(Clone, Debug, PartialEq)]
pub struct CompiledTrack { /* 内部フィールド非公開 */ }
```

### from_parts

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#from_parts)

```rust
pub fn from_parts(
    target: TrackTarget,
    events: Vec<TimedEvent>,
    total_ticks: u64,
    loop_start_tick: Option<u64>,
) -> Self
```

各構成要素から `CompiledTrack` を直接構築します。`SongBuilder::add_compiled_track` 経由でスコアへ組み込めます。

### target

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#target)

```rust
pub const fn target(&self) -> TrackTarget
```

割り当て先の `TrackTarget` を返します。

### events

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#events)

```rust
pub fn events(&self) -> &[TimedEvent]
```

タイムスタンプ付きイベント一覧のスライスを返します。

### total_ticks

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#total_ticks)

```rust
pub const fn total_ticks(&self) -> u64
```

トラックの総 tick 数を返します。

### loop_start_tick

[コード例を見る](../../../examples/sequencer/types/CompiledTrack.md#loop_start_tick)

```rust
pub const fn loop_start_tick(&self) -> Option<u64>
```

マスターループ開始 tick（未指定時は `None`）を返します。
