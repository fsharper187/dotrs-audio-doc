[仕様トップ](../index.md) > [codec_aiff_au](./index.md) > AuDecoder ｜ [この型のコード例一覧へ](../../examples/codec_aiff_au/AuDecoder.md)

# AuDecoder

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::au::{decoder,header}`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-au"` / `dotrs_audio_codec` 側は `feature = "au"`
- **概要**: Sun Microsystems / NeXT `.au` / `.snd` コンテナのストリーミングデコーダとヘッダ仕様定数 3 件を提供します。24 バイト Big-Endian ヘッダおよび末尾 NUL パディング除去済みアノテーションを解析し、`data_size == AU_UNKNOWN_SIZE`（長さ未定）ストリームにも対応します。

## 定義・トレイト実装・関連定数

```rust
pub struct AuDecoder<'a> { /* 内部フィールド非公開 */ }
```

- **トレイト実装**: `AudioDecoder for AuDecoder<'_>`
- **関連定数（3 シンボル、定義: `crates/dotrs-audio-codec/src/au/header.rs`）**:
  - `pub const AU_MAGIC: u32 = 0x2E73_6E64;`（`b".snd"`）
  - `pub const AU_HEADER_MIN_BYTES: u32 = 24;`
  - `pub const AU_UNKNOWN_SIZE: u32 = 0xFFFF_FFFF;`
- **動作仕様**: `raw_data_size == AU_UNKNOWN_SIZE` かつストリーム長不明（`stream_len() == Ok(None)`）の場合は `remaining_frames()` が `None` を返し、EOF 到達まで逐次読み込み・クォータ監視を行います。`stream_len()` が既知なら利用可能バイト数から `total_frames` を確定します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `AU_MAGIC` | 定数（`u32`） | `codec-au` / `au` | `.au` / `.snd` マジック値（`0x2E73_6E64`） |
| `AU_HEADER_MIN_BYTES` | 定数（`u32`） | `codec-au` / `au` | AU ヘッダの最小バイト長（`24`） |
| `AU_UNKNOWN_SIZE` | 定数（`u32`） | `codec-au` / `au` | データサイズ未定を表す仕様定数（`0xFFFF_FFFF`） |
| `open` | 関連関数 | `codec-au` / `au` | シーク可能なストリームから AU / SND デコーダを開く |
| `annotation_bytes` | メソッド | `codec-au` / `au` | 末尾 NUL 除去済みアノテーションバイト列を返す |
| `annotation_str` | メソッド | `codec-au` / `au` | アノテーションを UTF-8 文字列として返す |
| `au_encoding` | メソッド（`const fn`） | `codec-au` / `au` | AU 固有のサンプル符号化種別を返す |
| `raw_data_size` | メソッド（`const fn`） | `codec-au` / `au` | ヘッダの生の `data_size` 値を返す |
| `stream_info` | トレイトメソッド | `codec-au` / `au` | ストリームメタ情報を返す |
| `position_frames` | トレイトメソッド | `codec-au` / `au` | 現在再生位置（フレーム単位）を返す |
| `remaining_frames` | トレイトメソッド | `codec-au` / `au` | 残りフレーム数を返す（未定時は `None`） |
| `is_finished` | トレイトメソッド | `codec-au` / `au` | 終端到達判定を返す |
| `decode_frames_f32` | トレイトメソッド | `codec-au` / `au` | インターリーブ `f32` へ復号する |
| `decode_frames_i16` | トレイトメソッド | `codec-au` / `au` | インターリーブ `i16` へ復号する |
| `decode_frames_i32` | トレイトメソッド | `codec-au` / `au` | インターリーブ左詰め `i32` へ復号する |
| `decode_frames_f64` | トレイトメソッド | `codec-au` / `au` | インターリーブ `f64` へ復号する |
| `seek_to_frame` | トレイトメソッド | `codec-au` / `au` | 指定フレーム位置へシークする |
| `reset` | トレイトメソッド（既定実装） | `codec-au` / `au` | 先頭フレーム `0` へ巻き戻す |

## 詳細リファレンス

### au_magic

- **シグネチャ**: `pub const AU_MAGIC: u32 = 0x2E73_6E64;`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: ASCII `".snd"` に対応する Big-Endian マジック定数です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#au_magic`](../../examples/codec_aiff_au/AuDecoder.md#au_magic)

### au_header_min_bytes

- **シグネチャ**: `pub const AU_HEADER_MIN_BYTES: u32 = 24;`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 6 個の 32-bit BE フィールドからなる最小 AU ヘッダ長（バイト）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#au_header_min_bytes`](../../examples/codec_aiff_au/AuDecoder.md#au_header_min_bytes)

### au_unknown_size

- **シグネチャ**: `pub const AU_UNKNOWN_SIZE: u32 = 0xFFFF_FFFF;`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: ストリーム終端までデータ長が継続することを示す `data_size` 特殊値です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#au_unknown_size`](../../examples/codec_aiff_au/AuDecoder.md#au_unknown_size)

### open

