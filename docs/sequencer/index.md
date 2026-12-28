[仕様トップ](../index.md) > sequencer ｜ [このドメインのコード例一覧へ](../../examples/sequencer/index.md)

# sequencer ドメイン

`sequencer` ドメインは、非再帰 MML コンパイラ、Rust ビルダ API（`SongBuilder` / `TrackBuilder`）、共通中間表現 `SongScore`、Q32.32 固定小数点サンプル精度で駆動される 2 種のシーケンサ（`ChiptuneSequencer` / `SynthSequencer`）、および `AudioOutputStream` 直送・オフライン WAV 書き出しブリッジを提供します。すべての公開 API は `#![no_std]`（`alloc` 使用）および `#![forbid(unsafe_code)]` で設計されており、ライセンスは **`MITNC-1.0 OR Commercial`** のデュアルライセンスです。

## Feature 条件

* **常時有効：** コンパイラ、ビルダ、スコア、両シーケンサ、`quota_to_sequencer_quota`、`parse_mml_song_with_quota`、`parse_mml_song_detailed`、ストリーム描画ブリッジ、`encode_mml_wav_pcm16`、`encode_mml_wav_f32`
* **`#[cfg(feature = "fs")]`：** `write_mml_wav_pcm16_file`、`write_mml_wav_f32_file`

## 主役 API 一覧

| ページ | 主な公開シンボル | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| [ChiptuneSequencer](./ChiptuneSequencer.md) | `ChiptuneSequencer` | 5ch `ChiptuneSynth` を Q32.32 サンプル精度で駆動するシーケンサ | [例](../../examples/sequencer/ChiptuneSequencer.md) |
| [SynthSequencer](./SynthSequencer.md) | `SynthSequencer`, `MAX_SYNTH_SEQ_SLOTS` | 最大 8 スロットの汎用 `SynthVoice` を駆動するシーケンサ | [例](../../examples/sequencer/SynthSequencer.md) |
| [SongScore](./SongScore.md) | `SongScore`, `DEFAULT_BPM`, `MIN_BPM`, `MAX_BPM`, `DEFAULT_PPQN`, `MIN_PPQN`, `MAX_PPQN` | 終端整列・マスターループ整列済みの共通マルチトラック中間表現と定数群 | [例](../../examples/sequencer/SongScore.md) |
| [SongBuilder](./SongBuilder.md) | `SongBuilder`, `TrackBuilder` | Rust コードから直接シーケンスを構築するビルダ API | [例](../../examples/sequencer/SongBuilder.md) |
| [MmlCompiler](./MmlCompiler.md) | `parse_mml_song`, `parse_mml_track`, `parse_mml_song_with_quota`, `parse_mml_song_detailed` | 非再帰スタック方式の MML コンパイラ関数群と文法仕様 | [例](../../examples/sequencer/MmlCompiler.md) |
| [SequencerBridgeAndWav](./SequencerBridgeAndWav.md) | `render_chiptune_sequencer_to_stream`, `fill_stream_from_chiptune_sequencer`, `render_synth_sequencer_to_stream`, `fill_stream_from_synth_sequencer`, `encode_mml_wav_pcm16`, `encode_mml_wav_f32`, `write_mml_wav_pcm16_file`, `write_mml_wav_f32_file` | ゼロアロケーションのストリーム直送・オフライン WAV エンコード／ファイル出力 | [例](../../examples/sequencer/SequencerBridgeAndWav.md) |

> [!NOTE]
> **補助型（`types/` 配下）について**
> シーケンサ制御・MML クォータ・エラー表現・トラック構造・イベント・音高を表す補助型ページは、`types/` サブディレクトリに配置しています。各主役ページの「関連する補助型」節または以下から直接参照できます。
>
> * [SequencerQuota](./types/SequencerQuota.md) — `SequencerQuota`, `quota_to_sequencer_quota`
> * [MmlParseError](./types/MmlParseError.md) — `MmlParseError`, `MmlErrorKind`, `map_mml_error`
> * [SequencerLoopMode](./types/SequencerLoopMode.md) — `SequencerLoopMode`
> * [SequencerState](./types/SequencerState.md) — `SequencerState`
> * [CompiledTrack](./types/CompiledTrack.md) — `CompiledTrack`, `TrackTarget`
> * [SeqEvent](./types/SeqEvent.md) — `SeqEvent`, `TimedEvent`
> * [NotePitch](./types/NotePitch.md) — `NotePitch`

## 他ドメインとの連携

* **音源・エラー・トレイト：** [ChiptuneSynth](../synth/ChiptuneSynth.md) / [SynthVoice](../synth/SynthVoice.md) / [SynthSource](../synth/types/SynthSource.md) / [SynthError](../synth/types/SynthError.md) / [ChiptuneChannelMask](../synth/types/ChiptuneChannelMask.md)
* **コア基盤・クォータ：** [AudioQuota](../core/AudioQuota.md) / [PcmFormat](../core/PcmFormat.md) / [CoreWavExport](../core/CoreWavExport.md) / [AudioError](../core/types/AudioError.md) / [IntoAudioError](../core/types/IntoAudioError.md)
* **出力ストリーム：** [AudioOutputStream](../output/AudioOutputStream.md) / [AudioOutputOptions](../output/AudioOutputOptions.md) / [StreamState](../output/types/StreamState.md)
* **ミキサー統合：** [AudioMixer](../mixer/AudioMixer.md) / [AudioMixerOptions](../mixer/AudioMixerOptions.md) / [MixerCommandQueue](../mixer/MixerCommandQueue.md)
