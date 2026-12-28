[サンプル集トップ](../index.md) > core ｜ [仕様リファレンスへ戻る](../../docs/core/index.md)

# core ドメイン コード例一覧

`core` ドメインの全公開 API に対する Panic-Free・添字ゼロ・`#![no_std]` 準拠のコード例集です。

- **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

## 主役ページのコード例

| ページ | 内容 |
| :--- | :--- |
| [PcmFormat](./PcmFormat.md) | フォーマット生成・プリセット・フレームバイト数・`i16`/`f32` 変換 |
| [PcmRingBuffer](./PcmRingBuffer.md) | SPSC リングバッファの確保・容量確認・読み書き・クリア |
| [AudioQuota](./AudioQuota.md) | 全 16 上限のビルダー・ゲッター・バリデータ（全 49 メソッド） |
| [StreamingResampler](./StreamingResampler.md) | Q32.32 固定小数点リサンプラとチャンネル変換 |
| [DeclickAttenuator](./DeclickAttenuator.md) | アンダーラン線形フェードアウト減衰・リセット・再構成 |
| [SampleSanitizer](./SampleSanitizer.md) | 単一・スライス単位の `NaN` / `±Inf` / `-0.0` 正規化とクランプ |
| [CoreWavExport](./CoreWavExport.md) | 16-bit LPCM / 32-bit IEEE Float WAV バイト列生成とファイル出力 |

## 補助型ページのコード例

- [SampleFormat](./types/SampleFormat.md) — `SampleFormat::bytes_per_sample`
- [AudioError](./types/AudioError.md) — `AudioErrorKind::default_message` と `AudioError` 生成・参照
- [IntoAudioError](./types/IntoAudioError.md) — `AudioError` / `SynthError` / `MmlParseError` の統一変換
