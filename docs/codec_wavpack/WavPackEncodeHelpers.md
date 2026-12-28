[仕様トップ](../index.md) > [codec_wavpack](./index.md) > WavPackEncodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md)

# `WavPackEncodeHelpers`

- クレート／公開経路：`dotrs-audio-codec` 由来 11 関数は `dotrs_audio_codec::<fn>` / `dotrs_audio::codec::<fn>`、`codec_bridge_wavpack.rs` 由来 10 関数は `dotrs_audio::codec::<fn>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）。ファイル出力系関数は加えて `fs` Feature が必要。
- 定義元：`crates/dotrs-audio-codec/src/wavpack/mod.rs`（11 件）、`crates/dotrs-audio/src/codec_bridge_wavpack.rs`（10 件）

WavPack（`.wv` 単体およびハイブリッド `.wv` ＋ `.wvc` ペア）のバイト列・ファイル一括符号化ヘルパー関数群と、`AudioQuota` / `AudioError` に統合されたファサード関数群です。収録公開シンボル数は計 21 件です。

## 定義 / シグネチャ

本ページは自由関数群のため、各関数の完全シグネチャは下の API 一覧に記載しています。

## 関連定数・トレイト実装

- `dotrs-audio-codec` 由来ヘルパーは `WavPackEncodeOptions`（[`types/WavPackEncodeOptions.md`](./types/WavPackEncodeOptions.md)）と `CodecResult`（[`codec`](../codec/index.md)）を使用します。
- `codec_bridge_wavpack.rs` 由来ファサードは `AudioQuota` / `AudioError`（[`core`](../core/index.md)）を使用します。

## API 一覧

### encode_wavpack_bytes_f32

- 公開経路：`dotrs_audio_codec::encode_wavpack_bytes_f32` / `dotrs_audio::codec::encode_wavpack_bytes_f32`
- シグネチャ：`pub fn encode_wavpack_bytes_f32(interleaved: &[f32], options: &WavPackEncodeOptions) -> CodecResult<Vec<u8>>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`f32` PCM を WavPack バイト列へ一括エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_f32)

### encode_wavpack_bytes_i16

- 公開経路：`dotrs_audio_codec::encode_wavpack_bytes_i16` / `dotrs_audio::codec::encode_wavpack_bytes_i16`
- シグネチャ：`pub fn encode_wavpack_bytes_i16(interleaved: &[i16], options: &WavPackEncodeOptions) -> CodecResult<Vec<u8>>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`i16` PCM を WavPack バイト列へ一括エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_i16)

### encode_wavpack_bytes_i32

- 公開経路：`dotrs_audio_codec::encode_wavpack_bytes_i32` / `dotrs_audio::codec::encode_wavpack_bytes_i32`
- シグネチャ：`pub fn encode_wavpack_bytes_i32(interleaved: &[i32], options: &WavPackEncodeOptions) -> CodecResult<Vec<u8>>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：左詰め `i32` PCM を WavPack バイト列へ一括エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_i32)

### encode_wavpack_hybrid_pair_f32

- 公開経路：`dotrs_audio_codec::encode_wavpack_hybrid_pair_f32` / `dotrs_audio::codec::encode_wavpack_hybrid_pair_f32`
- シグネチャ：`pub fn encode_wavpack_hybrid_pair_f32(interleaved: &[f32], options: &WavPackEncodeOptions) -> CodecResult<(Vec<u8>, Vec<u8>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`f32` PCM をハイブリッド `.wv` ＋ `.wvc` ペアへ同時エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_f32)

### encode_wavpack_hybrid_pair_i32

- 公開経路：`dotrs_audio_codec::encode_wavpack_hybrid_pair_i32` / `dotrs_audio::codec::encode_wavpack_hybrid_pair_i32`
- シグネチャ：`pub fn encode_wavpack_hybrid_pair_i32(interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> CodecResult<(Vec<u8>, Vec<u8>)>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：右詰め生 `i32` PCM をハイブリッド `.wv` ＋ `.wvc` ペアへ同時エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_i32)

