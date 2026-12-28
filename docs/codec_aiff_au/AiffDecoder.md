[仕様トップ](../index.md) > [codec_aiff_au](./index.md) > AiffDecoder ｜ [この型のコード例一覧へ](../../examples/codec_aiff_au/AiffDecoder.md)

# AiffDecoder

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::aiff::decoder`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-aiff"` / `dotrs_audio_codec` 側は `feature = "aiff"`
- **概要**: Apple AIFF / AIFF-C（`FORM/AIFF` および `FORM/AIFC`）ストリームをフレーム単位で復号するストリーミングデコーダです。`CodecQuota` による事前検証を備え、`ima4`（QuickTime IMA ADPCM）ではパケット単位キャッシュを用いてフレーム精度シークを実現します。

## 定義・トレイト実装・関連定数

```rust
pub struct AiffDecoder<'a> { /* 内部フィールド非公開 */ }
```

- **トレイト実装**: `AudioDecoder for AiffDecoder<'_>`（`Send` / `Sync` は内部の `Box<dyn CodecReadSeek + 'a>` に依存。`Debug` / `Clone` 非実装）
- **対応フォーマット**:
  - `FORM/AIFF`: 8/16/24/32-bit 符号付き Big-Endian LPCM
  - `FORM/AIFC`: `NONE` / `twos` / `sowt` / `raw ` / `fl32` / `FL32` / `fl64` / `FL64` / `ulaw` / `ULAW` / `alaw` / `ALAW` / `ima4`
- **検証・防御**: `CodecQuota` によりストリーム長・チャンク数・メタデータサイズ・チャンネル数・サンプルレート・ブロックアライン・総フレーム数・`ima4` パケットデコードバッファ確保量を検証します。`SSND.offset` と `SSND.blockSize` を保持し、`FVER` チャンクが存在する場合はバージョン値を記録します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `open` | 関連関数 | `codec-aiff` / `aiff` | シーク可能なストリームから AIFF / AIFF-C デコーダを開く |
| `aiff_encoding` | メソッド（`const fn`） | `codec-aiff` / `aiff` | AIFF / AIFF-C のサンプル符号化種別を返す |
| `compression_type` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `AIFC` の圧縮タイプ FourCC を返す（標準 `AIFF` は `None`） |
| `fver_version` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `FVER` チャンクのバージョン値を返す |
| `ssnd_offset` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `SSND` ヘッダの `offset` フィールド値を返す |
| `ssnd_block_size` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `SSND` ヘッダの `blockSize` フィールド値を返す |
| `stream_info` | トレイトメソッド | `codec-aiff` / `aiff` | ストリームメタ情報を返す |
| `position_frames` | トレイトメソッド | `codec-aiff` / `aiff` | 現在の再生位置（フレーム単位）を返す |
| `remaining_frames` | トレイトメソッド | `codec-aiff` / `aiff` | 残りフレーム数を返す（常に `Some(n)`） |
| `is_finished` | トレイトメソッド | `codec-aiff` / `aiff` | 終端到達判定を返す |
| `decode_frames_f32` | トレイトメソッド | `codec-aiff` / `aiff` | インターリーブ `f32` へ復号する |
| `decode_frames_i16` | トレイトメソッド | `codec-aiff` / `aiff` | インターリーブ `i16` へ復号する |
| `decode_frames_i32` | トレイトメソッド | `codec-aiff` / `aiff` | インターリーブ左詰め `i32` へ復号する |
| `decode_frames_f64` | トレイトメソッド | `codec-aiff` / `aiff` | インターリーブ `f64` へ復号する |
| `seek_to_frame` | トレイトメソッド | `codec-aiff` / `aiff` | 指定フレーム位置へシークする |
| `reset` | トレイトメソッド（既定実装） | `codec-aiff` / `aiff` | 先頭フレーム `0` へ巻き戻す |

## 詳細リファレンス

### open

- **シグネチャ**: `pub fn open(mut reader: Box<dyn CodecReadSeek + 'a>, quota: &CodecQuota) -> CodecResult<Self>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: シーク可能なリーダー `reader` とクォータ `quota` を受け取り、`FORM` / `FVER` / `COMM` / `SSND` チャンクを解析・検証して `AiffDecoder<'a>` を返します。
- **エラー条件**: マジック不一致は `InvalidMagic`、破損ヘッダは `CorruptHeader`、未対応符号化は `UnsupportedEncoding`、上限超過は `QuotaExceeded`、EOF 到達は `UnexpectedEof`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#open`](../../examples/codec_aiff_au/AiffDecoder.md#open)

### aiff_encoding

- **シグネチャ**: `pub const fn aiff_encoding(&self) -> AiffSampleEncoding`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: コンテナ固有の [`AiffSampleEncoding`](./types/AiffSampleEncoding.md) を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#aiff_encoding`](../../examples/codec_aiff_au/AiffDecoder.md#aiff_encoding)

### compression_type

