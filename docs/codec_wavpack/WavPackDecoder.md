[仕様トップ](../index.md) > [codec_wavpack](./index.md) > WavPackDecoder ｜ [この型のコード例一覧へ](../../examples/codec_wavpack/WavPackDecoder.md)

# `WavPackDecoder`

- クレート／公開経路：`dotrs_audio_codec::WavPackDecoder` / `dotrs_audio::codec::WavPackDecoder`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/decoder.rs`

WavPack（`.wv`）単体ストリーミングデコーダです。ビット完全可逆ストリームおよびハイブリッド非可逆ストリーム（補正 `.wvc` なし）の両方に対応し、`AudioDecoder` トレイトを実装しています。

## 定義 / シグネチャ

```rust
pub struct WavPackDecoder<R> { /* 内部フィールド非公開 */ }
```

## 関連定数・トレイト実装

- `impl<R: CodecReadSeek> WavPackDecoder<R>`：固有メソッド 7 件
- `impl<R: CodecReadSeek> AudioDecoder for WavPackDecoder<R>`：共通デコーダトレイト実装 9 メソッド（[`AudioDecoder`](../codec/index.md)）

## API 一覧

### open

- シグネチャ：`pub fn open(mut reader: R, quota: &CodecQuota) -> CodecResult<Self>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：シーク可能リーダー `reader` から WavPack ブロックヘッダを解析・検証し、単体 `.wv` ストリーミングデコーダを開きます。
- 引数：`reader` は `CodecReadSeek` 実装型、`quota` はフレーム数・ブロックサイズ・メモリ確保量を制限する `CodecQuota` 参照。
- 戻り値・エラー：成功時は `Ok(Self)`。マジック不一致・ヘッダ破損・DSD 未対応・クォータ超過・I/O エラー時は `Err(CodecError)` を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#open)

### open_with_correction

- シグネチャ：`pub fn open_with_correction<C: CodecReadSeek>(wv_reader: R, wvc_reader: C, quota: &CodecQuota) -> CodecResult<WavPackCorrectionDecoder<R, C>>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`.wv` リーダーと `.wvc` 補正リーダーをペアで開き、完全可逆復号を行う `WavPackCorrectionDecoder` を返します（内部で `WavPackCorrectionDecoder::open` に委譲）。
- 引数：`wv_reader` は `.wv` 本線リーダー、`wvc_reader` は `.wvc` 補正リーダー、`quota` は `CodecQuota` 参照。
- 戻り値・エラー：成功時は `Ok(WavPackCorrectionDecoder<R, C>)`。ヘッダ不整合・破損・クォータ超過時は `Err(CodecError)`。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#open_with_correction)

### is_float

- シグネチャ：`pub const fn is_float(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ストリームが 32-bit IEEE 754 浮動小数点（`f32`）WavPack かどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#is_float)

### is_hybrid

- シグネチャ：`pub const fn is_hybrid(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ストリームがハイブリッドモード（`HYBRID_FLAG`）で符号化されているかどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#is_hybrid)

### decode_i32

- シグネチャ：`pub fn decode_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：宣言ビット深度の右詰め生 `i32` 値へインターリーブ復号して `out_interleaved` に書き込みます。
- 引数：`out_interleaved` はチャンネル数の倍数長の出力スライス。
- 戻り値・エラー：実際に復号したフレーム数（EOF 到達時は `0`）。長さ不正・データ破損・クォータ超過時は `Err(CodecError)`。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#decode_i32)

### decode_raw_f32

- シグネチャ：`pub fn decode_raw_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`-0.0` や非正規化数を含む有限 `f32` ビット列をそのまま復元して `out_interleaved` へ復号します。
- 戻り値・エラー：復号したフレーム数（EOF 到達時は `0`）。不正長や破損時は `Err(CodecError)`。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#decode_raw_f32)

### into_inner

- シグネチャ：`pub fn into_inner(self) -> R`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：デコーダを消費し、保持している内部リーダー `R` を取り出します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#into_inner)

### stream_info

- シグネチャ：`fn stream_info(&self) -> &AudioStreamInfo`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：サンプルレート・チャンネル数・ビット深度・総フレーム数などのストリームメタ情報参照を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#stream_info)

### position_frames

- シグネチャ：`fn position_frames(&self) -> u64`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：現在の復号位置（フレーム単位）を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#position_frames)

### remaining_frames

- シグネチャ：`fn remaining_frames(&self) -> Option<u64>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：総フレーム数が確定している場合は残りフレーム数を `Some(u64)`、未定時は `None` を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#remaining_frames)

### is_finished

- シグネチャ：`fn is_finished(&self) -> bool`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：全フレームの復号が完了しているかどうかを返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#is_finished)

### decode_frames_f32

- シグネチャ：`fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：正規化 `f32` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#decode_frames_f32)

### decode_frames_i16

- シグネチャ：`fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`i16` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#decode_frames_i16)

### decode_frames_i32

- シグネチャ：`fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：左詰め `i32` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#decode_frames_i32)

### decode_frames_f64

- シグネチャ：`fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`f64` PCM へインターリーブ復号し、復号フレーム数を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#decode_frames_f64)

### seek_to_frame

- シグネチャ：`fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>`（`AudioDecoder`）
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：指定したフレーム位置へシークし、実際に到達したフレーム位置を返します。
- [コード例へ](../../examples/codec_wavpack/WavPackDecoder.md#seek_to_frame)

## 関連リンク

- [WavPackCorrectionDecoder](./WavPackCorrectionDecoder.md)
- [WavPackBlockHeader](./types/WavPackBlockHeader.md)
- [`codec` ドメイン（`AudioDecoder` / `CodecQuota` / `CodecReadSeek`）](../codec/index.md)