### encode_wavpack_i32

- 公開経路：`dotrs_audio_codec::encode_wavpack_i32` / `dotrs_audio::codec::encode_wavpack_i32`
- シグネチャ：`pub fn encode_wavpack_i32(interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> CodecResult<Vec<u8>>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：宣言ビット幅の右詰め生 `i32` PCM を WavPack バイト列へ一括完全可逆エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_i32)

### encode_wavpack_raw_f32

- 公開経路：`dotrs_audio_codec::encode_wavpack_raw_f32` / `dotrs_audio::codec::encode_wavpack_raw_f32`
- シグネチャ：`pub fn encode_wavpack_raw_f32(interleaved: &[f32], options: &WavPackEncodeOptions) -> CodecResult<Vec<u8>>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：生の有限 `f32` PCM を WavPack Float32 バイト列へ一括完全可逆エンコードします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_raw_f32)

### write_wavpack_file_f32

- 公開経路：`dotrs_audio_codec::write_wavpack_file_f32` / `dotrs_audio::codec::write_wavpack_file_f32`
- シグネチャ：`pub fn write_wavpack_file_f32(path: impl AsPath, interleaved: &[f32], options: &WavPackEncodeOptions) -> CodecResult<()>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：`f32` PCM を `.wv` ファイルへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_file_f32)

### write_wavpack_file_i32

- 公開経路：`dotrs_audio_codec::write_wavpack_file_i32` / `dotrs_audio::codec::write_wavpack_file_i32`
- シグネチャ：`pub fn write_wavpack_file_i32(path: impl AsPath, interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> CodecResult<()>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：右詰め生 `i32` PCM を `.wv` ファイルへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_file_i32)

### write_wavpack_hybrid_files_f32

- 公開経路：`dotrs_audio_codec::write_wavpack_hybrid_files_f32` / `dotrs_audio::codec::write_wavpack_hybrid_files_f32`
- シグネチャ：`pub fn write_wavpack_hybrid_files_f32(wv_path: impl AsPath, wvc_path: impl AsPath, interleaved: &[f32], options: &WavPackEncodeOptions) -> CodecResult<()>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：`f32` PCM をハイブリッド `.wv` ＋ `.wvc` ファイルペアへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_files_f32)

### write_wavpack_hybrid_files_i32

- 公開経路：`dotrs_audio_codec::write_wavpack_hybrid_files_i32` / `dotrs_audio::codec::write_wavpack_hybrid_files_i32`
- シグネチャ：`pub fn write_wavpack_hybrid_files_i32(wv_path: impl AsPath, wvc_path: impl AsPath, interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> CodecResult<()>`
- Feature 条件：`all(feature = "wavpack", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-wavpack", feature = "fs")`）
- 動作：右詰め生 `i32` PCM をハイブリッド `.wv` ＋ `.wvc` ファイルペアへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_files_i32)

### encode_wavpack_bytes

- 公開経路：`dotrs_audio::codec::encode_wavpack_bytes`
- シグネチャ：`pub fn encode_wavpack_bytes(interleaved: &[f32], sample_rate: u32, channels: u16, quota: &AudioQuota) -> Result<Vec<u8>, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：インターリーブ `f32` PCM を既定可逆 16-bit WavPack バイト列へ符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes)

### encode_wavpack_bytes_with_options

- 公開経路：`dotrs_audio::codec::encode_wavpack_bytes_with_options`
- シグネチャ：`pub fn encode_wavpack_bytes_with_options(interleaved: &[f32], options: &WavPackEncodeOptions) -> Result<Vec<u8>, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：指定オプションで `f32` PCM を WavPack バイト列へ符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_bytes_with_options)

### encode_wavpack_i32_with_options

