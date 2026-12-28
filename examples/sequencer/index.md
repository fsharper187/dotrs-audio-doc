[サンプル集トップ](../index.md) > sequencer ｜ [仕様リファレンスへ戻る](../../docs/sequencer/index.md)

# sequencer コード例一覧

`sequencer` ドメインの全公開 API に対する Panic-Free 最小コード例集です。すべてのコードブロックは `#![forbid(unsafe_code)]`・直接添字ゼロ・範囲スライスゼロ・`unwrap` ゼロで記述しています。ライセンスは **`MITNC-1.0 OR Commercial`** です。

## 主役ページ

* [ChiptuneSequencer](./ChiptuneSequencer.md) — `ChiptuneSequencer` 固有 29 メソッド＋`SynthSource` 4 メソッド
* [SynthSequencer](./SynthSequencer.md) — `SynthSequencer` 固有 27 メソッド＋`SynthSource` 4 メソッド＋`MAX_SYNTH_SEQ_SLOTS`
* [SongScore](./SongScore.md) — `SongScore` 9 メソッド＋BPM/PPQN 定数群
* [SongBuilder](./SongBuilder.md) — `SongBuilder` 6 メソッド＋`TrackBuilder` 21 メソッド
* [MmlCompiler](./MmlCompiler.md) — `parse_mml_song` / `parse_mml_track` / `parse_mml_song_with_quota` / `parse_mml_song_detailed`
* [SequencerBridgeAndWav](./SequencerBridgeAndWav.md) — ストリーム直送 4 関数＋WAV 出力 4 関数

## 補助型ページ（`types/`）

* [SequencerQuota](./types/SequencerQuota.md) — `SequencerQuota` 11 メソッド＋`quota_to_sequencer_quota`
* [MmlParseError](./types/MmlParseError.md) — `MmlErrorKind` / `MmlParseError`＋`map_mml_error`
* [SequencerLoopMode](./types/SequencerLoopMode.md) — ループ動作モードの最小例
* [SequencerState](./types/SequencerState.md) — 再生状態分岐の最小例
* [CompiledTrack](./types/CompiledTrack.md) — `TrackTarget` / `CompiledTrack`
* [SeqEvent](./types/SeqEvent.md) — `SeqEvent` / `TimedEvent`
* [NotePitch](./types/NotePitch.md) — `NotePitch` 全 4 バリアント
