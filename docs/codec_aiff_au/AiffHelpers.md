[仕様トップ](../index.md) > [codec_aiff_au](./index.md) > AiffHelpers ｜ [この型のコード例一覧へ](../../examples/codec_aiff_au/AiffHelpers.md)

# AiffHelpers

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::aiff` および `dotrs_audio::codec_bridge`）
- **Feature 条件**: メモリ版は `codec-aiff` / `aiff`、ファイル版はさらに `fs`（`*_with_options` 2 関数は `dotrs_audio` 専用）
- **概要**: AIFF / AIFF-C のメモリ一括エンコード関数 4 件、ファイル書き出し関数 4 件、および `AudioError` 返却の統合クレートブリッジ関数 2 件（計 10 公開シンボル）を収録しています。

## 定義・トレイト実装・関連定数

本ページに固有の型定義・定数はありません。すべての関数は [`AiffEncodeOptions`](./types/AiffEncodeOptions.md) を受け取り、`encode_aiff_bytes_*` は `VecWriter::new(options.quota().max_memory_encode_bytes())` によりメモリ上限を強制します。`AsPath` は `dotrs::System::IO::AsPath` です。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `encode_aiff_bytes_f32` | 自由関数 | `codec-aiff` / `aiff` | `f32` サンプル列を AIFF / AIFF-C バイト列へ一括エンコード |
| `encode_aiff_bytes_f64` | 自由関数 | `codec-aiff` / `aiff` | `f64` サンプル列を AIFF / AIFF-C バイト列へ一括エンコード |
| `encode_aiff_bytes_i16` | 自由関数 | `codec-aiff` / `aiff` | `i16` サンプル列を AIFF / AIFF-C バイト列へ一括エンコード |
| `encode_aiff_bytes_i32` | 自由関数 | `codec-aiff` / `aiff` | 左詰め `i32` サンプル列を AIFF / AIFF-C バイト列へ一括エンコード |
| `write_aiff_file_f32` | 自由関数 | `all(codec-aiff, fs)` / `all(aiff, fs)` | `f32` サンプル列を AIFF / AIFF-C ファイルへ書き出し |
| `write_aiff_file_f64` | 自由関数 | `all(codec-aiff, fs)` / `all(aiff, fs)` | `f64` サンプル列を AIFF / AIFF-C ファイルへ書き出し |
| `write_aiff_file_i16` | 自由関数 | `all(codec-aiff, fs)` / `all(aiff, fs)` | `i16` サンプル列を AIFF / AIFF-C ファイルへ書き出し |
| `write_aiff_file_i32` | 自由関数 | `all(codec-aiff, fs)` / `all(aiff, fs)` | 左詰め `i32` サンプル列を AIFF / AIFF-C ファイルへ書き出し |
| `encode_aiff_bytes_with_options` | ブリッジ関数 | `dotrs_audio` 専用: `codec-aiff` | `AudioError` 返却の `f32` 一括エンコードブリッジ |
| `write_aiff_file_with_options` | ブリッジ関数 | `dotrs_audio` 専用: `all(codec-aiff, fs)` | `AudioError` 返却の `f32` ファイル書き出しブリッジ |

## 詳細リファレンス

### encode_aiff_bytes_f32

- **シグネチャ**: `pub fn encode_aiff_bytes_f32(interleaved: &[f32], options: &AiffEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ `f32` 波形と [`AiffEncodeOptions`](./types/AiffEncodeOptions.md) から確定済み AIFF / AIFF-C バイト列を生成します。
- **エラー条件**: オプション不正は `InvalidParameter` / `UnsupportedEncoding`、チャンネル倍数不一致は `InvalidDataLength`、メモリ上限・クォータ超過は `QuotaExceeded`、サイズ超過は `ContainerSizeOverflow`。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_f32`](../../examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_f32)

### encode_aiff_bytes_f64

- **シグネチャ**: `pub fn encode_aiff_bytes_f64(interleaved: &[f64], options: &AiffEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ `f64` 波形から確定済み AIFF / AIFF-C バイト列を生成します。
- **エラー条件**: `encode_aiff_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_f64`](../../examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_f64)

### encode_aiff_bytes_i16

- **シグネチャ**: `pub fn encode_aiff_bytes_i16(interleaved: &[i16], options: &AiffEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ `i16` 波形から確定済み AIFF / AIFF-C バイト列を生成します。
- **エラー条件**: `encode_aiff_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_i16`](../../examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_i16)

### encode_aiff_bytes_i32

- **シグネチャ**: `pub fn encode_aiff_bytes_i32(interleaved: &[i32], options: &AiffEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: インターリーブ左詰め `i32` 波形から確定済み AIFF / AIFF-C バイト列を生成します。
- **エラー条件**: `encode_aiff_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_i32`](../../examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_i32)

### write_aiff_file_f32

- **シグネチャ**: `pub fn write_aiff_file_f32(path: impl AsPath, interleaved: &[f32], options: &AiffEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-aiff, fs)` / `dotrs_audio_codec`: `all(aiff, fs)`
- **引数 / 戻り値**: インターリーブ `f32` 波形を指定パスの AIFF / AIFF-C ファイルへ書き出します。
- **エラー条件**: ファイル作成・書き込み失敗は `IoError`、その他は `encode_aiff_bytes_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_f32`](../../examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_f32)

