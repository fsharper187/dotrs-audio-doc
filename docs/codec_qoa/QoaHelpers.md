[仕様トップ](../index.md) > [codec_qoa](./index.md) > QoaHelpers ｜ [この型のコード例一覧へ](../../examples/codec_qoa/QoaHelpers.md)

# QoaHelpers

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa` および `dotrs_audio::codec_bridge`）
- **Feature 条件**: メモリ版は `codec-qoa` / `qoa`、ファイル版はさらに `fs`（`*_with_options` 2 関数は `dotrs_audio` 専用）
- **概要**: QOA の一括デコード関数 4 件、一括エンコード関数 4 件、ファイル書き出し関数 4 件、および `AudioError` 返却の統合クレートブリッジ関数 2 件（計 14 公開シンボル）を収録しています。

## 定義・トレイト実装・関連定数

本ページに固有の型定義・定数はありません。`encode_qoa_bytes_*` は `VecWriter::new(options.quota().max_memory_encode_bytes())` でメモリ上限を強制し、`decode_qoa_bytes_*` は `decode_all_*` を通じて `CodecQuota` による確保上限を強制します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `decode_qoa_bytes_f32` | 自由関数 | `codec-qoa` / `qoa` | QOA バイト列を全フレーム `f32` へ一括デコード |
| `decode_qoa_bytes_f64` | 自由関数 | `codec-qoa` / `qoa` | QOA バイト列を全フレーム `f64` へ一括デコード |
| `decode_qoa_bytes_i16` | 自由関数 | `codec-qoa` / `qoa` | QOA バイト列を全フレーム `i16` へ一括デコード |
| `decode_qoa_bytes_i32` | 自由関数 | `codec-qoa` / `qoa` | QOA バイト列を全フレーム左詰め `i32` へ一括デコード |
| `encode_qoa_bytes_f32` | 自由関数 | `codec-qoa` / `qoa` | `f32` サンプル列を QOA バイト列へ一括エンコード |
| `encode_qoa_bytes_f64` | 自由関数 | `codec-qoa` / `qoa` | `f64` サンプル列を QOA バイト列へ一括エンコード |
| `encode_qoa_bytes_i16` | 自由関数 | `codec-qoa` / `qoa` | `i16` サンプル列を QOA バイト列へ一括エンコード |
| `encode_qoa_bytes_i32` | 自由関数 | `codec-qoa` / `qoa` | 左詰め `i32` サンプル列を QOA バイト列へ一括エンコード |
| `write_qoa_file_f32` | 自由関数 | `all(codec-qoa, fs)` / `all(qoa, fs)` | `f32` サンプル列を QOA ファイルへ書き出し |
| `write_qoa_file_f64` | 自由関数 | `all(codec-qoa, fs)` / `all(qoa, fs)` | `f64` サンプル列を QOA ファイルへ書き出し |
| `write_qoa_file_i16` | 自由関数 | `all(codec-qoa, fs)` / `all(qoa, fs)` | `i16` サンプル列を QOA ファイルへ書き出し |
| `write_qoa_file_i32` | 自由関数 | `all(codec-qoa, fs)` / `all(qoa, fs)` | 左詰め `i32` サンプル列を QOA ファイルへ書き出し |
| `encode_qoa_bytes_with_options` | ブリッジ関数 | `dotrs_audio` 専用: `codec-qoa` | `AudioError` 返却の `f32` 一括エンコードブリッジ |
| `write_qoa_file_with_options` | ブリッジ関数 | `dotrs_audio` 専用: `all(codec-qoa, fs)` | `AudioError` 返却の `f32` ファイル書き出しブリッジ |

## 詳細リファレンス

### decode_qoa_bytes_f32

- **シグネチャ**: `pub fn decode_qoa_bytes_f32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f32>)>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: QOA バイト列と [`CodecQuota`](../codec/CodecQuota.md) を受け取り、[`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) と全フレームのインターリーブ `f32` 波形を返します。
- **エラー条件**: マジック不一致は `InvalidMagic`、破損ヘッダ・データは `CorruptHeader` / `CorruptData`、上限超過は `QuotaExceeded`、EOF は `UnexpectedEof`。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_f32`](../../examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_f32)

### decode_qoa_bytes_f64

- **シグネチャ**: `pub fn decode_qoa_bytes_f64(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<f64>)>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: QOA バイト列を全フレーム `f64` 波形へ復号します。
- **エラー条件**: `decode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_f64`](../../examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_f64)

### decode_qoa_bytes_i16

- **シグネチャ**: `pub fn decode_qoa_bytes_i16(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i16>)>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: QOA バイト列を全フレーム `i16` 波形へ復号します。
- **エラー条件**: `decode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_i16`](../../examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_i16)

### decode_qoa_bytes_i32

