[仕様トップ](../../index.md) > [sequencer](../index.md) > MmlParseError ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/MmlParseError.md)

# MmlParseError / MmlErrorKind / map_mml_error

MML 構文解析および [`SongBuilder::compile`](../SongBuilder.md#compile) 実行時に発生する位置情報付きエラー型 `MmlParseError`、全 19 種別を表す `MmlErrorKind`、および [`AudioError`](../../core/types/AudioError.md) への変換関数 `map_mml_error` です。

* **再エクスポート：**
  * `dotrs_audio::{MmlParseError, MmlErrorKind}` / `dotrs_audio_synth::{MmlParseError, MmlErrorKind}`
  * `dotrs_audio::map_mml_error` / `dotrs_audio::synth_bridge::map_mml_error`
* **定義元：** `crates/dotrs-audio-synth/src/seq/quota.rs`、`crates/dotrs-audio/src/synth_bridge.rs`（`map_mml_error`）
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 関連する型

* [`SequencerQuota`](./SequencerQuota.md) — 上限超過判定対象の設定型
* [`SynthError`](../../synth/types/SynthError.md) — `to_synth_error` の変換先
* [`AudioError`](../../core/types/AudioError.md) / [`IntoAudioError`](../../core/types/IntoAudioError.md) — `map_mml_error` の変換先

## `MmlErrorKind` 定義と全 19 バリアント

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum MmlErrorKind {
    ArithmeticOverflow,
    DuplicateMasterLoopPoint,
    EmptySource,
    EmptyTuplet,
    InvalidNoteLength,
    InvalidNumber,
    InvalidOctave,
    InvalidParameter,
    InvalidTempo,
    LoopDepthExceeded,
    LoopIterationsExceeded,
    SourceTooLarge,
    TooManyEvents,
    TooManyTracks,
    UnclosedRepeatBracket,
    UnclosedTuplet,
    UnexpectedByte,
    UnknownTrackHeader,
    UnmatchedRepeatEnd,
}
```

* **トレイト実装：** `core::fmt::Display`（`default_message` を出力）

| バリアント | 上限超過 | 既定メッセージ概要 |
| :--- | :-: | :--- |
| `ArithmeticOverflow` | いいえ | 数値計算の桁あふれ |
| `DuplicateMasterLoopPoint` | いいえ | 同一トラック内の `$` 重複指定 |
| `EmptySource` | いいえ | ソースまたは楽曲イベントが空 |
| `EmptyTuplet` | いいえ | 空の連符ブロック `{}` |
| `InvalidNoteLength` | いいえ | 音長指定不正（`0` / `>192` 等） |
| `InvalidNumber` | いいえ | 数値リテラル不正・桁あふれ |
| `InvalidOctave` | いいえ | オクターブ範囲外（`0..=8` 外） |
| `InvalidParameter` | いいえ | コマンドパラメータ不正 |
| `InvalidTempo` | いいえ | テンポ範囲外（`20..=600` 外） |
| `LoopDepthExceeded` | はい | リピートネスト深さ上限超過 |
| `LoopIterationsExceeded` | はい | リピート反復回数上限超過 |
| `SourceTooLarge` | はい | ソースバイト数上限超過 |
| `TooManyEvents` | はい | トラックイベント数上限超過 |
| `TooManyTracks` | はい | トラック数上限超過 |
| `UnclosedRepeatBracket` | いいえ | 未閉じ `[` |
| `UnclosedTuplet` | いいえ | 未閉じ `{` |
| `UnexpectedByte` | いいえ | 予期しない文字 |
| `UnknownTrackHeader` | いいえ | 未知のトラックヘッダ |
| `UnmatchedRepeatEnd` | いいえ | 対応 `[` のない `]` |

### default_message

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#default_message)

```rust
pub const fn default_message(self) -> &'static str
```

エラー種別に対応する既定の日本語エラーメッセージを返します。

### mmlerrorkind_is_limit_exceeded

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#mmlerrorkind_is_limit_exceeded)

```rust
pub const fn is_limit_exceeded(self) -> bool
```

`SourceTooLarge` / `TooManyTracks` / `TooManyEvents` / `LoopDepthExceeded` / `LoopIterationsExceeded` のいずれかの場合に `true` を返します。

## `MmlParseError` 定義と公開メソッド

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct MmlParseError {
    pub kind: MmlErrorKind,
    pub track_index: usize,
    pub line: u32,
    pub column: u32,
    pub byte_offset: usize,
}
```

* **トレイト実装：** `core::fmt::Display`（`"<message> (track=<n>, line=<l>, column=<c>, offset=<o>)"` 形式で出力）

### new

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#new)

```rust
pub const fn new(
    kind: MmlErrorKind,
    track_index: usize,
    line: u32,
    column: u32,
    byte_offset: usize,
) -> Self
```

位置情報付きの `MmlParseError` を構築します。

### kind

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#kind)

```rust
pub const fn kind(&self) -> MmlErrorKind
```

エラー種別を返します。

### track_index

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#track_index)

```rust
pub const fn track_index(&self) -> usize
```

発生トラック番号（0 始まり）を返します。

### line

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#line)

```rust
pub const fn line(&self) -> u32
```

1 始まりの行番号を返します。

### column

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#column)

```rust
pub const fn column(&self) -> u32
```

1 始まりの列番号を返します。

### byte_offset

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#byte_offset)

```rust
pub const fn byte_offset(&self) -> usize
```

0 始まりのバイトオフセットを返します。

### mmlparseerror_is_limit_exceeded

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#mmlparseerror_is_limit_exceeded)

```rust
pub const fn is_limit_exceeded(&self) -> bool
```

`self.kind.is_limit_exceeded()` を返します。

### to_synth_error

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#to_synth_error)

```rust
pub const fn to_synth_error(self) -> SynthError
```

上限超過系は `SynthErrorKind::SequencerLimitExceeded`、構文系は `SynthErrorKind::MmlSyntaxError` として [`SynthError`](../../synth/types/SynthError.md) へ変換します（元の日本語メッセージを保持）。

## 公開変換関数

### map_mml_error

[コード例を見る](../../../examples/sequencer/types/MmlParseError.md#map_mml_error)

```rust
pub const fn map_mml_error(err: MmlParseError) -> AudioError
```

上限超過系は `AudioErrorKind::SequencerLimitExceeded`、構文系は `AudioErrorKind::MmlSyntaxError` として、元の日本語メッセージを保持した [`AudioError`](../../core/types/AudioError.md) へ変換します。`MmlParseError` には [`IntoAudioError`](../../core/types/IntoAudioError.md) も実装されています。
