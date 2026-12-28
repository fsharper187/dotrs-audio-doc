[仕様トップ](../index.md) > [codec_wavpack](./index.md) > WavPackDecodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md)

# `WavPackDecodeHelpers`

- クレート／公開経路：`dotrs-audio-codec` 由来 11 関数は `dotrs_audio_codec::<fn>` / `dotrs_audio::codec::<fn>`、`codec_bridge_wavpack.rs` 由来 10 関数は `dotrs_audio::codec::<fn>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）。ファイル入出力系関数は加えて `fs` Feature が必要。
- 定義元：`crates/dotrs-audio-codec/src/wavpack/mod.rs`（11 件）、`crates/dotrs-audio/src/codec_bridge_wavpack.rs`（10 件）

WavPack（`.wv` および `.wv` ＋ `.wvc` 補正ペア）のバイト列・ファイル一括復号ヘルパー関数群と、`AudioQuota` / `AudioError` / `AudioOutputStream` に統合されたファサード関数群です。収録公開シンボル数は計 21 件です。

## 定義 / シグネチャ

本ページは自由関数群のため、各関数の完全シグネチャは下の API 一覧に記載しています。

## 関連定数・トレイト実装

- `dotrs-audio-codec` 由来ヘルパーは `CodecQuota` / `CodecResult`（[`codec`](../codec/index.md)）を使用します。
- `codec_bridge_wavpack.rs` 由来ファサードは `AudioQuota` / `AudioError`（[`core`](../core/index.md)）および `AudioOutputStream`（[`output`](../output/index.md)）を使用します。

## API 一覧

### decode_wavpack_bytes_f32

- 公開経路：`dotrs_audio_codec::decode_wavpack_bytes_f32` / `dotrs_audio::codec::decode_wavpack_bytes_f32`
- シグネチャ：`pub fn decode_wavpack_bytes_f32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：WavPack バイト列を全フレーム `f32` へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_f32)

### decode_wavpack_bytes_i16

- 公開経路：`dotrs_audio_codec::decode_wavpack_bytes_i16` / `dotrs_audio::codec::decode_wavpack_bytes_i16`
- シグネチャ：`pub fn decode_wavpack_bytes_i16(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i16>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：WavPack バイト列を全フレーム `i16` へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_i16)

### decode_wavpack_bytes_i32

- 公開経路：`dotrs_audio_codec::decode_wavpack_bytes_i32` / `dotrs_audio::codec::decode_wavpack_bytes_i32`
- シグネチャ：`pub fn decode_wavpack_bytes_i32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i32>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：WavPack バイト列を全フレーム左詰め `i32` へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_i32)

### decode_wavpack_i32

- 公開経路：`dotrs_audio_codec::decode_wavpack_i32` / `dotrs_audio::codec::decode_wavpack_i32`
- シグネチャ：`pub fn decode_wavpack_i32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i32>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：WavPack バイト列を宣言ビット幅の右詰め生 `i32` へ一括復号します。フレーム数と確保バイト数を `quota` で検証します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_i32)

### decode_wavpack_raw_f32

- 公開経路：`dotrs_audio_codec::decode_wavpack_raw_f32` / `dotrs_audio::codec::decode_wavpack_raw_f32`
- シグネチャ：`pub fn decode_wavpack_raw_f32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：WavPack Float32 バイト列を生の有限 `f32` ビット（`-0.0` や非正規化数保持）へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_raw_f32)

### decode_wavpack_with_correction_f32

- 公開経路：`dotrs_audio_codec::decode_wavpack_with_correction_f32` / `dotrs_audio::codec::decode_wavpack_with_correction_f32`
- シグネチャ：`pub fn decode_wavpack_with_correction_f32(wv_data: &[u8], wvc_data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`.wv` ＋ `.wvc` ペアを完全可逆 `f32` へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_with_correction_f32)

### decode_wavpack_with_correction_i32

- 公開経路：`dotrs_audio_codec::decode_wavpack_with_correction_i32` / `dotrs_audio::codec::decode_wavpack_with_correction_i32`
- シグネチャ：`pub fn decode_wavpack_with_correction_i32(wv_data: &[u8], wvc_data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i32>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`.wv` ＋ `.wvc` ペアを宣言ビット幅の右詰め生 `i32` へ完全可逆一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_with_correction_i32)

### decode_wavpack_file_f32

- 公開経路：`dotrs_audio_codec::decode_wavpack_file_f32` / `dotrs_audio::codec::decode_wavpack_file_f32`
- シグネチャ：`pub fn decode_wavpack_file_f32(path: impl AsPath, quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：`.wv` ファイルを全フレーム `f32` へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_f32)

### decode_wavpack_file_i32

- 公開経路：`dotrs_audio_codec::decode_wavpack_file_i32` / `dotrs_audio::codec::decode_wavpack_file_i32`
- シグネチャ：`pub fn decode_wavpack_file_i32(path: impl AsPath, quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i32>)>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：`.wv` ファイルを宣言ビット幅の右詰め生 `i32` へ一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_i32)

### decode_wavpack_files_with_correction_f32

