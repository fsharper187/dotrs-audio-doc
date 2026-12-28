[仕様トップ](../index.md) > [codec_wavpack](./index.md) > WavPackCorrectionDecoder ｜ [この型のコード例一覧へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md)

# `WavPackCorrectionDecoder`

- クレート／公開経路：`dotrs_audio_codec::WavPackCorrectionDecoder` / `dotrs_audio::codec::WavPackCorrectionDecoder`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/decoder.rs`

WavPack ハイブリッド `.wv` 本体ストリームと `.wvc` 補正ストリームを同時に読み取り、ビット完全可逆復元を行うストリーミングデコーダです。`AudioDecoder` トレイトを実装しています。

## 定義 / シグネチャ

```rust
pub struct WavPackCorrectionDecoder<R, C> { /* 内部フィールド非公開 */ }
```

## 関連定数・トレイト実装

- `impl<R: CodecReadSeek, C: CodecReadSeek> WavPackCorrectionDecoder<R, C>`：固有メソッド 7 件
- `impl<R: CodecReadSeek, C: CodecReadSeek> AudioDecoder for WavPackCorrectionDecoder<R, C>`：共通デコーダトレイト実装 9 メソッド（[`AudioDecoder`](../codec/index.md)）

## API 一覧

### open

- シグネチャ：`pub fn open(mut wv_reader: R, mut wvc_reader: C, quota: &CodecQuota) -> CodecResult<Self>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`.wv` と `.wvc` のシーク可能リーダーペアを開き、ヘッダ整合性を検証したうえで完全可逆デコーダを生成します。
- 引数：`wv_reader` は `.wv` 本線リーダー、`wvc_reader` は `.wvc` 補正リーダー、`quota` は `CodecQuota` 参照。
- 戻り値・エラー：成功時は `Ok(Self)`。マジック不一致・ペア不整合・DSD 未対応・クォータ超過・I/O エラー時は `Err(CodecError)`。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#open)

### is_float

- シグネチャ：`pub const fn is_float(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：浮動小数点 `f32` WavPack かどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#is_float)

### is_hybrid

- シグネチャ：`pub const fn is_hybrid(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ハイブリッドモードかどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#is_hybrid)

### has_correction

- シグネチャ：`pub const fn has_correction(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：補正ストリーム併用中かどうかを返します（この型では常に `true`）。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#has_correction)

### decode_i32

- シグネチャ：`pub fn decode_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：宣言ビット深度の右詰め生 `i32` へ完全可逆復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#decode_i32)

### decode_raw_f32

- シグネチャ：`pub fn decode_raw_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：生の有限 IEEE `f32` ビット列をそのまま復元して復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#decode_raw_f32)

### into_inner

- シグネチャ：`pub fn into_inner(self) -> (R, C)`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：デコーダを消費し、内部リーダーペア `(wv_reader, wvc_reader)` を取り出します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#into_inner)

### stream_info

- シグネチャ：`fn stream_info(&self) -> &AudioStreamInfo`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ストリームメタ情報（サンプルレート・チャンネル数・ビット深度・総フレーム数等）への参照を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#stream_info)

### position_frames

- シグネチャ：`fn position_frames(&self) -> u64`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：現在の復号位置（フレーム単位）を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#position_frames)

### remaining_frames

- シグネチャ：`fn remaining_frames(&self) -> Option<u64>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：残りフレーム数を返します（総フレーム数未定時は `None`）。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#remaining_frames)

### is_finished

- シグネチャ：`fn is_finished(&self) -> bool`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：全フレームの復号が完了しているかどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#is_finished)

### decode_frames_f32

- シグネチャ：`fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：正規化 `f32` PCM へ完全可逆インターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#decode_frames_f32)

### decode_frames_i16

- シグネチャ：`fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`i16` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#decode_frames_i16)

### decode_frames_i32

- シグネチャ：`fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：左詰め `i32` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#decode_frames_i32)

### decode_frames_f64

- シグネチャ：`fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`f64` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#decode_frames_f64)

### seek_to_frame

- シグネチャ：`fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`.wv` と `.wvc` の両方を同期させながら指定フレームへシークし、実際の到達位置を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackCorrectionDecoder.md#seek_to_frame)

## 関連リンク

- [WavPackDecoder](./WavPackDecoder.md)
- [WavPackDecodeHelpers](./WavPackDecodeHelpers.md)
- [`codec` ドメイン（`AudioDecoder` / `CodecQuota` / `CodecReadSeek`）](../codec/index.md)
