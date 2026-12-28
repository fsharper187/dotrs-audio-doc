[仕様トップ](../index.md) > [codec_aiff_au](./index.md) > AiffEncoder ｜ [この型のコード例一覧へ](../../examples/codec_aiff_au/AiffEncoder.md)

# AiffEncoder

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::aiff::{encoder,container,ima4}`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-aiff"` / `dotrs_audio_codec` 側は `feature = "aiff"`
- **概要**: Apple AIFF / AIFF-C コンテナの予約ヘッダ書き出しから波形符号化・`finalize` 時のサイズ確定パッチまでを担うストリーミングエンコーダと、仕様定数 3 件を提供します。

## 定義・トレイト実装・関連定数

```rust
pub struct AiffEncoder<'a> { /* 内部フィールド非公開 */ }
```

- **トレイト実装**: `AudioEncoder for AiffEncoder<'_>`
- **関連定数（3 シンボル）**:
  - `pub const AIFC_VERSION_1: u32 = 0xA280_5140;`（定義: `crates/dotrs-audio-codec/src/aiff/container.rs`）
  - `pub const IMA4_PACKET_BYTES_PER_CHANNEL: usize = 34;`（定義: `crates/dotrs-audio-codec/src/aiff/ima4.rs`）
  - `pub const IMA4_SAMPLES_PER_PACKET: usize = 64;`（定義: `crates/dotrs-audio-codec/src/aiff/ima4.rs`）
- **コンテナ確定動作**:
  - `create` 時点で `FORM` /（必要時 `FVER`）/ `COMM` / `SSND` の予約ヘッダを書き出します。
  - `finalize` 時に奇数データ長パディング・`FORM` サイズ・`COMM.numSampleFrames`・`SSND` チャンクサイズをシークバックして確定・フラッシュします。
  - `AiffContainerMode::Auto` は非圧縮 BE LPCM かつ `compression_type == None` なら `AIFF`、それ以外は `AIFC` を自動選択します。
  - `ima4` モードはパケット間でチャンネル別 `step_index` を保持し、`finalize` 時に未フラッシュ端数フレームをゼロパディングして書き出します。`ima4_comm_packet_count(true)` 指定時は `COMM.numSampleFrames` にパケット数を記録します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `AIFC_VERSION_1` | 定数（`u32`） | `codec-aiff` / `aiff` | AIFF-C の `FVER` チャンクバージョン定数（`0xA280_5140`） |
| `IMA4_PACKET_BYTES_PER_CHANNEL` | 定数（`usize`） | `codec-aiff` / `aiff` | QuickTime `ima4` の 1ch・1 パケットあたりバイト数（`34`） |
| `IMA4_SAMPLES_PER_PACKET` | 定数（`usize`） | `codec-aiff` / `aiff` | QuickTime `ima4` の 1 パケットあたりサンプルフレーム数（`64`） |
| `create` | 関連関数 | `codec-aiff` / `aiff` | 予約ヘッダを書き出し AIFF / AIFF-C エンコーダを作成する |
| `stream_info` | トレイトメソッド | `codec-aiff` / `aiff` | 出力ストリーム情報を返す |
| `written_frames` | トレイトメソッド | `codec-aiff` / `aiff` | 書き込み済み総フレーム数を返す |
| `is_finalized` | トレイトメソッド | `codec-aiff` / `aiff` | コンテナ確定済みかを返す |
| `encode_frames_f32` | トレイトメソッド | `codec-aiff` / `aiff` | `f32` サンプルを符号化して書き込む |
| `encode_frames_i16` | トレイトメソッド | `codec-aiff` / `aiff` | `i16` サンプルを符号化して書き込む |
| `encode_frames_i32` | トレイトメソッド | `codec-aiff` / `aiff` | 左詰め `i32` サンプルを符号化して書き込む |
| `encode_frames_f64` | トレイトメソッド | `codec-aiff` / `aiff` | `f64` サンプルを符号化して書き込む |
| `encode_silence_frames` | トレイトメソッド | `codec-aiff` / `aiff` | 指定フレーム数の無音を高速書き込みする |
| `finalize` | トレイトメソッド | `codec-aiff` / `aiff` | 端数パケットとヘッダサイズ群を確定してフラッシュする |

## 詳細リファレンス

### aifc_version_1

- **シグネチャ**: `pub const AIFC_VERSION_1: u32 = 0xA280_5140;`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: Apple AIFF-C 仕様の `FVER` チャンクバージョン定数（`AIFCVersion1`）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#aifc_version_1`](../../examples/codec_aiff_au/AiffEncoder.md#aifc_version_1)

### ima4_packet_bytes_per_channel

- **シグネチャ**: `pub const IMA4_PACKET_BYTES_PER_CHANNEL: usize = 34;`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: QuickTime `ima4` の 1 チャンネル・1 パケットあたりバイト長（ヘッダ 2 バイト＋4-bit ADPCM データ 32 バイト）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#ima4_packet_bytes_per_channel`](../../examples/codec_aiff_au/AiffEncoder.md#ima4_packet_bytes_per_channel)

### ima4_samples_per_packet