- **シグネチャ**: `pub fn decode_qoa_bytes_i32(data: &[u8], quota: &CodecQuota) -> CodecResult<(AudioStreamInfo, Vec<i32>)>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: QOA バイト列を全フレーム左詰め `i32` 波形へ復号します。
- **エラー条件**: `decode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_i32`](../../examples/codec_qoa/QoaHelpers.md#decode_qoa_bytes_i32)

### encode_qoa_bytes_f32

- **シグネチャ**: `pub fn encode_qoa_bytes_f32(interleaved: &[f32], options: &QoaEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ `f32` 波形と [`QoaEncodeOptions`](./types/QoaEncodeOptions.md) から確定済み QOA バイト列を生成します。
- **エラー条件**: チャンネル倍数不一致・0 フレーム確定は `InvalidDataLength`、メモリ上限・クォータ超過は `QuotaExceeded`、静的モード上限超過は `ContainerSizeOverflow`。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_f32`](../../examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_f32)

### encode_qoa_bytes_f64

- **シグネチャ**: `pub fn encode_qoa_bytes_f64(interleaved: &[f64], options: &QoaEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ `f64` 波形から確定済み QOA バイト列を生成します。
- **エラー条件**: `encode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_f64`](../../examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_f64)

### encode_qoa_bytes_i16

- **シグネチャ**: `pub fn encode_qoa_bytes_i16(interleaved: &[i16], options: &QoaEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ `i16` 波形から確定済み QOA バイト列を生成します。
- **エラー条件**: `encode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_i16`](../../examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_i16)

### encode_qoa_bytes_i32

- **シグネチャ**: `pub fn encode_qoa_bytes_i32(interleaved: &[i32], options: &QoaEncodeOptions) -> CodecResult<Vec<u8>>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: インターリーブ左詰め `i32` 波形から確定済み QOA バイト列を生成します。
- **エラー条件**: `encode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_i32`](../../examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_i32)

### write_qoa_file_f32

- **シグネチャ**: `pub fn write_qoa_file_f32(path: impl AsPath, interleaved: &[f32], options: &QoaEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-qoa, fs)` / `dotrs_audio_codec`: `all(qoa, fs)`
- **引数 / 戻り値**: `f32` サンプル列を指定パスの QOA ファイルへ書き出します。
- **エラー条件**: I/O 異常は `IoError`、その他は `encode_qoa_bytes_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#write_qoa_file_f32`](../../examples/codec_qoa/QoaHelpers.md#write_qoa_file_f32)

### write_qoa_file_f64

- **シグネチャ**: `pub fn write_qoa_file_f64(path: impl AsPath, interleaved: &[f64], options: &QoaEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-qoa, fs)` / `dotrs_audio_codec`: `all(qoa, fs)`
- **引数 / 戻り値**: `f64` サンプル列を指定パスの QOA ファイルへ書き出します。
- **エラー条件**: `write_qoa_file_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#write_qoa_file_f64`](../../examples/codec_qoa/QoaHelpers.md#write_qoa_file_f64)

### write_qoa_file_i16

- **シグネチャ**: `pub fn write_qoa_file_i16(path: impl AsPath, interleaved: &[i16], options: &QoaEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-qoa, fs)` / `dotrs_audio_codec`: `all(qoa, fs)`
- **引数 / 戻り値**: `i16` サンプル列を指定パスの QOA ファイルへ書き出します。
- **エラー条件**: `write_qoa_file_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#write_qoa_file_i16`](../../examples/codec_qoa/QoaHelpers.md#write_qoa_file_i16)

### write_qoa_file_i32

- **シグネチャ**: `pub fn write_qoa_file_i32(path: impl AsPath, interleaved: &[i32], options: &QoaEncodeOptions) -> CodecResult<()>`
- **Feature**: `dotrs_audio`: `all(codec-qoa, fs)` / `dotrs_audio_codec`: `all(qoa, fs)`
- **引数 / 戻り値**: 左詰め `i32` サンプル列を指定パスの QOA ファイルへ書き出します。
- **エラー条件**: `write_qoa_file_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#write_qoa_file_i32`](../../examples/codec_qoa/QoaHelpers.md#write_qoa_file_i32)

### encode_qoa_bytes_with_options

- **シグネチャ**: `pub fn encode_qoa_bytes_with_options(interleaved: &[f32], options: &QoaEncodeOptions) -> Result<Vec<u8>, AudioError>`
- **Feature**: `dotrs_audio` 専用: `codec-qoa`
- **引数 / 戻り値**: 内部で `encode_qoa_bytes_f32` を呼び出し、`map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。
- **エラー条件**: `encode_qoa_bytes_f32` のエラーを `AudioErrorKind` へ写像して返します。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_with_options`](../../examples/codec_qoa/QoaHelpers.md#encode_qoa_bytes_with_options)

### write_qoa_file_with_options

- **シグネチャ**: `pub fn write_qoa_file_with_options(path: impl AsPath, interleaved: &[f32], options: &QoaEncodeOptions) -> Result<(), AudioError>`
- **Feature**: `dotrs_audio` 専用: `all(codec-qoa, fs)`
- **引数 / 戻り値**: 内部で `write_qoa_file_f32` を呼び出し、`map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。
- **エラー条件**: `write_qoa_file_f32` のエラーを `AudioErrorKind` へ写像して返します。
- **コード例**: [`examples/codec_qoa/QoaHelpers.md#write_qoa_file_with_options`](../../examples/codec_qoa/QoaHelpers.md#write_qoa_file_with_options)

## 関連型・クロスリファレンス

- [`QoaDecoder`](./QoaDecoder.md) — ストリーミングデコーダ
- [`QoaEncoder`](./QoaEncoder.md) — ストリーミングエンコーダ
- [`QoaEncodeOptions`](./types/QoaEncodeOptions.md) — エンコードオプション
- [`CodecTraits`](../codec/AudioDecoder.md) — `decode_all_*`
- [`CodecError`](../codec/types/CodecError.md) — `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — 検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `SliceReader` / `VecWriter` / `FileWriter`
- [`CodecBridge`](../codec/DecoderStreamBridge.md) — `map_codec_error` / `open_decoder_from_bytes`
- [`AudioError`](../core/types/AudioError.md) — 統合クレートエラー型
