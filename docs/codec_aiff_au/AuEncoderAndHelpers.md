[仕様トップ](../index.md) > [codec_aiff_au](./index.md) > AuEncoderAndHelpers ｜ [この型のコード例一覧へ](../../examples/codec_aiff_au/AuEncoderAndHelpers.md)

# AuEncoderAndHelpers

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::au::{encoder,mod}` および `dotrs_audio::codec_bridge`）
- **Feature 条件**: エンコーダとメモリ版は `codec-au` / `au`、ファイル版はさらに `fs`（`*_with_options` 2 関数は `dotrs_audio` 専用）
- **概要**: Sun Microsystems / NeXT `.au` / `.snd` のストリーミングエンコーダ `AuEncoder<'a>` と、メモリ一括エンコード・ファイル書き出し・`AudioError` ブリッジ関数 10 件（計 11 公開シンボル）を収録しています。

## 定義・トレイト実装・関連定数

```rust
pub struct AuEncoder<'a> { /* 内部フィールド非公開 */ }
```

- **トレイト実装**: `AudioEncoder for AuEncoder<'_>`
- **ヘッダ書き出し・確定動作**:
  - `create` 時に `AU_MAGIC`・8 バイト境界パディング済み `data_offset`・`AU_UNKNOWN_SIZE`（仮値）・符号化コード・サンプルレート・チャンネル数・アノテーションを書き出します。
  - アノテーション非空時は最低 1 バイトの NUL 終端を付与したうえで 8 バイト境界に切り上げパディングし、`quota.validate_metadata_bytes` で検証します。
  - `finalize` 時に `data_bytes <= u32::MAX - 1` なら実データ長をオフセット `8` へシークバック書き込みし、超過時は `AU_UNKNOWN_SIZE` を維持します。
  - `encode_silence_frames` はオーバーライド実装済みです（`G711MuLaw` / `G711ALaw` は `0i16` バッチ符号化、その他 LPCM / IEEE Float は `write_zero_bytes` でゼロ埋め）。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `create` | 関連関数 | `codec-au` / `au` | ヘッダを書き出し AU / SND エンコーダを作成する |
| `stream_info` | トレイトメソッド | `codec-au` / `au` | 出力ストリーム情報を返す |
| `written_frames` | トレイトメソッド | `codec-au` / `au` | 書き込み済み総フレーム数を返す |
| `is_finalized` | トレイトメソッド | `codec-au` / `au` | 確定済みかを返す |
| `encode_frames_f32` | トレイトメソッド | `codec-au` / `au` | `f32` サンプルを符号化して書き込む |
| `encode_frames_i16` | トレイトメソッド | `codec-au` / `au` | `i16` サンプルを符号化して書き込む |
| `encode_frames_i32` | トレイトメソッド | `codec-au` / `au` | 左詰め `i32` サンプルを符号化して書き込む |
| `encode_frames_f64` | トレイトメソッド | `codec-au` / `au` | `f64` サンプルを符号化して書き込む |
| `encode_silence_frames` | トレイトメソッド | `codec-au` / `au` | 指定フレーム数の無音を高速書き込みする |
| `finalize` | トレイトメソッド | `codec-au` / `au` | `data_size` ヘッダを確定しフラッシュする |
| `encode_au_bytes_f32` | 自由関数 | `codec-au` / `au` | `f32` サンプル列を AU / SND バイト列へ一括エンコード |
| `encode_au_bytes_f64` | 自由関数 | `codec-au` / `au` | `f64` サンプル列を AU / SND バイト列へ一括エンコード |
| `encode_au_bytes_i16` | 自由関数 | `codec-au` / `au` | `i16` サンプル列を AU / SND バイト列へ一括エンコード |
| `encode_au_bytes_i32` | 自由関数 | `codec-au` / `au` | 左詰め `i32` サンプル列を AU / SND バイト列へ一括エンコード |
| `write_au_file_f32` | 自由関数 | `all(codec-au, fs)` / `all(au, fs)` | `f32` サンプル列を AU / SND ファイルへ書き出し |
| `write_au_file_f64` | 自由関数 | `all(codec-au, fs)` / `all(au, fs)` | `f64` サンプル列を AU / SND ファイルへ書き出し |
| `write_au_file_i16` | 自由関数 | `all(codec-au, fs)` / `all(au, fs)` | `i16` サンプル列を AU / SND ファイルへ書き出し |
| `write_au_file_i32` | 自由関数 | `all(codec-au, fs)` / `all(au, fs)` | 左詰め `i32` サンプル列を AU / SND ファイルへ書き出し |
| `encode_au_bytes_with_options` | ブリッジ関数 | `dotrs_audio` 専用: `codec-au` | `AudioError` 返却の `f32` 一括エンコードブリッジ |
| `write_au_file_with_options` | ブリッジ関数 | `dotrs_audio` 専用: `all(codec-au, fs)` | `AudioError` 返却の `f32` ファイル書き出しブリッジ |

