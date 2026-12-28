[仕様トップ](../../index.md) > [sequencer](../index.md) > SequencerQuota ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/SequencerQuota.md)

# SequencerQuota / quota_to_sequencer_quota

MML コンパイラおよび [`SongBuilder::compile`](../SongBuilder.md#compile) 実行時に適用するリソース上限設定（DoS 防御・決定論メモリ制御）と、[`AudioQuota`](../../core/AudioQuota.md) からの変換関数です。

* **再エクスポート：**
  * `dotrs_audio::SequencerQuota` / `dotrs_audio_synth::SequencerQuota`
  * `dotrs_audio::quota_to_sequencer_quota` / `dotrs_audio::sequencer::quota_to_sequencer_quota`
* **定義元：** `crates/dotrs-audio-synth/src/seq/quota.rs`（`SequencerQuota`）、`crates/dotrs-audio/src/sequencer.rs`（`quota_to_sequencer_quota`）
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct SequencerQuota { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
* **追加トレイト：** `Default`（`SequencerQuota::new()` を返却）

## 既定値一覧

| 項目 | 既定値 | 超過時エラー |
| :--- | :-: | :--- |
| `max_mml_source_bytes` | `262_144`（256 KiB） | `MmlErrorKind::SourceTooLarge` |
| `max_sequencer_tracks` | `16` | `MmlErrorKind::TooManyTracks` |
| `max_events_per_track` | `65_536` | `MmlErrorKind::TooManyEvents` |
| `max_mml_loop_depth` | `8` | `MmlErrorKind::LoopDepthExceeded` |
| `max_mml_loop_iterations` | `256` | `MmlErrorKind::LoopIterationsExceeded` |

## 関連する型

* [`MmlParseError`](./MmlParseError.md) — 上限超過時のエラー表現
* [`AudioQuota`](../../core/AudioQuota.md) — クレート上位層の統合クォータ設定
* [`MmlCompiler`](../MmlCompiler.md) / [`SongBuilder`](../SongBuilder.md) — クォータ適用先

## `SequencerQuota` 公開メソッド

### new

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#new)

```rust
pub const fn new() -> Self
```

上記の既定上限値で `SequencerQuota` を構築します。

### with_max_mml_source_bytes

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#with_max_mml_source_bytes)

```rust
pub const fn with_max_mml_source_bytes(mut self, max_mml_source_bytes: usize) -> Self
```

MML ソースの最大バイト数を設定します。

### with_max_sequencer_tracks

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#with_max_sequencer_tracks)

```rust
pub const fn with_max_sequencer_tracks(mut self, max_sequencer_tracks: usize) -> Self
```

シーケンサの最大トラック数を設定します。

### with_max_events_per_track

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#with_max_events_per_track)

```rust
pub const fn with_max_events_per_track(mut self, max_events_per_track: usize) -> Self
```

単一トラックあたりの最大イベント数を設定します。

### with_max_mml_loop_depth

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#with_max_mml_loop_depth)

```rust
pub const fn with_max_mml_loop_depth(mut self, max_mml_loop_depth: usize) -> Self
```

MML リピート構文 `[` / `]` の最大ネスト深さを設定します。

### with_max_mml_loop_iterations

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#with_max_mml_loop_iterations)

```rust
pub const fn with_max_mml_loop_iterations(mut self, max_mml_loop_iterations: u32) -> Self
```

単一リピート構文の最大反復回数を設定します。

### max_mml_source_bytes

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#max_mml_source_bytes)

```rust
pub const fn max_mml_source_bytes(&self) -> usize
```

MML ソースの最大バイト数を返します。

### max_sequencer_tracks

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#max_sequencer_tracks)

```rust
pub const fn max_sequencer_tracks(&self) -> usize
```

シーケンサの最大トラック数を返します。

### max_events_per_track

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#max_events_per_track)

```rust
pub const fn max_events_per_track(&self) -> usize
```

単一トラックあたりの最大イベント数を返します。

### max_mml_loop_depth

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#max_mml_loop_depth)

```rust
pub const fn max_mml_loop_depth(&self) -> usize
```

MML リピート構文の最大ネスト深さを返します。

### max_mml_loop_iterations

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#max_mml_loop_iterations)

```rust
pub const fn max_mml_loop_iterations(&self) -> u32
```

単一リピート構文の最大反復回数を返します。

## 公開変換関数

### quota_to_sequencer_quota

[コード例を見る](../../../examples/sequencer/types/SequencerQuota.md#quota_to_sequencer_quota)

```rust
pub const fn quota_to_sequencer_quota(quota: &AudioQuota) -> SequencerQuota
```

[`AudioQuota`](../../core/AudioQuota.md) の MML / シーケンサ上限 5 項目をそのまま転写して `SequencerQuota` を構築します。
