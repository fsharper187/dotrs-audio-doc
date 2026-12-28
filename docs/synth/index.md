[仕様トップ](../index.md) > synth ｜ [このドメインのコード例一覧へ](../../examples/synth/index.md)

# synth — チップチューン音源・汎用シンセ・効果音生成

## 概要

5ch チップチューン音源（矩形波 2ch・三角波・ノイズ・1-bit DPCM）、ポリフォニック汎用シンセサイザ、決定論的ワンショット効果音生成、および [`AudioQuota`](../core/AudioQuota.md) 事前検証付き WAV エクスポートを提供します。

* **対象クレート：** `dotrs-audio`（再公開ファサード）および `dotrs-audio-synth`（本体、`#![no_std]`・`#![forbid(unsafe_code)]`・外部クレート依存ゼロ）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **再公開規則：**
  * `dotrs-audio-synth` の非 `seq` 公開シンボル（56 件）は `dotrs_audio::<Sym>`・`dotrs_audio::synth::<Sym>`・`dotrs_audio_synth::<Sym>` で公開されます。
  * `synth_bridge` の公開関数（10 件）は `dotrs_audio::<Sym>`・`dotrs_audio::synth::<Sym>`・`dotrs_audio::synth_bridge::<Sym>` で公開されます。
* **Feature 条件：**
  * `write_synth_wav_pcm16_file` / `write_synth_wav_f32_file` / `write_sfx_wav_pcm16_file` / `write_sfx_wav_f32_file` の 4 関数は `#[cfg(feature = "fs")]` が必須です（`default` Feature に含まれます）。
  * 上記以外の 62 シンボルは常時有効です（`default-features = false` でも利用できます）。

## 主役リファレンス一覧

| ページ | 主な公開シンボル | 概要 |
| :--- | :--- | :--- |
| [ChiptuneSynth](./ChiptuneSynth.md) | `ChiptuneSynth` | 5ch 統合チップチューン音源・ミキサ |
| [PulseVoice](./PulseVoice.md) | `PulseVoice` | デューティ比・スイープ・PolyBLEP 対応矩形波ボイス |
| [TriangleVoice](./TriangleVoice.md) | `TriangleVoice` | 32 ステップ階段三角波・連続三角波ボイス |
| [NoiseVoice](./NoiseVoice.md) | `NoiseVoice`, `NTSC_NOISE_PERIOD_TABLE` | 15-bit LFSR ノイズボイスと NTSC 周期テーブル |
| [DpcmVoice](./DpcmVoice.md) | `DpcmVoice`, `MAX_DPCM_BYTES`, `NTSC_DPCM_PERIOD_TABLE`, `encode_dpcm_1bit` | 1-bit DPCM サンプル再生ボイスとエンコーダ |
| [GeneralSynth](./GeneralSynth.md) | `GeneralSynth`, `DEFAULT_GENERAL_SYNTH_VOICES`, `MAX_GENERAL_SYNTH_VOICES` | ポリフォニック汎用シンセサイザ |
| [SynthVoice](./SynthVoice.md) | `SynthVoice` | オシレータ・ADSR・LFO・フィルタ統合単一ボイス |
| [SynthOscillator](./SynthOscillator.md) | `SynthOscillator` | 6 種波形・PWM・ノイズ内蔵オシレータ |
| [AdsrEnvelope](./AdsrEnvelope.md) | `AdsrEnvelope` | サンプルカウント基準の決定論 ADSR エンベロープ |
| [Lfo](./Lfo.md) | `Lfo`, `semitones_to_freq_ratio` | 遅延・フェードイン対応低周波発振器と半音比変換 |
| [BiquadFilter](./BiquadFilter.md) | `BiquadFilter` | RBJ 準拠 DF2T 双二次フィルタ |
| [SynthPatch](./SynthPatch.md) | `SynthPatch` | 汎用シンセ用パッチ定義構造体 |
| [SfxGenerator](./SfxGenerator.md) | `SfxGenerator`, `SfxPatchBuilder`, `MAX_SFX_RENDER_FRAMES`, `render_sfx_mono`, `render_sfx_interleaved`, `render_sfx_with_quota` | 決定論ワンショット効果音ビルダー・生成器・描画関数 |
| [SynthWavExport](./SynthWavExport.md) | `encode_synth_wav_pcm16`, `encode_synth_wav_f32`, `write_synth_wav_pcm16_file`, `write_synth_wav_f32_file`, `encode_sfx_wav_pcm16`, `encode_sfx_wav_f32`, `write_sfx_wav_pcm16_file`, `write_sfx_wav_f32_file` | クォータ検証付きシンセ／効果音 WAV エンコード・ファイル書き出し |

> [!NOTE]
> `docs/synth/types/` 配下の補助型ページ（[`SynthSource`](./types/SynthSource.md)、[`SynthError`](./types/SynthError.md)、[`PitchAndNote`](./types/PitchAndNote.md)、[`ChiptuneChannelMask`](./types/ChiptuneChannelMask.md)、[`MixModeAndChannel`](./types/MixModeAndChannel.md)、[`ChipEnvelopeAndSweep`](./types/ChipEnvelopeAndSweep.md)、[`VoiceModes`](./types/VoiceModes.md)、[`SynthWaveform`](./types/SynthWaveform.md)、[`AdsrTypes`](./types/AdsrTypes.md)、[`LfoAndPitchEnvTypes`](./types/LfoAndPitchEnvTypes.md)、[`BiquadTypes`](./types/BiquadTypes.md)、[`PatchTypes`](./types/PatchTypes.md)、[`SfxArchetype`](./types/SfxArchetype.md)）は、各主役ページ内のシグネチャリンクから直接遷移できます。

## 関連ドメインへのクロスリファレンス

* [AudioQuota](../core/AudioQuota.md) — `SynthWavExport`・`render_sfx_with_quota` の事前検証引数
* [CoreWavExport](../core/CoreWavExport.md) — 低レベル PCM/Float WAV エンコード群
* [AudioError](../core/types/AudioError.md) — `map_synth_error` の変換先およびブリッジ関数の戻り値
* [IntoAudioError](../core/types/IntoAudioError.md) — `SynthError` から `AudioError` への変換トレイト（`core` ドメイン所属）
* [AudioOutputStream](../output/AudioOutputStream.md) — `SynthSource` 実装や描画済み PCM を再生出力へ供給
* [AudioMixer](../mixer/AudioMixer.md) — `SynthPatch` やワンショット SE の統合ミキシング再生
* [ChiptuneSequencer](../sequencer/ChiptuneSequencer.md) — `ChiptuneSynth` / `ChiptuneChannelMask` を駆動する MML シーケンサ
* [SynthSequencer](../sequencer/SynthSequencer.md) — `GeneralSynth` / `SynthPatch` を駆動するポリフォニックシーケンサ
* [MmlParseError](../sequencer/types/MmlParseError.md) — `MmlParseError` / `map_mml_error`（`sequencer` ドメイン所属）
