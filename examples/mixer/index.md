[サンプル集トップ](../index.md) > mixer ｜ [仕様リファレンスへ戻る](../../docs/mixer/index.md)

# `mixer` ドメイン コード例一覧

リアルタイムミキサー層（`dotrs_audio::mixer`）の各型・関数の最小・安全なコード例集です。すべてのコード例は `#![forbid(unsafe_code)]`・Panic-Free・直接添字ゼロ・範囲スライスゼロの方針で記述されています。

* **ライセンス：** `MITNC-1.0 OR Commercial`

## 主役コード例ページ

| ページ | 概要 | 仕様書 |
| :--- | :--- | :--- |
| [`AudioMixer`](./AudioMixer.md) | ミキサー構築・パッチ／クリップ登録・発音制御・BGM シーケンサ・出力ストリーム直送・描画・`SynthSource` 実装例 | [仕様](../../docs/mixer/AudioMixer.md) |
| [`AudioMixerOptions`](./AudioMixerOptions.md) | 構築オプションの各ビルダーメソッド・ゲッタ使用例 | [仕様](../../docs/mixer/AudioMixerOptions.md) |
| [`MixerCommandQueue`](./MixerCommandQueue.md) | ロックフリー SPSC コマンドリングの生成・受信・送信・状態監視例 | [仕様](../../docs/mixer/MixerCommandQueue.md) |
| [`PcmClip`](./PcmClip.md) | `f32` / `i16` / `SynthPatch` からのクリップ生成とメタ情報取得例 | [仕様](../../docs/mixer/PcmClip.md) |
| [`MasterLimiter`](./MasterLimiter.md) | ステレオリンク・ピークリミッタ構築・設定変更・フレーム処理例 | [仕様](../../docs/mixer/MasterLimiter.md) |
| [`MixerWavExport`](./MixerWavExport.md) | 16-bit LPCM / 32-bit IEEE Float WAV エンコードおよびファイル書き出し例 | [仕様](../../docs/mixer/MixerWavExport.md) |

## 補助型（`types/`）コード例

各補助型ページのコード例は、対応する主役仕様ページの「関連する補助型」または以下のリンクから直接参照できます。

* [`MixerBus`](./types/MixerBus.md) / [`BusConfig`](./types/BusConfig.md) / [`PanLaw`](./types/PanLaw.md)
* [`ClipId`](./types/ClipId.md) / [`LoopMode`](./types/LoopMode.md) / [`PatchId`](./types/PatchId.md)
* [`VoiceHandle`](./types/VoiceHandle.md) / [`VoicePlayParams`](./types/VoicePlayParams.md) / [`VoiceStealPolicy`](./types/VoiceStealPolicy.md)
* [`MixerCommand`](./types/MixerCommand.md) / [`MasterLimiterTypes`](./types/MasterLimiterTypes.md)