- **シグネチャ**: `pub const fn compression_type(&self) -> Option<[u8; 4]>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `FORM/AIFC` の `COMM.compressionType` FourCC を返します。標準 `FORM/AIFF` の場合は `None` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#compression_type`](../../examples/codec_aiff_au/AiffDecoder.md#compression_type)

### fver_version

- **シグネチャ**: `pub const fn fver_version(&self) -> Option<u32>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `FVER` チャンクが存在する場合に記録されているタイムスタンプ／バージョン値（通常は [`AIFC_VERSION_1`](./AiffEncoder.md#aifc_version_1)）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#fver_version`](../../examples/codec_aiff_au/AiffDecoder.md#fver_version)

### ssnd_offset

- **シグネチャ**: `pub const fn ssnd_offset(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `SSND` チャンク先頭の `offset` フィールド値（バイト単位）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#ssnd_offset`](../../examples/codec_aiff_au/AiffDecoder.md#ssnd_offset)

### ssnd_block_size

- **シグネチャ**: `pub const fn ssnd_block_size(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `SSND` チャンク先頭の `blockSize` フィールド値（バイト単位）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#ssnd_block_size`](../../examples/codec_aiff_au/AiffDecoder.md#ssnd_block_size)

### stream_info

- **シグネチャ**: `fn stream_info(&self) -> &AudioStreamInfo`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: サンプルレート・チャンネル数・総フレーム数などを格納した [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) への参照を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#stream_info`](../../examples/codec_aiff_au/AiffDecoder.md#stream_info)

### position_frames

- **シグネチャ**: `fn position_frames(&self) -> u64`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 現在のデコード位置（フレーム単位、`0` 起点）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#position_frames`](../../examples/codec_aiff_au/AiffDecoder.md#position_frames)

### remaining_frames

- **シグネチャ**: `fn remaining_frames(&self) -> Option<u64>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 残りフレーム数を返します。AIFF / AIFF-C では総フレーム数が確定しているため常に `Some(n)` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#remaining_frames`](../../examples/codec_aiff_au/AiffDecoder.md#remaining_frames)

### is_finished

- **シグネチャ**: `fn is_finished(&self) -> bool`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 終端フレームに到達済みの場合に `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#is_finished`](../../examples/codec_aiff_au/AiffDecoder.md#is_finished)

### decode_frames_f32

- **シグネチャ**: `fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: チャンネルインターリーブの `f32` バッファへ復号し、実際に書き込んだフレーム数を返します。
- **エラー条件**: `out_interleaved.len() % channels != 0` または `channels == 0` のとき `InvalidDataLength`、I/O 異常・EOF は `IoError` / `UnexpectedEof`、`ima4` の `step_index > 88` は `CorruptData`。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#decode_frames_f32`](../../examples/codec_aiff_au/AiffDecoder.md#decode_frames_f32)

### decode_frames_i16

- **シグネチャ**: `fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: チャンネルインターリーブの `i16` バッファへ復号し、実際に書き込んだフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#decode_frames_i16`](../../examples/codec_aiff_au/AiffDecoder.md#decode_frames_i16)

### decode_frames_i32

- **シグネチャ**: `fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: チャンネルインターリーブの左詰め `i32` バッファへ復号し、実際に書き込んだフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#decode_frames_i32`](../../examples/codec_aiff_au/AiffDecoder.md#decode_frames_i32)

### decode_frames_f64

- **シグネチャ**: `fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: チャンネルインターリーブの `f64` バッファへ復号し、実際に書き込んだフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#decode_frames_f64`](../../examples/codec_aiff_au/AiffDecoder.md#decode_frames_f64)

### seek_to_frame

- **シグネチャ**: `fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 指定フレーム位置（総フレーム数でクランプ）へシークし、実際のシーク先フレーム位置を返します。`ima4` では対象パケットを先読みしてフレーム精度の位置合わせを行います。
- **エラー条件**: I/O 異常・EOF は `IoError` / `UnexpectedEof`、`ima4` の不正パケットは `CorruptData`。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#seek_to_frame`](../../examples/codec_aiff_au/AiffDecoder.md#seek_to_frame)

### reset

- **シグネチャ**: `fn reset(&mut self) -> CodecResult<()>`（`AudioDecoder` 既定実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 先頭フレーム `0` へ巻き戻します（内部的に `seek_to_frame(0)` を呼び出します）。
- **エラー条件**: `seek_to_frame` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffDecoder.md#reset`](../../examples/codec_aiff_au/AiffDecoder.md#reset)

## 関連型・クロスリファレンス

- [`AiffEncoder`](./AiffEncoder.md) — AIFF / AIFF-C ストリーミングエンコーダ
- [`AiffSampleEncoding`](./types/AiffSampleEncoding.md) — サンプル符号化形式列挙型
- [`AudioDecoder`](../codec/AudioDecoder.md) — 共通デコーダトレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecErrorKind` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — 検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecReadSeek` / `SliceReader`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `pump_decoder_to_stream`
- [`G711AndAdpcm`](../codec/G711Codec.md) — `alaw_decode_i16` / `mulaw_decode_i16`