## 詳細リファレンス

### create

- **シグネチャ**: `pub fn create(mut writer: Box<dyn CodecWriteSeek + 'a>, options: &AuEncodeOptions) -> CodecResult<Self>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: シーク可能なライターと [`AuEncodeOptions`](./types/AuEncodeOptions.md) を受け取り、24 バイト BE ヘッダおよびアノテーション領域を書き出して `AuEncoder<'a>` を返します。
- **エラー条件**: クォータ超過は `QuotaExceeded`、チャンネル・サンプルレート異常は `InvalidChannelCount` / `InvalidSampleRate`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#create`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#create)

### stream_info

- **シグネチャ**: `fn stream_info(&self) -> &AudioStreamInfo`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 出力 [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) への参照を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#stream_info`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#stream_info)

### written_frames

- **シグネチャ**: `fn written_frames(&self) -> u64`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 書き込み済みの総フレーム数を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#written_frames`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#written_frames)

### is_finalized

- **シグネチャ**: `fn is_finalized(&self) -> bool`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 確定済みなら `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#is_finalized`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#is_finalized)

### encode_frames_f32

- **シグネチャ**: `fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ `f32` サンプル列を符号化して書き込み、書き込みフレーム数を返します。
- **エラー条件**: 確定済みは `AlreadyFinalized`、チャンネル倍数不一致は `InvalidDataLength`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_f32`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_f32)

### encode_frames_i16

- **シグネチャ**: `fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ `i16` サンプル列を符号化して書き込み、書き込みフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_i16`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_i16)

### encode_frames_i32

- **シグネチャ**: `fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ左詰め `i32` サンプル列を符号化して書き込み、書き込みフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_i32`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_i32)

### encode_frames_f64

- **シグネチャ**: `fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: インターリーブ `f64` サンプル列を符号化して書き込み、書き込みフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_f64`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_f64)

### encode_silence_frames

- **シグネチャ**: `fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>`（`AudioEncoder` オーバーライド実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 指定フレーム数の無音を高速書き込みします。`G711MuLaw` / `G711ALaw` は `0i16` をバッチ符号化し、その他は `write_zero_bytes` でゼロ埋めします。
- **エラー条件**: 確定済みは `AlreadyFinalized`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_silence_frames`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_silence_frames)

### finalize

- **シグネチャ**: `fn finalize(&mut self) -> CodecResult<AudioStreamInfo>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 実データ長が `u32::MAX - 1` 以下ならヘッダオフセット `8` へシークバック記録し、超過時は `AU_UNKNOWN_SIZE` を維持してフラッシュし、確定済み [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) を返します。
- **エラー条件**: 再呼び出しは `AlreadyFinalized`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#finalize`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#finalize)

### encode_au_bytes_f32

- **シグネチャ**: `pub fn encode_au_bytes_f32(interleaved: &[f32], options: &AuEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: `f32` サンプル列を AU / SND バイト列へ一括エンコードします。
- **エラー条件**: チャンネル倍数不一致は `InvalidDataLength`、メモリ上限・クォータ超過は `QuotaExceeded`。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_f32`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_f32)

### encode_au_bytes_f64