- 公開経路：`dotrs_audio_codec::decode_wavpack_files_with_correction_f32` / `dotrs_audio::codec::decode_wavpack_files_with_correction_f32`
- シグネチャ：`pub fn decode_wavpack_files_with_correction_f32(wv_path: impl AsPath, wvc_path: impl AsPath, quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：`.wv` ＋ `.wvc` ファイルペアを `f32` へ完全可逆一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_f32)

### decode_wavpack_files_with_correction_i32

- 公開経路：`dotrs_audio_codec::decode_wavpack_files_with_correction_i32` / `dotrs_audio::codec::decode_wavpack_files_with_correction_i32`
- シグネチャ：`pub fn decode_wavpack_files_with_correction_i32(wv_path: impl AsPath, wvc_path: impl AsPath, quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i32>)>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：`.wv` ＋ `.wvc` ファイルペアを右詰め生 `i32` へ完全可逆一括復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_i32)

### decode_wavpack_bytes

- 公開経路：`dotrs_audio::codec::decode_wavpack_bytes`
- シグネチャ：`pub fn decode_wavpack_bytes(data: &[u8], quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：`.wv` バイト列を `AudioQuota` 防御付きで全フレーム `f32` へ復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes)

### decode_wavpack_bytes_to_f32

- 公開経路：`dotrs_audio::codec::decode_wavpack_bytes_to_f32`
- シグネチャ：`pub fn decode_wavpack_bytes_to_f32(data: &[u8], quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：`decode_wavpack_bytes` の別名です。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_to_f32)

### decode_wavpack_bytes_to_i32

- 公開経路：`dotrs_audio::codec::decode_wavpack_bytes_to_i32`
- シグネチャ：`pub fn decode_wavpack_bytes_to_i32(data: &[u8], quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：`.wv` バイト列を宣言ビット幅の右詰め生 `i32` へ復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_to_i32)

### decode_wavpack_bytes_with_correction_to_f32

- 公開経路：`dotrs_audio::codec::decode_wavpack_bytes_with_correction_to_f32`
- シグネチャ：`pub fn decode_wavpack_bytes_with_correction_to_f32(wv_data: &[u8], wvc_data: &[u8], quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：`.wv` ＋ `.wvc` 補正バイト列ペアを完全可逆 `f32` へ復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_with_correction_to_f32)

### decode_wavpack_bytes_with_correction_to_i32

- 公開経路：`dotrs_audio::codec::decode_wavpack_bytes_with_correction_to_i32`
- シグネチャ：`pub fn decode_wavpack_bytes_with_correction_to_i32(wv_data: &[u8], wvc_data: &[u8], quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：`.wv` ＋ `.wvc` 補正バイト列ペアを右詰め生 `i32` へ完全可逆復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_bytes_with_correction_to_i32)

### decode_wavpack_file_to_f32

- 公開経路：`dotrs_audio::codec::decode_wavpack_file_to_f32`
- シグネチャ：`pub fn decode_wavpack_file_to_f32(path: impl AsPath, quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：`.wv` ファイルを全フレーム `f32` へ復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_to_f32)

### decode_wavpack_file_to_i32

- 公開経路：`dotrs_audio::codec::decode_wavpack_file_to_i32`
- シグネチャ：`pub fn decode_wavpack_file_to_i32(path: impl AsPath, quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：`.wv` ファイルを右詰め生 `i32` へ復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_file_to_i32)

### decode_wavpack_files_with_correction_to_f32

- 公開経路：`dotrs_audio::codec::decode_wavpack_files_with_correction_to_f32`
- シグネチャ：`pub fn decode_wavpack_files_with_correction_to_f32(wv_path: impl AsPath, wvc_path: impl AsPath, quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：`.wv` ＋ `.wvc` ファイルペアを完全可逆 `f32` へ復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_to_f32)

### decode_wavpack_files_with_correction_to_i32

- 公開経路：`dotrs_audio::codec::decode_wavpack_files_with_correction_to_i32`
- シグネチャ：`pub fn decode_wavpack_files_with_correction_to_i32(wv_path: impl AsPath, wvc_path: impl AsPath, quota: &AudioQuota) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：`.wv` ＋ `.wvc` ファイルペアを右詰め生 `i32` へ完全可逆復号します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#decode_wavpack_files_with_correction_to_i32)

### pump_wavpack_bytes_to_stream

- 公開経路：`dotrs_audio::codec::pump_wavpack_bytes_to_stream`
- シグネチャ：`pub fn pump_wavpack_bytes_to_stream(wv_data: &[u8], stream: &mut AudioOutputStream, max_frames: usize, quota: &AudioQuota) -> Result<usize, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：`.wv` バイト列を `AudioOutputStream` へ直接ストリーミング供給し、供給フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecodeHelpers.md#pump_wavpack_bytes_to_stream)

## 関連リンク

- [WavPackDecoder](./WavPackDecoder.md)
- [WavPackCorrectionDecoder](./WavPackCorrectionDecoder.md)
- [WavPackEncodeHelpers](./WavPackEncodeHelpers.md)
- [`codec` ドメイン](../codec/index.md)
- [`core` ドメイン](../core/index.md)
- [`output` ドメイン](../output/index.md)