- 公開経路：`dotrs_audio::codec::encode_wavpack_i32_with_options`
- シグネチャ：`pub fn encode_wavpack_i32_with_options(interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> Result<Vec<u8>, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：指定オプションで右詰め生 `i32` PCM を WavPack バイト列へ可逆符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_i32_with_options)

### encode_wavpack_hybrid_pair_bytes_with_options

- 公開経路：`dotrs_audio::codec::encode_wavpack_hybrid_pair_bytes_with_options`
- シグネチャ：`pub fn encode_wavpack_hybrid_pair_bytes_with_options(interleaved: &[f32], options: &WavPackEncodeOptions) -> Result<(Vec<u8>, Vec<u8>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：指定ハイブリッドオプションで `f32` PCM を `.wv` ＋ `.wvc` ペアへ同時符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_bytes_with_options)

### encode_wavpack_hybrid_pair_i32_with_options

- 公開経路：`dotrs_audio::codec::encode_wavpack_hybrid_pair_i32_with_options`
- シグネチャ：`pub fn encode_wavpack_hybrid_pair_i32_with_options(interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> Result<(Vec<u8>, Vec<u8>), AudioError>`
- Feature 条件：`dotrs-audio` の `codec-wavpack`
- 動作：指定ハイブリッドオプションで右詰め生 `i32` PCM を `.wv` ＋ `.wvc` ペアへ同時符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_hybrid_pair_i32_with_options)

### encode_wavpack_file

- 公開経路：`dotrs_audio::codec::encode_wavpack_file`
- シグネチャ：`pub fn encode_wavpack_file(path: impl AsPath, interleaved: &[f32], sample_rate: u32, channels: u16, quota: &AudioQuota) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：インターリーブ `f32` PCM を既定オプションで `.wv` ファイルへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#encode_wavpack_file)

### write_wavpack_file_with_options

- 公開経路：`dotrs_audio::codec::write_wavpack_file_with_options`
- シグネチャ：`pub fn write_wavpack_file_with_options(path: impl AsPath, interleaved: &[f32], options: &WavPackEncodeOptions) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：指定オプションで `f32` PCM を `.wv` ファイルへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_file_with_options)

### write_wavpack_i32_file_with_options

- 公開経路：`dotrs_audio::codec::write_wavpack_i32_file_with_options`
- シグネチャ：`pub fn write_wavpack_i32_file_with_options(path: impl AsPath, interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：指定オプションで右詰め生 `i32` PCM を `.wv` ファイルへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_i32_file_with_options)

### write_wavpack_hybrid_files_with_options

- 公開経路：`dotrs_audio::codec::write_wavpack_hybrid_files_with_options`
- シグネチャ：`pub fn write_wavpack_hybrid_files_with_options(wv_path: impl AsPath, wvc_path: impl AsPath, interleaved: &[f32], options: &WavPackEncodeOptions) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：指定ハイブリッドオプションで `f32` PCM を `.wv` ＋ `.wvc` ファイルペアへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_files_with_options)

### write_wavpack_hybrid_i32_files_with_options

- 公開経路：`dotrs_audio::codec::write_wavpack_hybrid_i32_files_with_options`
- シグネチャ：`pub fn write_wavpack_hybrid_i32_files_with_options(wv_path: impl AsPath, wvc_path: impl AsPath, interleaved_raw: &[i32], options: &WavPackEncodeOptions) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-wavpack", feature = "fs")`
- 動作：指定ハイブリッドオプションで右詰め生 `i32` PCM を `.wv` ＋ `.wvc` ファイルペアへ書き出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncodeHelpers.md#write_wavpack_hybrid_i32_files_with_options)

## 関連リンク

- [WavPackEncoder](./WavPackEncoder.md)
- [WavPackDecodeHelpers](./WavPackDecodeHelpers.md)
- [WavPackEncodeOptions](./types/WavPackEncodeOptions.md)
- [`codec` ドメイン](../codec/index.md)
- [`core` ドメイン](../core/index.md)
