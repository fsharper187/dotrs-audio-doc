[仕様トップ](../index.md) > [codec_wavpack](./index.md) > WavPackEncoder ｜ [この型のコード例一覧へ](../../examples/codec_wavpack/WavPackEncoder.md)

# `WavPackEncoder` / `WavPackHybridPairEncoder`

- クレート／公開経路：`dotrs_audio_codec::{WavPackEncoder, WavPackHybridPairEncoder}` / `dotrs_audio::codec::{WavPackEncoder, WavPackHybridPairEncoder}`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/encoder.rs`

WavPack 単体 `.wv` ストリーミングエンコーダ（`WavPackEncoder`）およびハイブリッド `.wv` ＋ `.wvc` 補正ストリーム同時生成エンコーダ（`WavPackHybridPairEncoder`）です。本ページではメソッド名衝突回避のため `<lowercasetypename>_<method_name>` 形式の見出しアンカーを使用します。

## 定義 / シグネチャ

```rust
pub struct WavPackEncoder<W> { /* 内部フィールド非公開 */ }

pub struct WavPackHybridPairEncoder<W, C> { /* 内部フィールド非公開 */ }
```

## 関連定数・トレイト実装

- `impl<W: CodecWriteSeek> WavPackEncoder<W>`：固有メソッド 4 件
- `impl<W: CodecWriteSeek> AudioEncoder for WavPackEncoder<W>`：共通エンコーダトレイト実装 8 メソッド（[`AudioEncoder`](../codec/index.md)）
- `impl<W: CodecWriteSeek, C: CodecWriteSeek> WavPackHybridPairEncoder<W, C>`：固有メソッド 5 件（`AudioEncoder` トレイトは実装しません）

## API 一覧

### wavpackencoder_create

- シグネチャ：`pub fn create(writer: W, options: &WavPackEncodeOptions) -> CodecResult<Self>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`options` を検証したうえで単体 `.wv` ストリーミングエンコーダを生成します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_create)

### wavpackencoder_encode_i32

- シグネチャ：`pub fn encode_i32(&mut self, interleaved_raw: &[i32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：宣言ビット幅の右詰め生 `i32` フレームを符号化してライターへ書き込み、処理フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_i32)

### wavpackencoder_encode_raw_f32

- シグネチャ：`pub fn encode_raw_f32(&mut self, interleaved_f32: &[f32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：生の有限 `f32` フレームを完全可逆符号化して書き込み、処理フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_raw_f32)

### wavpackencoder_into_inner

- シグネチャ：`pub fn into_inner(self) -> W`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：エンコーダを消費し、保持している内部ライター `W` を取り出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_into_inner)

### wavpackencoder_stream_info

- シグネチャ：`fn stream_info(&self) -> &AudioStreamInfo`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：出力ストリーム情報への参照を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_stream_info)

### wavpackencoder_written_frames

- シグネチャ：`fn written_frames(&self) -> u64`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：これまでに書き込んだ総フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_written_frames)

### wavpackencoder_is_finalized

- シグネチャ：`fn is_finalized(&self) -> bool`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`finalize` 完了済みかどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_is_finalized)

### wavpackencoder_encode_frames_f32

- シグネチャ：`fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`Float32` モード時は `sanitize_f32` 後に生浮動小数点符号化し、整数モード時は変換して書き込みます。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_f32)

### wavpackencoder_encode_frames_i16

- シグネチャ：`fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`i16` フレームを内部で宣言ビット幅へ変換して符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_i16)

### wavpackencoder_encode_frames_i32

- シグネチャ：`fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：左詰め `i32` フレームを宣言ビット幅へ右シフトして符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_i32)

### wavpackencoder_encode_frames_f64

- シグネチャ：`fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`sanitize_f64` および `f64_to_i32` 変換後に宣言ビット幅へシフトして符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_encode_frames_f64)

### wavpackencoder_finalize

- シグネチャ：`fn finalize(&mut self) -> CodecResult<AudioStreamInfo>`（`AudioEncoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：未フラッシュブロックを確定し、全ブロックヘッダの 40-bit `total_samples` を書き戻してフラッシュします。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackencoder_finalize)

### wavpackhybridpairencoder_create

- シグネチャ：`pub fn create(wv_writer: W, wvc_writer: C, options: &WavPackEncodeOptions) -> CodecResult<Self>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`.wv` と `.wvc` の同時出力ハイブリッドエンコーダを開きます。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_create)

### wavpackhybridpairencoder_encode_i32

- シグネチャ：`pub fn encode_i32(&mut self, interleaved_raw: &[i32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：宣言ビット幅の右詰め生 `i32` フレームを `.wv` と `.wvc` へ同時符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_encode_i32)

### wavpackhybridpairencoder_encode_frames_f32

- シグネチャ：`pub fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`f32` フレームを `.wv` と `.wvc` へ同時符号化します。`Float32` モード時は `sanitize_f32` 適用後に符号化します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_encode_frames_f32)

### wavpackhybridpairencoder_finalize

- シグネチャ：`pub fn finalize(&mut self) -> CodecResult<AudioStreamInfo>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：双方のストリームを確定し、全ヘッダの 40-bit `total_samples` を更新して `AudioStreamInfo` を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_finalize)

### wavpackhybridpairencoder_into_inner

- シグネチャ：`pub fn into_inner(self) -> (W, C)`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：エンコーダを消費し、内部ライターペア `(wv_writer, wvc_writer)` を取り出します。
- [コード例へ](../../examples/codec_wavpack/WavPackEncoder.md#wavpackhybridpairencoder_into_inner)

## 関連リンク

- [WavPackEncodeOptions](./types/WavPackEncodeOptions.md)
- [WavPackEncodeMode](./types/WavPackEncodeMode.md)
- [WavPackCompressionLevel](./types/WavPackCompressionLevel.md)
- [WavPackSampleFormat](./types/WavPackSampleFormat.md)
- [`codec` ドメイン（`AudioEncoder` / `CodecWriteSeek`）](../codec/index.md)
