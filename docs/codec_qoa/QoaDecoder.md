[仕様トップ](../index.md) > [codec_qoa](./index.md) > QoaDecoder ｜ [この型のコード例一覧へ](../../examples/codec_qoa/QoaDecoder.md)

# QoaDecoder

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa::decoder`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-qoa"` / `dotrs_audio_codec` 側は `feature = "qoa"`
- **概要**: QOA（Quite OK Audio Format v1.1）ストリームのストリーミングデコーダです。静的ヘッダモード（`header_samples > 0`）では O(1) シーク、ストリーミングヘッダモード（`header_samples == 0`）ではフレーム索引構築と二分探索によるフレーム精度シークを実現します。

## 定義・トレイト実装・関連定数

```rust
pub struct QoaDecoder<R> { /* 内部フィールド非公開 */ }
```

- **トレイト実装**: `impl<R: CodecRead + CodecSeek> AudioDecoder for QoaDecoder<R>`
- **内部構造**: 非ジェネリック `QoaDecoderCore` に復号ロジックを分離し、単相化肥大を抑制しています。
- **モード動作**:
  - **静的ヘッダモード（`header_samples > 0`）**: 先頭フレームヘッダと実データ長を検証し、固定フレームサイズ計算で O(1) シークを行います。
  - **ストリーミングヘッダモード（`header_samples == 0`）**: オープン時に全フレームヘッダを走査してフレーム索引を構築（`quota.validate_decode_alloc_bytes` で索引確保量も検証）し、二分探索でフレーム精度シークを行います。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `open` | 関連関数 | `codec-qoa` / `qoa` | シーク可能なストリームから QOA デコーダを開く |
| `is_streaming_header` | メソッド（`const fn`） | `codec-qoa` / `qoa` | ヘッダ `samples == 0`（ストリーミングモード）かを返す |
| `raw_header_samples` | メソッド（`const fn`） | `codec-qoa` / `qoa` | ファイルヘッダの生の `samples` フィールド値を返す |
| `into_inner` | メソッド | `codec-qoa` / `qoa` | 内部リーダーを取り出す |
| `stream_info` | トレイトメソッド | `codec-qoa` / `qoa` | ストリームメタ情報を返す |
| `position_frames` | トレイトメソッド | `codec-qoa` / `qoa` | 現在再生位置（フレーム単位）を返す |
| `remaining_frames` | トレイトメソッド | `codec-qoa` / `qoa` | 残りフレーム数を返す（常に `Some(n)`） |
| `is_finished` | トレイトメソッド | `codec-qoa` / `qoa` | 終端到達判定を返す |
| `decode_frames_f32` | トレイトメソッド | `codec-qoa` / `qoa` | インターリーブ `f32` へ復号する |
| `decode_frames_i16` | トレイトメソッド | `codec-qoa` / `qoa` | インターリーブ `i16` へ復号する |
| `decode_frames_i32` | トレイトメソッド | `codec-qoa` / `qoa` | インターリーブ左詰め `i32` へ復号する |
| `decode_frames_f64` | トレイトメソッド | `codec-qoa` / `qoa` | インターリーブ `f64` へ復号する |
| `seek_to_frame` | トレイトメソッド | `codec-qoa` / `qoa` | フレーム精度で指定位置へシーク（終端クランプ） |
| `reset` | トレイトメソッド（既定実装） | `codec-qoa` / `qoa` | 先頭フレーム `0` へ巻き戻す |

## 詳細リファレンス

### open

- **シグネチャ**: `pub fn open(mut reader: R, quota: &CodecQuota) -> CodecResult<Self>`（`where R: CodecRead + CodecSeek`）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: シーク可能なリーダー `reader` と [`CodecQuota`](../codec/CodecQuota.md) を受け取り、ファイルヘッダおよびフレーム構造を検証して `QoaDecoder<R>` を返します。
- **エラー条件**: マジック不一致は `InvalidMagic`、破損ヘッダ・フレーム長不一致は `CorruptHeader`、上限超過は `QuotaExceeded`、EOF は `UnexpectedEof`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#open`](../../examples/codec_qoa/QoaDecoder.md#open)

