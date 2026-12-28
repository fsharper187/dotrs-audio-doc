[サンプル集トップ](../index.md) > synth ｜ [仕様リファレンスへ戻る](../../docs/synth/index.md)

# synth コード例一覧

各ページは `docs/synth/` の見出しアンカーと 1 対 1 で対応しています。すべてのコード例は Panic-Free・直接添字ゼロ・範囲スライスゼロで記述されています。

## 主役ページのコード例

| ページ | 主な収録シンボル | 仕様リファレンス |
| :--- | :--- | :--- |
| [ChiptuneSynth](./ChiptuneSynth.md) | `ChiptuneSynth` | [仕様](../../docs/synth/ChiptuneSynth.md) |
| [PulseVoice](./PulseVoice.md) | `PulseVoice` | [仕様](../../docs/synth/PulseVoice.md) |
| [TriangleVoice](./TriangleVoice.md) | `TriangleVoice` | [仕様](../../docs/synth/TriangleVoice.md) |
| [NoiseVoice](./NoiseVoice.md) | `NoiseVoice`, `NTSC_NOISE_PERIOD_TABLE` | [仕様](../../docs/synth/NoiseVoice.md) |
| [DpcmVoice](./DpcmVoice.md) | `DpcmVoice`, `MAX_DPCM_BYTES`, `NTSC_DPCM_PERIOD_TABLE`, `encode_dpcm_1bit` | [仕様](../../docs/synth/DpcmVoice.md) |
| [GeneralSynth](./GeneralSynth.md) | `GeneralSynth`, `DEFAULT_GENERAL_SYNTH_VOICES`, `MAX_GENERAL_SYNTH_VOICES` | [仕様](../../docs/synth/GeneralSynth.md) |
| [SynthVoice](./SynthVoice.md) | `SynthVoice` | [仕様](../../docs/synth/SynthVoice.md) |
| [SynthOscillator](./SynthOscillator.md) | `SynthOscillator` | [仕様](../../docs/synth/SynthOscillator.md) |
| [AdsrEnvelope](./AdsrEnvelope.md) | `AdsrEnvelope` | [仕様](../../docs/synth/AdsrEnvelope.md) |
| [Lfo](./Lfo.md) | `Lfo`, `semitones_to_freq_ratio` | [仕様](../../docs/synth/Lfo.md) |
| [BiquadFilter](./BiquadFilter.md) | `BiquadFilter` | [仕様](../../docs/synth/BiquadFilter.md) |
| [SynthPatch](./SynthPatch.md) | `SynthPatch` | [仕様](../../docs/synth/SynthPatch.md) |
| [SfxGenerator](./SfxGenerator.md) | `SfxGenerator`, `SfxPatchBuilder`, `MAX_SFX_RENDER_FRAMES`, `render_sfx_mono`, `render_sfx_interleaved`, `render_sfx_with_quota` | [仕様](../../docs/synth/SfxGenerator.md) |
| [SynthWavExport](./SynthWavExport.md) | `encode_synth_wav_pcm16`, `encode_synth_wav_f32`, `write_synth_wav_pcm16_file`, `write_synth_wav_f32_file`, `encode_sfx_wav_pcm16`, `encode_sfx_wav_f32`, `write_sfx_wav_pcm16_file`, `write_sfx_wav_f32_file` | [仕様](../../docs/synth/SynthWavExport.md) |

## 補助型ページのコード例

| ページ | 主な収録シンボル | 仕様リファレンス |
| :--- | :--- | :--- |
| [SynthSource](./types/SynthSource.md) | `SynthSource` | [仕様](../../docs/synth/types/SynthSource.md) |
| [SynthError](./types/SynthError.md) | `SynthError`, `SynthErrorKind`, `map_synth_error` | [仕様](../../docs/synth/types/SynthError.md) |
| [PitchAndNote](./types/PitchAndNote.md) | `Note`, `NoteName`, `Pitch`, `midi_to_hz`, `midi_cents_to_hz` | [仕様](../../docs/synth/types/PitchAndNote.md) |
| [ChiptuneChannelMask](./types/ChiptuneChannelMask.md) | `ChiptuneChannelMask` | [仕様](../../docs/synth/types/ChiptuneChannelMask.md) |
| [MixModeAndChannel](./types/MixModeAndChannel.md) | `MixMode`, `SynthChannel` | [仕様](../../docs/synth/types/MixModeAndChannel.md) |
| [ChipEnvelopeAndSweep](./types/ChipEnvelopeAndSweep.md) | `ChipEnvelope`, `GateLength`, `PitchSweep`, `SweepDirection`, `WaveformQuality` | [仕様](../../docs/synth/types/ChipEnvelopeAndSweep.md) |
| [VoiceModes](./types/VoiceModes.md) | `PulseDuty`, `NoiseMode` | [仕様](../../docs/synth/types/VoiceModes.md) |
| [SynthWaveform](./types/SynthWaveform.md) | `SynthWaveform` | [仕様](../../docs/synth/types/SynthWaveform.md) |
| [AdsrTypes](./types/AdsrTypes.md) | `AdsrConfig`, `AdsrStage`, `EnvelopeCurve`, `RetriggerMode` | [仕様](../../docs/synth/types/AdsrTypes.md) |
| [LfoAndPitchEnvTypes](./types/LfoAndPitchEnvTypes.md) | `LfoConfig`, `LfoWaveform`, `PitchEnvelope`, `PitchEnvelopeConfig` | [仕様](../../docs/synth/types/LfoAndPitchEnvTypes.md) |
| [BiquadTypes](./types/BiquadTypes.md) | `BiquadConfig`, `BiquadMode` | [仕様](../../docs/synth/types/BiquadTypes.md) |
| [PatchTypes](./types/PatchTypes.md) | `FilterSweepConfig`, `ModulationConfig` | [仕様](../../docs/synth/types/PatchTypes.md) |
| [SfxArchetype](./types/SfxArchetype.md) | `SfxArchetype` | [仕様](../../docs/synth/types/SfxArchetype.md) |
