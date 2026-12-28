[仕様トップ](../index.md) > [sequencer](./index.md) > SongScore ｜ [この型のコード例一覧へ](../../examples/sequencer/SongScore.md)

# SongScore

MML コンパイル（[`parse_mml_song`](./MmlCompiler.md#parse_mml_song)）および Rust ビルダ API（[`SongBuilder::compile`](./SongBuilder.md#compile)）から生成される、全トラック終端整列・マスターループ整列済みの共通マルチトラック中間表現です。[`ChiptuneSequencer`](./ChiptuneSequencer.md) と [`SynthSequencer`](./SynthSequencer.md) の両方がこの型をそのまま駆動できます。

* **再エクスポート：** `dotrs_audio::{SongScore, DEFAULT_BPM, MIN_BPM, MAX_BPM, DEFAULT_PPQN, MIN_PPQN, MAX_PPQN}`（`dotrs_audio_synth` からも同名で再エクスポート）
* **定義元：** `crates/dotrs-audio-synth/src/seq/score.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 公開定数

```rust
pub const DEFAULT_PPQN: u32 = 96;
pub const MIN_PPQN: u32 = 24;
pub const MAX_PPQN: u32 = 960;
pub const DEFAULT_BPM: u16 = 120;
pub const MIN_BPM: u16 = 20;
pub const MAX_BPM: u16 = 600;
```

| 定数名 | 型 | 値 | 説明 |
| :--- | :--- | :-: | :--- |
| `DEFAULT_PPQN` | `u32` | `96` | 4 分音符あたりの既定分解能（tick） |
| `MIN_PPQN` | `u32` | `24` | 最小許容分解能（tick） |
| `MAX_PPQN` | `u32` | `960` | 最大許容分解能（tick） |
| `DEFAULT_BPM` | `u16` | `120` | 既定テンポ（BPM） |
| `MIN_BPM` | `u16` | `20` | 最小許容テンポ（BPM） |
| `MAX_BPM` | `u16` | `600` | 最大許容テンポ（BPM） |

## 定義とトレイト実装

```rust
#[derive(Clone, Debug, PartialEq)]
pub struct SongScore { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`

## 関連する補助型

* [`CompiledTrack`](./types/CompiledTrack.md) — `tracks()` が返す単一トラック表現と `TrackTarget`
* [`SongBuilder`](./SongBuilder.md) — `SongScore` をプログラムから組み立てるビルダ
* [`MmlCompiler`](./MmlCompiler.md) — MML テキストから `SongScore` を生成する関数群
* [`ChiptuneSequencer`](./ChiptuneSequencer.md) / [`SynthSequencer`](./SynthSequencer.md) — `SongScore` を消費して音声化するシーケンサ

## 公開メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `ppqn` | `u32` | 4 分音符あたりの分解能を取得（`const fn`） | [例](../../examples/sequencer/SongScore.md#ppqn) |
| `initial_bpm` | `u16` | 初期テンポ（BPM）を取得（`const fn`） | [例](../../examples/sequencer/SongScore.md#initial_bpm) |
| `tracks` | `&[CompiledTrack]` | トラック一覧スライスを取得 | [例](../../examples/sequencer/SongScore.md#tracks) |
| `track_count` | `usize` | トラック数を取得 | [例](../../examples/sequencer/SongScore.md#track_count) |
| `total_ticks` | `u64` | 終端整列済みの総 tick 数を取得（`const fn`） | [例](../../examples/sequencer/SongScore.md#total_ticks) |
| `loop_start_tick` | `u64` | マスターループ開始 tick を取得（`const fn`） | [例](../../examples/sequencer/SongScore.md#loop_start_tick) |
| `has_loop_point` | `bool` | 明示的マスターループ開始点の有無を取得（`const fn`） | [例](../../examples/sequencer/SongScore.md#has_loop_point) |
| `has_chiptune_tracks` | `bool` | `ChiptuneSynth` 系トラックを含むか判定 | [例](../../examples/sequencer/SongScore.md#has_chiptune_tracks) |
| `has_synth_tracks` | `bool` | 汎用 `SynthSlot` トラックを含むか判定 | [例](../../examples/sequencer/SongScore.md#has_synth_tracks) |

## 公開メソッド

### ppqn

[コード例を見る](../../examples/sequencer/SongScore.md#ppqn)

```rust
pub const fn ppqn(&self) -> u32
```

4 分音符あたりの分解能（PPQN、`MIN_PPQN..=MAX_PPQN`）を返します。

### initial_bpm

[コード例を見る](../../examples/sequencer/SongScore.md#initial_bpm)

```rust
pub const fn initial_bpm(&self) -> u16
```

スコアの初期テンポ（BPM、`MIN_BPM..=MAX_BPM`）を返します。

### tracks

[コード例を見る](../../examples/sequencer/SongScore.md#tracks)

```rust
pub fn tracks(&self) -> &[CompiledTrack]
```

含まれる全 [`CompiledTrack`](./types/CompiledTrack.md) のスライスを返します。全トラックはスコア構築時に `total_ticks` へ終端整列されています。

### track_count

[コード例を見る](../../examples/sequencer/SongScore.md#track_count)

```rust
pub fn track_count(&self) -> usize
```

登録されているトラック数を返します。

### total_ticks

[コード例を見る](../../examples/sequencer/SongScore.md#total_ticks)

```rust
pub const fn total_ticks(&self) -> u64
```

全トラック終端整列後の楽曲総 tick 数を返します。

### loop_start_tick

[コード例を見る](../../examples/sequencer/SongScore.md#loop_start_tick)

```rust
pub const fn loop_start_tick(&self) -> u64
```

マスターループ開始 tick を返します。未指定または開始点が `total_ticks` 以上の場合は `0` になります。

### has_loop_point

[コード例を見る](../../examples/sequencer/SongScore.md#has_loop_point)

```rust
pub const fn has_loop_point(&self) -> bool
```

いずれかのトラックに明示的なマスターループ開始点（MML の `$` または `TrackBuilder::mark_loop_point`）が設定されていたかどうかを返します。

### has_chiptune_tracks

[コード例を見る](../../examples/sequencer/SongScore.md#has_chiptune_tracks)

```rust
pub fn has_chiptune_tracks(&self) -> bool
```

`TrackTarget::is_chiptune()` が `true` となるトラックが 1 つ以上含まれているかどうかを返します。WAV 書き出し関数（[`SequencerBridgeAndWav`](./SequencerBridgeAndWav.md)）でのシーケンサ自動選択にも使われます。

### has_synth_tracks

[コード例を見る](../../examples/sequencer/SongScore.md#has_synth_tracks)

```rust
pub fn has_synth_tracks(&self) -> bool
```

`TrackTarget::is_synth_slot()` が `true` となるトラックが 1 つ以上含まれているかどうかを返します。
