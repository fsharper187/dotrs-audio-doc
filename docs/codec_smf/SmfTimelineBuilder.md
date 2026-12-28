[仕様トップ](../index.md) > [codec_smf](./index.md) > SmfTimelineBuilder ｜ [この型のコード例一覧へ](../../examples/codec_smf/SmfTimelineBuilder.md)

# `SmfTimelineBuilder`

- クレート／公開経路：`dotrs_audio_codec::<fn>` / `dotrs_audio::codec::<fn>`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/timeline.rs`

SMF マルチトラックを決定論的にマージし、128-bit 整数演算のみでサンプルフレーム時刻付きタイムラインを構築する関数と、単一テンポでの tick からフレームへの変換補助関数を提供します。収録公開シンボル数は計 2 件です。

## 定義 / シグネチャ

本ページは自由関数群のため、各関数の完全シグネチャは下の API 一覧に記載しています。

## 関連定数・トレイト実装

- 同時 tick イベントの優先順序：
  1. `SetTempo`（優先度 0）
  2. GM System On（優先度 1）
  3. その他 Meta（優先度 2）
  4. `ControlChange` / `ProgramChange` / `PitchBend` / `ChannelPressure` / `PolyPressure`（優先度 3）
  5. `NoteOff`（優先度 4）
  6. `NoteOn`（優先度 5）
  7. `SysEx`（優先度 6）
  8. 同一優先度内は `track_idx` 昇順 → `seq`（出現順）昇順。
- ループタグ抽出：`CC 111`（最初の出現位置を開始点）または `"loopStart"` / `"loop_start"` / `"loopEnd"` / `"loop_end"` マーカー（大文字小文字不問、前後空白と NUL を除去）から `SmfLoopInfo` を構築します。

## API 一覧

### build_smf_timeline

- シグネチャ：`pub fn build_smf_timeline(smf: &SmfFile, sample_rate: u32, quota: &CodecQuota) -> CodecResult<SmfTimeline>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：マルチトラックを決定論的にマージし、128-bit 整数演算のみでサンプルフレーム時刻付き `SmfTimeline` を構築します。最終ノートオフ後のリリース余韻分として最大 `sample_rate / 4`（250 ms）をクォータ範囲内で加算します（超過時は余韻加算前のフレーム数を使用）。
- エラー条件：サンプルレート不正、累積 tick オーバーフロー、クォータ超過。
- [コード例へ](../../examples/codec_smf/SmfTimelineBuilder.md#build_smf_timeline)

### smf_tick_to_frame_single_tempo

- シグネチャ：`pub fn smf_tick_to_frame_single_tempo(division: SmfTimeDivision, tick: u64, tempo_us_per_qn: u32, sample_rate: u32) -> CodecResult<u64>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：絶対 tick を PPQN または SMPTE（`-24`、`-25`、`-29`［29.97 drop frame 係数 `1001 / 30000`］、`-30`）仕様に従い、単一テンポでサンプルフレームへ変換します。
- エラー条件：`tpqn == 0`、`ticks_per_frame == 0`、未対応の `fps_neg` は `CorruptHeader`、128-bit / `u64` オーバーフローは `ArithmeticOverflow`。
- [コード例へ](../../examples/codec_smf/SmfTimelineBuilder.md#smf_tick_to_frame_single_tempo)

## 関連リンク

- [SmfTimelineTypes](./types/SmfTimelineTypes.md)
- [SmfLoopInfo](./types/SmfLoopInfo.md)
- [SmfFileTypes](./types/SmfFileTypes.md)