- **シグネチャ**: `pub fn encode_au_bytes_f64(interleaved: &[f64], options: &AuEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: `f64` サンプル列を AU / SND バイト列へ一括エンコードします。
- **エラー条件**: `encode_au_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_f64`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_f64)

### encode_au_bytes_i16

- **シグネチャ**: `pub fn encode_au_bytes_i16(interleaved: &[i16], options: &AuEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: `i16` サンプル列を AU / SND バイト列へ一括エンコードします。
- **エラー条件**: `encode_au_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_i16`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_i16)

### encode_au_bytes_i32

- **シグネチャ**: `pub fn encode_au_bytes_i32(interleaved: &[i32], options: &AuEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 左詰め `i32` サンプル列を AU / SND バイト列へ一括エンコードします。
- **エラー条件**: `encode_au_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_i32`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_i32)

### write_au_file_f32

- **シグネチャ**: `pub fn write_au_file_f32(path: impl AsPath, interleaved: &[f32], options: &AuEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-au, fs)` / `dotrs_audio_codec`: `all(au, fs)`
- **引数 / 戻り値**: `f32` サンプル列を指定パスの AU / SND ファイルへ書き出します。
- **エラー条件**: I/O 異常は `IoError`、その他は `encode_au_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_f32`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_f32)

### write_au_file_f64

- **シグネチャ**: `pub fn write_au_file_f64(path: impl AsPath, interleaved: &[f64], options: &AuEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-au, fs)` / `dotrs_audio_codec`: `all(au, fs)`
- **引数 / 戻り値**: `f64` サンプル列を指定パスの AU / SND ファイルへ書き出します。
- **エラー条件**: `write_au_file_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_f64`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_f64)

### write_au_file_i16

- **シグネチャ**: `pub fn write_au_file_i16(path: impl AsPath, interleaved: &[i16], options: &AuEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-au, fs)` / `dotrs_audio_codec`: `all(au, fs)`
- **引数 / 戻り値**: `i16` サンプル列を指定パスの AU / SND ファイルへ書き出します。
- **エラー条件**: `write_au_file_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_i16`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_i16)

### write_au_file_i32

- **シグネチャ**: `pub fn write_au_file_i32(path: impl AsPath, interleaved: &[i32], options: &AuEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-au, fs)` / `dotrs_audio_codec`: `all(au, fs)`
- **引数 / 戻り値**: 左詰め `i32` サンプル列を指定パスの AU / SND ファイルへ書き出します。
- **エラー条件**: `write_au_file_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_i32`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_i32)

### encode_au_bytes_with_options

- **シグネチャ**: `pub fn encode_au_bytes_with_options(interleaved: &[f32], options: &AuEncodeOptions) -> Result<Vec<u8>, AudioError>`
- **Feature**: `dotrs_audio` 専用: `codec-au`
- **引数 / 戻り値**: 内部で `encode_au_bytes_f32` を呼び出し、`map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。
- **エラー条件**: `encode_au_bytes_f32` のエラーを `AudioErrorKind` へ写像して返します。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_with_options`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_with_options)

### write_au_file_with_options

- **シグネチャ**: `pub fn write_au_file_with_options(path: impl AsPath, interleaved: &[f32], options: &AuEncodeOptions) -> Result<(), AudioError>`
- **Feature**: `dotrs_audio` 専用: `all(codec-au, fs)`
- **引数 / 戻り値**: 内部で `write_au_file_f32` を呼び出し、`map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。
- **エラー条件**: `write_au_file_f32` のエラーを `AudioErrorKind` へ写像して返します。
- **コード例**: [`examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_with_options`](../../examples/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_with_options)

## 関連型・クロスリファレンス

- [`AuDecoder`](./AuDecoder.md) — AU / SND ストリーミングデコーダ
- [`AuEncodeOptions`](./types/AuEncodeOptions.md) — エンコードオプション
- [`AuSampleEncoding`](./types/AuSampleEncoding.md) — サンプル符号化形式
- [`AudioEncoder`](../codec/AudioDecoder.md) — 共通エンコーダトレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecResult`
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecWriteSeek` / `VecWriter` / `FileWriter`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `map_codec_error`
- [`G711AndAdpcm`](../codec/G711Codec.md) — `alaw_encode_i16` / `mulaw_encode_i16`
- [`AudioError`](../core/types/AudioError.md) — 統合クレートエラー型
