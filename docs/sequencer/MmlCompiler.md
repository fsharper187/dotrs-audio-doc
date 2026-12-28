[仕様トップ](../index.md) > [sequencer](./index.md) > MmlCompiler ｜ [この型のコード例一覧へ](../../examples/sequencer/MmlCompiler.md)

# MmlCompiler

非再帰スタック方式（UTF-8 境界パニックの余地がない `&[u8]` 走査）の MML コンパイラ関数群です。`SequencerQuota` を直接指定する低レベル関数（`dotrs_audio_synth` 再エクスポート）と、`AudioQuota` を受け取る上位関数（`dotrs_audio::sequencer` 再エクスポート）の 4 関数を提供します。

* **再エクスポート：**
  * `dotrs_audio::{parse_mml_song, parse_mml_track}`（`dotrs_audio_synth` からも再エクスポート）
  * `dotrs_audio::{parse_mml_song_with_quota, parse_mml_song_detailed}`（`dotrs_audio::sequencer` からも再エクスポート）
* **定義元：** `crates/dotrs-audio-synth/src/seq/mml_compiler.rs`、`crates/dotrs-audio/src/sequencer.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 関連する補助型

* [`SongScore`](./SongScore.md) — マルチトラックコンパイル結果
* [`CompiledTrack`](./types/CompiledTrack.md) — 単一トラックコンパイル結果と `TrackTarget`
* [`SequencerQuota`](./types/SequencerQuota.md) — コンパイル上限設定と `quota_to_sequencer_quota`
* [`MmlParseError`](./types/MmlParseError.md) — 位置情報付き構文・上限超過エラーと `map_mml_error`
* [`AudioQuota`](../core/AudioQuota.md) / [`AudioError`](../core/types/AudioError.md) — 上位 API 用のクォータとエラー型

## 公開関数

### parse_mml_song

[コード例を見る](../../examples/sequencer/MmlCompiler.md#parse_mml_song)

```rust
pub fn parse_mml_song(
    mml: &str,
    quota: &SequencerQuota,
) -> Result<SongScore, MmlParseError>
```

マルチトラック MML テキストを解析し、全トラック終端整列・マスターループ開始点整列済みの [`SongScore`](./SongScore.md) を返します。トラックヘッダ未指定の記述は既定で `TrackTarget::ChiptunePulse1` へ割り当てられます。

* **エラー条件：** ソース長・トラック数・イベント数・リピートネスト深さ・反復回数の上限超過、または構文エラー時に [`MmlParseError`](./types/MmlParseError.md) を返します。

### parse_mml_track

[コード例を見る](../../examples/sequencer/MmlCompiler.md#parse_mml_track)

```rust
pub fn parse_mml_track(
    target: TrackTarget,
    mml: &str,
    quota: &SequencerQuota,
) -> Result<CompiledTrack, MmlParseError>
```

単一トラック用の MML テキストを指定 [`TrackTarget`](./types/CompiledTrack.md) 向けに解析し、[`CompiledTrack`](./types/CompiledTrack.md) を返します。`@ch` によるトラック切替は `UnknownTrackHeader` エラーになります。

### parse_mml_song_with_quota

[コード例を見る](../../examples/sequencer/MmlCompiler.md#parse_mml_song_with_quota)

```rust
pub fn parse_mml_song_with_quota(
    mml: &str,
    quota: &AudioQuota,
) -> Result<SongScore, AudioError>
```

[`AudioQuota`](../core/AudioQuota.md) の MML / シーケンサ上限 5 項目を [`quota_to_sequencer_quota`](./types/SequencerQuota.md#quota_to_sequencer_quota) で転写してコンパイルし、エラー時は [`map_mml_error`](./types/MmlParseError.md#map_mml_error) で [`AudioError`](../core/types/AudioError.md) へ変換します。

### parse_mml_song_detailed

[コード例を見る](../../examples/sequencer/MmlCompiler.md#parse_mml_song_detailed)

```rust
pub fn parse_mml_song_detailed(
    mml: &str,
    quota: &AudioQuota,
) -> Result<SongScore, MmlParseError>
```

[`AudioQuota`](../core/AudioQuota.md) を適用しつつ、エラー時は行・列・バイト位置を保持した [`MmlParseError`](./types/MmlParseError.md) をそのまま返します。

## サポート MML 文法要約

### トラックヘッダ（大文字小文字不問）

| 記述 | 割り当てターゲット |
| :--- | :--- |
| `P1:` / `P2:` | `ChiptunePulse1` / `ChiptunePulse2` |
| `TRI:` | `ChiptuneTriangle` |
| `NOISE:` | `ChiptuneNoise` |
| `DPCM:` | `ChiptuneDpcm` |
| `S1:` 〜 `S8:` | `SynthSlot(0)` 〜 `SynthSlot(7)` |

`@ch <ident>` によるトラック切替も可能です（単一トラックモードおよびリピート括弧内では使用不可）。

### 音符・休符・連符・コメント

* **音名：** `c` / `d` / `e` / `f` / `g` / `a` / `b`（変化記号 `+` / `#` / `-` / `=`）
* **数値音高：** `n<num>[,<len>]` または `n<num>%<ticks>`（ノイズ・DPCM は `0..=15`、その他は `0..=127`）
* **休符：** `r[<len>]`
* **音長：** 分母 `1..=192` または `%<ticks>`、付点 `.`（連続複数可）、タイ／スラー `&`
* **連符：** `{ <notes/rests/o/>/<> }<len>`（端数 tick は末尾要素へ加算）
* **コメント・区切り：** `;` 行コメント、`//` 行コメント、`|` 小節線区切り

