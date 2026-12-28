[仕様トップ](../index.md) > [codec_smf](./index.md) > SmfRenderHelpers ｜ [この型のコード例一覧へ](../../examples/codec_smf/SmfRenderHelpers.md)

# `SmfRenderHelpers`

- クレート／公開経路：`dotrs-audio-codec` 由来 5 関数は `dotrs_audio_codec::<fn>` / `dotrs_audio::codec::<fn>`、`codec_bridge_smf.rs` 由来 5 関数は `dotrs_audio::codec::<fn>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）。ファイル入力系関数は加えて `fs` Feature が必要。
- 定義元：`crates/dotrs-audio-codec/src/smf/mod.rs`（5 件）、`crates/dotrs-audio/src/codec_bridge_smf.rs`（5 件）

SMF（`.mid`）バイト列・ファイルを内蔵シンセサイザでステレオ PCM へ一括レンダリングする関数群および、`AudioOutputStream` へストリーミング供給するヘルパー関数です。収録公開シンボル数は計 10 件です。

> [!IMPORTANT]
> **Feature 依存関係**
> `dotrs-audio-codec` の `smf` Feature は `dep:dotrs-audio-synth` を有効化します。`dotrs-audio` の `codec-smf` Feature は内部で `codec`・`synth`・`dotrs-audio-codec/smf` を有効化します。

## 定義 / シグネチャ

本ページは自由関数群のため、各関数の完全シグネチャは下の API 一覧に記載しています。

## 関連定数・トレイト実装

- `dotrs-audio-codec` 由来関数は `CodecQuota` / `CodecResult`（[`codec`](../codec/index.md)）と `SmfDecodeOptions`（[`types/SmfDecodeOptions.md`](./types/SmfDecodeOptions.md)）を使用します。
- `codec_bridge_smf.rs` 由来ファサードは `AudioQuota` / `AudioError`（[`core`](../core/index.md)）および `AudioOutputStream`（[`output`](../output/index.md)）を使用します。

## API 一覧

### decode_smf_bytes_f32

- 公開経路：`dotrs_audio_codec::decode_smf_bytes_f32` / `dotrs_audio::codec::decode_smf_bytes_f32`
- シグネチャ：`pub fn decode_smf_bytes_f32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：SMF バイト列を既定設定（48 kHz / `GeneralSynth`）で全フレーム `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#decode_smf_bytes_f32)

### decode_smf_bytes_f32_with_options

- 公開経路：`dotrs_audio_codec::decode_smf_bytes_f32_with_options` / `dotrs_audio::codec::decode_smf_bytes_f32_with_options`
- シグネチャ：`pub fn decode_smf_bytes_f32_with_options(data: &[u8], options: &SmfDecodeOptions) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：SMF バイト列を指定設定で全フレーム `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#decode_smf_bytes_f32_with_options)

### decode_smf_bytes_i16

- 公開経路：`dotrs_audio_codec::decode_smf_bytes_i16` / `dotrs_audio::codec::decode_smf_bytes_i16`
- シグネチャ：`pub fn decode_smf_bytes_i16(data: &[u8], options: &SmfDecodeOptions) -> CodecResult<(AudioStreamInfo, Vec<i16>)>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：SMF バイト列を指定設定で全フレーム `i16` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#decode_smf_bytes_i16)

### decode_smf_file_f32

- 公開経路：`dotrs_audio_codec::decode_smf_file_f32` / `dotrs_audio::codec::decode_smf_file_f32`
- シグネチャ：`pub fn decode_smf_file_f32(path: impl AsPath, quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`all(feature = "smf", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-smf", feature = "fs")`）
- 動作：`.mid` ファイルを既定設定で全フレーム `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#decode_smf_file_f32)

### decode_smf_file_f32_with_options

- 公開経路：`dotrs_audio_codec::decode_smf_file_f32_with_options` / `dotrs_audio::codec::decode_smf_file_f32_with_options`
- シグネチャ：`pub fn decode_smf_file_f32_with_options(path: impl AsPath, options: &SmfDecodeOptions) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`all(feature = "smf", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-smf", feature = "fs")`）
- 動作：`.mid` ファイルを指定設定で全フレーム `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#decode_smf_file_f32_with_options)

### render_smf_bytes_to_f32

- 公開経路：`dotrs_audio::codec::render_smf_bytes_to_f32`
- シグネチャ：`pub fn render_smf_bytes_to_f32(data: &[u8], quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`.mid` バイト列を既定設定（48 kHz / `GeneralSynth`）で `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#render_smf_bytes_to_f32)

### render_smf_bytes_with_options

- 公開経路：`dotrs_audio::codec::render_smf_bytes_with_options`
- シグネチャ：`pub fn render_smf_bytes_with_options(data: &[u8], options: &SmfDecodeOptions) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`.mid` バイト列を指定設定（`GeneralSynth` / `ChiptuneNes` 等）で `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#render_smf_bytes_with_options)

### render_smf_file_to_f32

- 公開経路：`dotrs_audio::codec::render_smf_file_to_f32`
- シグネチャ：`pub fn render_smf_file_to_f32(path: impl AsPath, quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-smf", feature = "fs")`
- 動作：`.mid` ファイルを既定設定で `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#render_smf_file_to_f32)

### render_smf_file_with_options

- 公開経路：`dotrs_audio::codec::render_smf_file_with_options`
- シグネチャ：`pub fn render_smf_file_with_options(path: impl AsPath, options: &SmfDecodeOptions) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-smf", feature = "fs")`
- 動作：`.mid` ファイルを指定設定で `f32` ステレオ PCM へレンダリングします。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#render_smf_file_with_options)

### pump_smf_to_stream

- 公開経路：`dotrs_audio::codec::pump_smf_to_stream`
- シグネチャ：`pub fn pump_smf_to_stream(smf_data: &[u8], options: &SmfDecodeOptions, stream: &mut AudioOutputStream, max_frames: usize) -> Result<usize, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`.mid` バイト列を内蔵シンセでストリーミング再生し、`AudioOutputStream` へ最大 `max_frames` フレーム供給して実際に供給したフレーム数を返します。
- [コード例へ](../../examples/codec_smf/SmfRenderHelpers.md#pump_smf_to_stream)

## 関連リンク

- [SmfDecoder](./SmfDecoder.md)
- [SmfWavExport](./SmfWavExport.md)
- [SmfDecodeOptions](./types/SmfDecodeOptions.md)
- [`output` ドメイン](../output/index.md)
- [`synth` ドメイン](../synth/index.md)