- **シグネチャ**: `pub fn open(mut reader: Box<dyn CodecReadSeek + 'a>, quota: &CodecQuota) -> CodecResult<Self>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: シーク可能なリーダーとクォータを受け取り、24 バイト BE ヘッダおよびアノテーションを検証して `AuDecoder<'a>` を返します。
- **エラー条件**: マジック不一致は `InvalidMagic`、`data_offset < 24` は `CorruptHeader`、未対応符号化コードは `UnsupportedEncoding`、チャンネル 0 は `InvalidChannelCount`、クォータ超過は `QuotaExceeded`、EOF 超過は `UnexpectedEof`。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#open`](../../examples/codec_aiff_au/AuDecoder.md#open)

### annotation_bytes

- **シグネチャ**: `pub fn annotation_bytes(&self) -> &[u8]`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: ヘッダ直後の末尾 NUL パディングを除去したアノテーションバイト列スライスを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#annotation_bytes`](../../examples/codec_aiff_au/AuDecoder.md#annotation_bytes)

### annotation_str

- **シグネチャ**: `pub fn annotation_str(&self) -> Option<&str>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: アノテーションが有効な UTF-8 であれば `Some(&str)`、非 UTF-8 バイト列を含む場合は `None` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#annotation_str`](../../examples/codec_aiff_au/AuDecoder.md#annotation_str)

### au_encoding

- **シグネチャ**: `pub const fn au_encoding(&self) -> AuSampleEncoding`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: AU 固有の [`AuSampleEncoding`](./types/AuSampleEncoding.md) を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#au_encoding`](../../examples/codec_aiff_au/AuDecoder.md#au_encoding)

### raw_data_size

- **シグネチャ**: `pub const fn raw_data_size(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: ヘッダに格納されていた生の `data_size` フィールド値を返します（未定時は `AU_UNKNOWN_SIZE`）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#raw_data_size`](../../examples/codec_aiff_au/AuDecoder.md#raw_data_size)

### stream_info

- **シグネチャ**: `fn stream_info(&self) -> &AudioStreamInfo`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) への参照を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#stream_info`](../../examples/codec_aiff_au/AuDecoder.md#stream_info)

### position_frames

- **シグネチャ**: `fn position_frames(&self) -> u64`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 現在のデコード位置（フレーム単位）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#position_frames`](../../examples/codec_aiff_au/AuDecoder.md#position_frames)

### remaining_frames

- **シグネチャ**: `fn remaining_frames(&self) -> Option<u64>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 残りフレーム数を返します。`raw_data_size == AU_UNKNOWN_SIZE` かつ `stream_len()` が不明の場合は `None` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#remaining_frames`](../../examples/codec_aiff_au/AuDecoder.md#remaining_frames)

### is_finished

- **シグネチャ**: `fn is_finished(&self) -> bool`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 終端到達済みの場合に `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#is_finished`](../../examples/codec_aiff_au/AuDecoder.md#is_finished)

### decode_frames_f32

- **シグネチャ**: `fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ `f32` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: チャンネル倍数不一致は `InvalidDataLength`、I/O 異常・EOF は `IoError` / `UnexpectedEof`。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#decode_frames_f32`](../../examples/codec_aiff_au/AuDecoder.md#decode_frames_f32)

### decode_frames_i16

- **シグネチャ**: `fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ `i16` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#decode_frames_i16`](../../examples/codec_aiff_au/AuDecoder.md#decode_frames_i16)

### decode_frames_i32

- **シグネチャ**: `fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ左詰め `i32` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#decode_frames_i32`](../../examples/codec_aiff_au/AuDecoder.md#decode_frames_i32)

### decode_frames_f64

- **シグネチャ**: `fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ `f64` バッファへ復号し、書き込みフレーム数を返します。
- **エラー条件**: `decode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#decode_frames_f64`](../../examples/codec_aiff_au/AuDecoder.md#decode_frames_f64)

### seek_to_frame

- **シグネチャ**: `fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>`（`AudioDecoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 指定フレーム位置へシークします（総フレーム数が既知の場合は終端でクランプ）。
- **エラー条件**: I/O 異常は `IoError`、シーク範囲外は `SeekOutOfRange`。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#seek_to_frame`](../../examples/codec_aiff_au/AuDecoder.md#seek_to_frame)

### reset

- **シグネチャ**: `fn reset(&mut self) -> CodecResult<()>`（`AudioDecoder` 既定実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 先頭フレーム `0` へ巻き戻します。
- **エラー条件**: `seek_to_frame` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuDecoder.md#reset`](../../examples/codec_aiff_au/AuDecoder.md#reset)

## 関連型・クロスリファレンス

- [`AuEncoderAndHelpers`](./AuEncoderAndHelpers.md) — AU / SND エンコーダ・一括ヘルパー
- [`AuSampleEncoding`](./types/AuSampleEncoding.md) — サンプル符号化形式列挙型
- [`AudioDecoder`](../codec/AudioDecoder.md) — 共通デコーダトレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecErrorKind` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — 検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecReadSeek` / `SliceReader`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `pump_decoder_to_stream`
- [`G711AndAdpcm`](../codec/G711Codec.md) — `alaw_decode_i16` / `mulaw_decode_i16`