### 基本指令とリピート

* **音域・移調：** `o<0..=8>`, `>`（オクターブ上）, `<`（オクターブ下）, `kt<-24..=24>`
* **テンポ・音長・ゲート・音量：** `t<20..=600>`, `l<len>`, `q<1..=8>`, `v<0..=15>`, `(`（音量 -1）, `)`（音量 +1）
* **マスターループ開始点：** `$`（同一トラックに複数指定すると `DuplicateMasterLoopPoint`）
* **リピート構文：** `[` / `:`（最終反復時スキップ） / `]N`（`N` 省略時は `2`、`0` はエラー）。ネスト深さと反復回数は [`SequencerQuota`](./types/SequencerQuota.md) で制限されます。

### `@` 拡張コマンド一覧

| コマンド | 範囲・書式 | 効果 |
| :--- | :--- | :--- |
| `@0`〜`@3` / `@d <0..=3>` | `0..=3` | パルス波デューティ比設定 |
| `@tempo <bpm>` | `20..=600` | 初期テンポまたは曲中テンポ変更 |
| `@ppqn <ppqn>` | `24..=960` | 4 分音符あたりの分解能設定 |
| `@ch <ident>` | 上記トラック識別子 | 対象トラック切替 |
| `@g <pct>` | `1..=100` | ゲート長パーセント指定 |
| `@w <wf>` | `0..=5` | 汎用シンセ波形設定 |
| `@ec <flag>` | `0` または `1` | ハードウェアエンベロープ固定音量フラグ |
| `@env <period>` | `0..=15` | ハードウェアエンベロープ減衰周期 |
| `@adsr <a>,<d>,<s>,<r>` | `a,d,r: 0..=65535`, `s: 0..=100` | 汎用シンセ ADSR（ms / %） |
| `@flt <mode>,<hz>,<q>` | `mode: 0..=3`, `hz,q: 0..=65535` | Biquad フィルタ設定（Q は 100 倍値） |
| `@pan <pan>` | `-100..=100` | ステレオパン |
| `@nm <mode>` | `0` または `1` | ノイズ短周期モード |
| `@dpcm <preset>,<delta>` | `preset: 0..=255`, `delta: 0..=127` | DPCM プリセット番号と初期デルタ値 |
| `@vib 0` / `@vib <d>,<p>,<dep>` | 各 `0..=65535` | ビブラート LFO（停止 / 遅延・周期・深さセント） |
| `@arp 0` / `@arp <s1>,<s2>[,<st>]` | `s1,s2: -48..=48`, `st: 1..=65535` | 高速アルペジオ（`st` 省略時は `(ppqn / 12).max(1)`） |
| `@dt <cents>` | `-200..=200` | デチューン（セント） |
| `@slide <cpt>` | `-200..=200` | ピッチスライド（セント / tick） |