- **シグネチャ**: `pub const IMA4_SAMPLES_PER_PACKET: usize = 64;`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: QuickTime `ima4` の 1 パケットあたりサンプルフレーム数です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#ima4_samples_per_packet`](../../examples/codec_aiff_au/AiffEncoder.md#ima4_samples_per_packet)

### create

- **シグネチャ**: `pub fn create(mut writer: Box<dyn CodecWriteSeek + 'a>, options: &AiffEncodeOptions) -> CodecResult<Self>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: シーク可能なライターと [`AiffEncodeOptions`](./types/AiffEncodeOptions.md) を受け取り、予約ヘッダを書き出して `AiffEncoder<'a>` を返します。
- **エラー条件**: `AiffContainerMode::Aiff` で非 BE LPCM を指定時は `UnsupportedEncoding`、標準 `AIFF` での `compression_type` 指定や FourCC と `AiffSampleEncoding` の不整合は `InvalidParameter`、クォータ超過は `QuotaExceeded`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#create`](../../examples/codec_aiff_au/AiffEncoder.md#create)

### stream_info

- **シグネチャ**: `fn stream_info(&self) -> &AudioStreamInfo`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 出力 [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) への参照を返します（`finalize` 完了後に `total_frames` および `data_byte_len` が更新されます）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#stream_info`](../../examples/codec_aiff_au/AiffEncoder.md#stream_info)

### written_frames

- **シグネチャ**: `fn written_frames(&self) -> u64`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 書き込み済みの総フレーム数を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#written_frames`](../../examples/codec_aiff_au/AiffEncoder.md#written_frames)

### is_finalized

- **シグネチャ**: `fn is_finalized(&self) -> bool`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `finalize` が正常完了済みであれば `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#is_finalized`](../../examples/codec_aiff_au/AiffEncoder.md#is_finalized)

### encode_frames_f32

- **シグネチャ**: `fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ `f32` サンプル列を符号化して書き込み、書き込んだフレーム数を返します。
- **エラー条件**: 確定済みは `AlreadyFinalized`、チャンネル倍数不一致は `InvalidDataLength`、サイズ上限超過は `ContainerSizeOverflow` / `QuotaExceeded`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#encode_frames_f32`](../../examples/codec_aiff_au/AiffEncoder.md#encode_frames_f32)

### encode_frames_i16

- **シグネチャ**: `fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ `i16` サンプル列を符号化して書き込み、書き込んだフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#encode_frames_i16`](../../examples/codec_aiff_au/AiffEncoder.md#encode_frames_i16)

### encode_frames_i32

- **シグネチャ**: `fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ左詰め `i32` サンプル列を符号化して書き込み、書き込んだフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#encode_frames_i32`](../../examples/codec_aiff_au/AiffEncoder.md#encode_frames_i32)

### encode_frames_f64

- **シグネチャ**: `fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ `f64` サンプル列を符号化して書き込み、書き込んだフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#encode_frames_f64`](../../examples/codec_aiff_au/AiffEncoder.md#encode_frames_f64)

### encode_silence_frames

- **シグネチャ**: `fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>`（`AudioEncoder` オーバーライド実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 指定フレーム数の無音を書き込みます。`LpcmU8` / `G711ALaw` / `G711MuLaw` / `Ima4Adpcm` では無音相当の `0i16` をバッチ符号化し、符号付き LPCM / IEEE Float では `write_zero_bytes` でゼロ埋めします。
- **エラー条件**: 確定済みは `AlreadyFinalized`、サイズ上限超過は `ContainerSizeOverflow` / `QuotaExceeded`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#encode_silence_frames`](../../examples/codec_aiff_au/AiffEncoder.md#encode_silence_frames)

### finalize

- **シグネチャ**: `fn finalize(&mut self) -> CodecResult<AudioStreamInfo>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `ima4` の未フラッシュ端数フレームをゼロパディングして書き出し、偶数境界パディングおよび `FORM`・`COMM.numSampleFrames`・`SSND` の各サイズフィールドをシークバック確定・フラッシュし、確定済み [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) を返します。
- **エラー条件**: 再呼び出しは `AlreadyFinalized`、`u32::MAX` 超過は `ContainerSizeOverflow`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AiffEncoder.md#finalize`](../../examples/codec_aiff_au/AiffEncoder.md#finalize)

## 関連型・クロスリファレンス

- [`AiffDecoder`](./AiffDecoder.md) — AIFF / AIFF-C ストリーミングデコーダ
- [`AiffHelpers`](./AiffHelpers.md) — 一括バイト列・ファイル書き出しヘルパー
- [`Ieee80Conversion`](./Ieee80Conversion.md) — `COMM.sampleRate` 用 80-bit IEEE 754 変換
- [`AiffEncodeOptions`](./types/AiffEncodeOptions.md) — エンコードオプション
- [`AiffContainerMode`](./types/AiffContainerMode.md) — コンテナ出力モード
- [`AiffSampleEncoding`](./types/AiffSampleEncoding.md) — サンプル符号化形式
- [`AudioEncoder`](../codec/AudioDecoder.md) — 共通エンコーダトレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecErrorKind` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — 検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecWriteSeek` / `VecWriter` / `FileWriter`
- [`G711AndAdpcm`](../codec/G711Codec.md) — `alaw_encode_i16` / `mulaw_encode_i16`
