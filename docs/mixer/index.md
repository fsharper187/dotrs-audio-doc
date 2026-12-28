[仕様トップ](../index.md) > mixer ｜ [このドメインのコード例一覧へ](../../examples/mixer/index.md)

# `mixer` ドメイン

`mixer` ドメインは、`dotrs-audio` における高水準リアルタイムミキサー層です。4 バス（`Master` / `Bgm` / `Sfx` / `Ui`）、シンセ／PCM クリップボイスプール、優先度付きボイススチール、ロックフリー SPSC コマンドリング、統合 `ChiptuneSynth` / `GeneralSynth`、BGM シーケンサスロット、ステレオリンク・ピークリミッタ＋ソフトクリッパ、出力ストリーム直送、オフライン WAV 書き出しを提供します。

* **再エクスポート元：** `dotrs_audio::*` / `dotrs_audio::mixer::*`
* **定義元：** `crates/dotrs-audio/src/mixer/`
* **必要な Cargo Feature：** 基本はなし（常時有効）。ファイル書き出し関数（`write_mixer_wav_pcm16_file`, `write_mixer_wav_f32_file`）のみ `fs` Feature が必要。
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> `mixer` ドメインの補助値型・列挙型・識別子（`MixerBus`, `BusConfig`, `PanLaw`, `stereo_pan_gains`, `ClipId`, `LoopMode`, `LoopRange`, `PatchId`, `VoiceHandle`, `VoicePlayParams`, `VoiceStealPolicy`, `MixerCommand`, `MasterLimiterConfig`, `SoftClipMode`）の個別リファレンスは `types/` 配下の 11 ページに配置しています。各主役ページの「関連する補助型」セクションから遷移できます。

## 主役リファレンス一覧

| ページ | 収録公開シンボル | 概要 | Feature 条件 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| [`AudioMixer`](./AudioMixer.md) | `AudioMixer` | 4 バス・ボイスプール・SPSC 消費・BGM シーケンサ・出力直送・マスター保護を統合するミキサー本体 | 常時有効 | [例](../../examples/mixer/AudioMixer.md) |
| [`AudioMixerOptions`](./AudioMixerOptions.md) | `AudioMixerOptions` | サンプルレート・ボイス数・リング容量・スチール方針・パン則・リミッタ・デバイス／再接続設定 | 常時有効 | [例](../../examples/mixer/AudioMixerOptions.md) |
| [`MixerCommandQueue`](./MixerCommandQueue.md) | `MixerCommandQueue`, `MixerCommandSender` | 固定長 4 ワードパケットを `AtomicU64` リングで受け渡すロックフリー SPSC コマンドキューと単一生産者送信端 | 常時有効 | [例](../../examples/mixer/MixerCommandQueue.md) |
| [`PcmClip`](./PcmClip.md) | `PcmClip` | `Arc<[f32]>` 共有不変・クォータ検証・サニタイズ済みの PCM オーディオクリップ | 常時有効 | [例](../../examples/mixer/PcmClip.md) |
| [`MasterLimiter`](./MasterLimiter.md) | `MasterLimiter` | 定位を崩さないステレオリンク包絡線ピークリミッタ＋ソフトクリッパ保護段 | 常時有効 | [例](../../examples/mixer/MasterLimiter.md) |
| [`MixerWavExport`](./MixerWavExport.md) | `encode_mixer_wav_pcm16`, `encode_mixer_wav_f32`, `write_mixer_wav_pcm16_file`, `write_mixer_wav_f32_file` | ミキサー出力を 16-bit LPCM / 32-bit IEEE Float WAVE へ決定論エンコード・ファイル書き出し | 一部 `feature = "fs"` | [例](../../examples/mixer/MixerWavExport.md) |

## 他ドメインとの連携

* **基盤 (`core`)：** [`PcmFormat`](../core/PcmFormat.md) / [`AudioQuota`](../core/AudioQuota.md) / [`SampleSanitizer`](../core/SampleSanitizer.md) / [`CoreWavExport`](../core/CoreWavExport.md) / [`AudioError`](../core/types/AudioError.md)
* **出力・デバイス (`output` / `device`)：** [`AudioOutputStream`](../output/AudioOutputStream.md) / [`AudioOutputOptions`](../output/AudioOutputOptions.md) / [`ShareMode`](../output/types/ShareMode.md) / [`DeviceSelector`](../device/DeviceSelector.md) / [`ReconnectPolicy`](../device/ReconnectPolicy.md) / [`AudioDeviceId`](../device/types/AudioDeviceId.md)
* **音源・シーケンサ (`synth` / `sequencer`)：** [`ChiptuneSynth`](../synth/ChiptuneSynth.md) / [`GeneralSynth`](../synth/GeneralSynth.md) / [`SynthPatch`](../synth/SynthPatch.md) / [`SynthSource`](../synth/types/SynthSource.md) / [`ChiptuneSequencer`](../sequencer/ChiptuneSequencer.md) / [`SynthSequencer`](../sequencer/SynthSequencer.md) / [`SongScore`](../sequencer/SongScore.md)