### write_aiff_file_f64

- **シグネチャ**: `pub fn write_aiff_file_f64(path: impl AsPath, interleaved: &[f64], options: &AiffEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-aiff, fs)` / `dotrs_audio_codec`: `all(aiff, fs)`
- **引数 / 戻り値**: インターリーブ `f64` 波形を指定パスの AIFF / AIFF-C ファイルへ書き出します。
- **エラー条件**: `write_aiff_file_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_f64`](../../examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_f64)

### write_aiff_file_i16

- **シグネチャ**: `pub fn write_aiff_file_i16(path: impl AsPath, interleaved: &[i16], options: &AiffEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-aiff, fs)` / `dotrs_audio_codec`: `all(aiff, fs)`
- **引数 / 戻り値**: インターリーブ `i16` 波形を指定パスの AIFF / AIFF-C ファイルへ書き出します。
- **エラー条件**: `write_aiff_file_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_i16`](../../examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_i16)

### write_aiff_file_i32

- **シグネチャ**: `pub fn write_aiff_file_i32(path: impl AsPath, interleaved: &[i32], options: &AiffEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-aiff, fs)` / `dotrs_audio_codec`: `all(aiff, fs)`
- **引数 / 戻り値**: インターリーブ左詰め `i32` 波形を指定パスの AIFF / AIFF-C ファイルへ書き出します。
- **エラー条件**: `write_aiff_file_f32` と同一です。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_i32`](../../examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_i32)

### encode_aiff_bytes_with_options

- **シグネチャ**: `pub fn encode_aiff_bytes_with_options(interleaved: &[f32], options: &AiffEncodeOptions) -> Result<Vec<u8>, AudioError>`
- **Feature**: `dotrs_audio` 専用: `codec-aiff`
- **引数 / 戻り値**: 内部で `encode_aiff_bytes_f32` を呼び出し、`map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。
- **エラー条件**: `encode_aiff_bytes_f32` のエラーを `AudioErrorKind` へ写像して返します。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_with_options`](../../examples/codec_aiff_au/AiffHelpers.md#encode_aiff_bytes_with_options)

### write_aiff_file_with_options

- **シグネチャ**: `pub fn write_aiff_file_with_options(path: impl AsPath, interleaved: &[f32], options: &AiffEncodeOptions) -> Result<(), AudioError>`
- **Feature**: `dotrs_audio` 専用: `all(codec-aiff, fs)`
- **引数 / 戻り値**: 内部で `write_aiff_file_f32` を呼び出し、`map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。
- **エラー条件**: `write_aiff_file_f32` のエラーを `AudioErrorKind` へ写像して返します。
- **コード例**: [`examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_with_options`](../../examples/codec_aiff_au/AiffHelpers.md#write_aiff_file_with_options)

## 関連型・クロスリファレンス

- [`AiffEncoder`](./AiffEncoder.md) — ストリーミングエンコーダ本体
- [`AiffEncodeOptions`](./types/AiffEncodeOptions.md) — エンコードオプション
- [`CodecError`](../codec/types/CodecError.md) — `CodecResult`
- [`CodecIo`](../codec/CodecIoStreams.md) — `VecWriter` / `FileWriter`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `map_codec_error`
- [`AudioError`](../core/types/AudioError.md) — 統合クレートエラー型