### is_streaming_header

- **シグネチャ**: `pub const fn is_streaming_header(&self) -> bool`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: ファイルヘッダの `samples` フィールドが `0`（ストリーミングモード）であれば `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#is_streaming_header`](../../examples/codec_qoa/QoaDecoder.md#is_streaming_header)

### raw_header_samples

- **シグネチャ**: `pub const fn raw_header_samples(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: ファイルヘッダに記録されていた生の `samples` 値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#raw_header_samples`](../../examples/codec_qoa/QoaDecoder.md#raw_header_samples)

### into_inner

- **シグネチャ**: `pub fn into_inner(self) -> R`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: デコーダを消費し、保持していた内部リーダー `R` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#into_inner`](../../examples/codec_qoa/QoaDecoder.md#into_inner)

### stream_info

- **シグネチャ**: `fn stream_info(&self) -> &AudioStreamInfo`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) への参照を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#stream_info`](../../examples/codec_qoa/QoaDecoder.md#stream_info)

### position_frames

- **シグネチャ**: `fn position_frames(&self) -> u64`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 現在のデコード位置（フレーム単位）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#position_frames`](../../examples/codec_qoa/QoaDecoder.md#position_frames)

### remaining_frames

- **シグネチャ**: `fn remaining_frames(&self) -> Option<u64>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 残りフレーム数を返します（オープン時に総フレーム数を確定するため常に `Some(n)`）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#remaining_frames`](../../examples/codec_qoa/QoaDecoder.md#remaining_frames)

### is_finished

- **シグネチャ**: `fn is_finished(&self) -> bool`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 終端到達済みの場合に `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#is_finished`](../../examples/codec_qoa/QoaDecoder.md#is_finished)

### decode_frames_f32

- **シグネチャ**: `fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ `f32` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: チャンネル倍数不一致は `InvalidDataLength`、破損データは `CorruptData`、EOF / I/O 異常は `UnexpectedEof` / `IoError`。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#decode_frames_f32`](../../examples/codec_qoa/QoaDecoder.md#decode_frames_f32)

### decode_frames_i16

- **シグネチャ**: `fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ `i16` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#decode_frames_i16`](../../examples/codec_qoa/QoaDecoder.md#decode_frames_i16)

### decode_frames_i32

- **シグネチャ**: `fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ左詰め `i32` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#decode_frames_i32`](../../examples/codec_qoa/QoaDecoder.md#decode_frames_i32)

### decode_frames_f64

- **シグネチャ**: `fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ `f64` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#decode_frames_f64`](../../examples/codec_qoa/QoaDecoder.md#decode_frames_f64)

### seek_to_frame

- **シグネチャ**: `fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: フレーム精度で指定位置へシーク（終端クランプ）し、実際のシーク先フレーム位置を返します。
- **エラー条件**: 破損フレームは `CorruptData`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#seek_to_frame`](../../examples/codec_qoa/QoaDecoder.md#seek_to_frame)

### reset

- **シグネチャ**: `fn reset(&mut self) -> CodecResult<()>`（`AudioDecoder` 既定実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 先頭フレーム `0` へ巻き戻します。
- **エラー条件**: `seek_to_frame` と同一です。
- **コード例**: [`examples/codec_qoa/QoaDecoder.md#reset`](../../examples/codec_qoa/QoaDecoder.md#reset)

## 関連型・クロスリファレンス

- [`QoaEncoder`](./QoaEncoder.md) — QOA ストリーミングエンコーダ
- [`QoaHeaderAndLms`](./types/QoaHeaderAndLms.md) — `QoaFrameHeader` / `QoaLms`
- [`AudioDecoder`](../codec/AudioDecoder.md) — 共通デコーダトレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`WaveSampleEncoding`](../codec/types/WaveSampleEncoding.md) — 共通サンプル符号化列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — 検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecRead` / `CodecSeek` / `SliceReader`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `open_decoder_from_bytes`
