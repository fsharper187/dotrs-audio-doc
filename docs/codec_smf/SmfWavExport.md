[仕様トップ](../index.md) > [codec_smf](./index.md) > SmfWavExport ｜ [この型のコード例一覧へ](../../examples/codec_smf/SmfWavExport.md)

# `SmfWavExport`

- クレート／公開経路：`dotrs_audio::codec::<fn>`（`codec_bridge_smf.rs` が提供する統合ファサード関数群。`dotrs-audio-codec` 側には存在しません）
- Feature 条件：`dotrs-audio` の `codec-smf`（内部で `codec`・`synth`・`dotrs-audio-codec/smf` を有効化）。ファイル書き出し関数は加えて `fs` Feature が必要。
- 定義元：`crates/dotrs-audio/src/codec_bridge_smf.rs`

SMF（`.mid`）バイト列・ファイルを内蔵シンセサイザでレンダリングし、WAVE バイト列または `.wav` ファイルへオフライン変換する関数群です。収録公開シンボル数は計 4 件です。

> [!IMPORTANT]
> **Feature 依存関係**
> `dotrs-audio-codec` の `smf` Feature は `dep:dotrs-audio-synth` を有効化します。`dotrs-audio` の `codec-smf` Feature は内部で `codec`・`synth`・`dotrs-audio-codec/smf` を有効化します。

## 定義 / シグネチャ

本ページは自由関数群のため、各関数の完全シグネチャは下の API 一覧に記載しています。

## 関連定数・トレイト実装

- `AudioQuota` / `AudioError` / WAVE 出力関数は [`core` ドメイン](../core/index.md) の提供機能を利用します。
- `SmfDecodeOptions` は [`types/SmfDecodeOptions.md`](./types/SmfDecodeOptions.md) を参照してください。

## API 一覧

### encode_smf_to_wav_pcm16

- 公開経路：`dotrs_audio::codec::encode_smf_to_wav_pcm16`
- シグネチャ：`pub fn encode_smf_to_wav_pcm16(smf_data: &[u8], options: &SmfDecodeOptions, quota: &AudioQuota) -> Result<Vec<u8>, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`.mid` バイト列を指定オプションでレンダリングし、16-bit LPCM WAVE バイト列へオフライン変換します。
- [コード例へ](../../examples/codec_smf/SmfWavExport.md#encode_smf_to_wav_pcm16)

### encode_smf_to_wav_f32

- 公開経路：`dotrs_audio::codec::encode_smf_to_wav_f32`
- シグネチャ：`pub fn encode_smf_to_wav_f32(smf_data: &[u8], options: &SmfDecodeOptions, quota: &AudioQuota) -> Result<Vec<u8>, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`.mid` バイト列を指定オプションでレンダリングし、32-bit IEEE Float WAVE バイト列へオフライン変換します。
- [コード例へ](../../examples/codec_smf/SmfWavExport.md#encode_smf_to_wav_f32)

### convert_smf_bytes_to_wav_file

- 公開経路：`dotrs_audio::codec::convert_smf_bytes_to_wav_file`
- シグネチャ：`pub fn convert_smf_bytes_to_wav_file(wav_path: impl AsPath, smf_data: &[u8], options: &SmfDecodeOptions, quota: &AudioQuota) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-smf", feature = "fs")`
- 動作：`.mid` バイト列をレンダリングし、32-bit IEEE Float `.wav` ファイルへ書き出します。
- [コード例へ](../../examples/codec_smf/SmfWavExport.md#convert_smf_bytes_to_wav_file)

### convert_smf_file_to_wav_file

- 公開経路：`dotrs_audio::codec::convert_smf_file_to_wav_file`
- シグネチャ：`pub fn convert_smf_file_to_wav_file(smf_path: impl AsPath, wav_path: impl AsPath, options: &SmfDecodeOptions, quota: &AudioQuota) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-smf", feature = "fs")`
- 動作：`.mid` ファイルをレンダリングし、32-bit IEEE Float `.wav` ファイルへ書き出します。
- [コード例へ](../../examples/codec_smf/SmfWavExport.md#convert_smf_file_to_wav_file)

## 関連リンク

- [SmfRenderHelpers](./SmfRenderHelpers.md)
- [SmfDecodeOptions](./types/SmfDecodeOptions.md)
- [`core` ドメイン（`AudioQuota` / `AudioError` / WAVE 出力）](../core/index.md)
