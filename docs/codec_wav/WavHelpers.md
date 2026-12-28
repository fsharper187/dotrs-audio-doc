[仕様トップ](../index.md) > [codec_wav](./index.md) > WavHelpers ｜ [この型のコード例一覧へ](../../examples/codec_wav/WavHelpers.md)

# WavHelpers

[WavEncodeOptions](./WavEncodeOptions.md) とインターリーブ PCM スライスから、WAV / RF64 / Wave64 バイト列またはファイルをワンショット生成するヘルパ関数群（計 10 シンボル）です。

* **ファサード公開パス：** `dotrs_audio::codec::{encode_wav_bytes_f32, encode_wav_bytes_f64, encode_wav_bytes_i16, encode_wav_bytes_i32, write_wav_file_f32, write_wav_file_f64, write_wav_file_i16, write_wav_file_i32, encode_wav_bytes_with_options, write_wav_file_with_options}`
* **基盤クレート公開パス：** 1〜8 は `dotrs_audio_codec` で公開、9〜10 は `dotrs-audio` 固有ブリッジ（`dotrs_audio::codec` / `dotrs_audio::codec_bridge`）
* **関連参照：** [WavEncodeOptions](./WavEncodeOptions.md) / [CodecError](../codec/types/CodecError.md) / `map_codec_error`（[CodecError](../codec/types/CodecError.md#map_codec_error)） / `AudioError`（[core ドメイン](../core/index.md)）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## API 一覧

| 関数 | `dotrs-audio` Feature | `codec` クレート Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `encode_wav_bytes_f32` | `codec-wav` | `wav` | `f32` をバイト列へ一括符号化 |
| `encode_wav_bytes_f64` | `codec-wav` | `wav` | `f64` をバイト列へ一括符号化 |
| `encode_wav_bytes_i16` | `codec-wav` | `wav` | `i16` をバイト列へ一括符号化 |
| `encode_wav_bytes_i32` | `codec-wav` | `wav` | 左詰め `i32` をバイト列へ一括符号化 |
| `write_wav_file_f32` | `codec-wav` + `fs` | `wav` + `fs` | `f32` をファイルへ書き出し |
| `write_wav_file_f64` | `codec-wav` + `fs` | `wav` + `fs` | `f64` をファイルへ書き出し |
| `write_wav_file_i16` | `codec-wav` + `fs` | `wav` + `fs` | `i16` をファイルへ書き出し |
| `write_wav_file_i32` | `codec-wav` + `fs` | `wav` + `fs` | 左詰め `i32` をファイルへ書き出し |
| `encode_wav_bytes_with_options` | `codec-wav` | ブリッジ固有 | `AudioError` 版 `encode_wav_bytes_f32` |
| `write_wav_file_with_options` | `codec-wav` + `fs` | ブリッジ固有 | `AudioError` 版 `write_wav_file_f32` |

---

## API リファレンス

### encode_wav_bytes_f32

[コード例を見る](../../examples/codec_wav/WavHelpers.md#encode_wav_bytes_f32)

```rust
pub fn encode_wav_bytes_f32(
    interleaved: &[f32],
    options: &WavEncodeOptions,
) -> CodecResult<Vec<u8>>
```

`VecWriter::new(options.quota().max_memory_encode_bytes())` 経由で `f32` サンプル列を一括符号化して返します。

### encode_wav_bytes_f64

[コード例を見る](../../examples/codec_wav/WavHelpers.md#encode_wav_bytes_f64)

```rust
pub fn encode_wav_bytes_f64(
    interleaved: &[f64],
    options: &WavEncodeOptions,
) -> CodecResult<Vec<u8>>
```

`f64` サンプル列を WAV 系バイト列へ一括符号化して返します。

### encode_wav_bytes_i16

[コード例を見る](../../examples/codec_wav/WavHelpers.md#encode_wav_bytes_i16)

```rust
pub fn encode_wav_bytes_i16(
    interleaved: &[i16],
    options: &WavEncodeOptions,
) -> CodecResult<Vec<u8>>
```

`i16` サンプル列を WAV 系バイト列へ一括符号化して返します。

### encode_wav_bytes_i32

[コード例を見る](../../examples/codec_wav/WavHelpers.md#encode_wav_bytes_i32)

```rust
pub fn encode_wav_bytes_i32(
    interleaved: &[i32],
    options: &WavEncodeOptions,
) -> CodecResult<Vec<u8>>
```

左詰めフルスケール `i32` サンプル列を WAV 系バイト列へ一括符号化して返します。

### write_wav_file_f32

[コード例を見る](../../examples/codec_wav/WavHelpers.md#write_wav_file_f32)

```rust
pub fn write_wav_file_f32(
    path: impl AsPath,
    interleaved: &[f32],
    options: &WavEncodeOptions,
) -> CodecResult<()>
```

`FileWriter::create(path)` 経由で `f32` サンプル列を WAV 系ファイルへ書き出します（`fs` Feature 必須）。

### write_wav_file_f64

[コード例を見る](../../examples/codec_wav/WavHelpers.md#write_wav_file_f64)

```rust
pub fn write_wav_file_f64(
    path: impl AsPath,
    interleaved: &[f64],
    options: &WavEncodeOptions,
) -> CodecResult<()>
```

`f64` サンプル列を WAV 系ファイルへ書き出します（`fs` Feature 必須）。

### write_wav_file_i16

[コード例を見る](../../examples/codec_wav/WavHelpers.md#write_wav_file_i16)

```rust
pub fn write_wav_file_i16(
    path: impl AsPath,
    interleaved: &[i16],
    options: &WavEncodeOptions,
) -> CodecResult<()>
```

`i16` サンプル列を WAV 系ファイルへ書き出します（`fs` Feature 必須）。

### write_wav_file_i32

[コード例を見る](../../examples/codec_wav/WavHelpers.md#write_wav_file_i32)

```rust
pub fn write_wav_file_i32(
    path: impl AsPath,
    interleaved: &[i32],
    options: &WavEncodeOptions,
) -> CodecResult<()>
```

左詰めフルスケール `i32` サンプル列を WAV 系ファイルへ書き出します（`fs` Feature 必須）。

### encode_wav_bytes_with_options

[コード例を見る](../../examples/codec_wav/WavHelpers.md#encode_wav_bytes_with_options)

```rust
pub fn encode_wav_bytes_with_options(
    interleaved: &[f32],
    options: &WavEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

`encode_wav_bytes_f32` を呼び出し、エラーを `map_codec_error` で `AudioError` へ変換する `dotrs-audio` ブリッジ関数です。

### write_wav_file_with_options

[コード例を見る](../../examples/codec_wav/WavHelpers.md#write_wav_file_with_options)

```rust
pub fn write_wav_file_with_options(
    path: impl AsPath,
    interleaved: &[f32],
    options: &WavEncodeOptions,
) -> Result<(), AudioError>
```

`write_wav_file_f32` を呼び出し、エラーを `map_codec_error` で `AudioError` へ変換する `dotrs-audio` ブリッジ関数です（`codec-wav` + `fs` Feature 必須）。
