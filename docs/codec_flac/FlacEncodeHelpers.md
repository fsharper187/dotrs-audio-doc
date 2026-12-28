[仕様トップ](../index.md) > [codec_flac](./index.md) > FlacEncodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_flac/FlacEncodeHelpers.md)

# FlacEncodeHelpers

サンプル列を FLAC バイト列またはファイルへ一括符号化するための自由関数群（計 13 関数）です。`dotrs-audio-codec` のインメモリ／ファイル関数と、`dotrs-audio` ブリッジ層の `AudioError` 対応関数を収録しています。

* **所属クレート：** `dotrs_audio_codec`（9 関数）・`dotrs_audio`（4 関数）
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!IMPORTANT]
> **左詰めフルスケール `i32` と右詰め生真値 `i32` の違い**
> * `encode_flac_bytes_i32` は 32-bit **左詰めフルスケール** `i32` を入力として受け取ります。
> * `encode_flac_i32`・`write_flac_file_i32`・`encode_flac_i32_with_options`・`write_flac_i32_file_with_options` は宣言ビット深度の **右詰め生真値** `i32` を入力として受け取り、範囲外値は `InvalidParameter`（ブリッジ層では `AudioErrorKind::InvalidParameter`）を返します。

インメモリ関数はいずれも内部で `VecWriter::new(options.quota().max_memory_encode_bytes())` を使用します。

---

## 関数一覧

### `dotrs-audio-codec` インメモリ関数（`#[cfg(feature = "flac")]`）

| 関数 | 入力表現 | 戻り値 | コード例 |
| :--- | :--- | :--- | :--- |
| `encode_flac_bytes_f32` | 正規化 `f32` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_f32) |
| `encode_flac_bytes_f64` | 正規化 `f64` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_f64) |
| `encode_flac_bytes_i16` | `i16` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_i16) |
| `encode_flac_bytes_i32` | 左詰めフルスケール `i32` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_i32) |
| `encode_flac_i32` | 右詰め生真値 `i32` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_i32) |

### `dotrs-audio-codec` ファイル関数（`#[cfg(all(feature = "flac", feature = "fs"))]`）

| 関数 | 入力表現 | 戻り値 | コード例 |
| :--- | :--- | :--- | :--- |
| `write_flac_file_f32` | 正規化 `f32` | `CodecResult<()>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_f32) |
| `write_flac_file_f64` | 正規化 `f64` | `CodecResult<()>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_f64) |
| `write_flac_file_i16` | `i16` | `CodecResult<()>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_i16) |
| `write_flac_file_i32` | 右詰め生真値 `i32` | `CodecResult<()>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_i32) |

### `dotrs-audio` ブリッジ関数（`#[cfg(feature = "codec-flac")]` / `#[cfg(all(feature = "codec-flac", feature = "fs"))]`）

| 関数 | Feature | 入力表現 | 戻り値 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_flac_bytes_with_options` | `codec-flac` | 正規化 `f32` | `Result<Vec<u8>, AudioError>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_with_options) |
| `encode_flac_i32_with_options` | `codec-flac` | 右詰め生真値 `i32` | `Result<Vec<u8>, AudioError>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_i32_with_options) |
| `write_flac_file_with_options` | `all(codec-flac, fs)` | 正規化 `f32` | `Result<(), AudioError>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_with_options) |
| `write_flac_i32_file_with_options` | `all(codec-flac, fs)` | 右詰め生真値 `i32` | `Result<(), AudioError>` | [例](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_i32_file_with_options) |

※ファイル関数の `AsPath` は `dotrs::System::IO::AsPath` です。

---

## `dotrs-audio-codec` インメモリ関数詳細

### encode_flac_bytes_f32

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_f32)

```rust
pub fn encode_flac_bytes_f32(
    interleaved: &[f32],
    options: &FlacEncodeOptions,
) -> CodecResult<Vec<u8>>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** [FlacEncodeOptions](./types/FlacEncodeOptions.md) を用いて `f32` インターリーブ列を FLAC バイト列へ一括符号化します。

### encode_flac_bytes_f64

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_f64)

```rust
pub fn encode_flac_bytes_f64(
    interleaved: &[f64],
    options: &FlacEncodeOptions,
) -> CodecResult<Vec<u8>>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** `f64` インターリーブ列を FLAC バイト列へ一括符号化します。

### encode_flac_bytes_i16

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_i16)

```rust
pub fn encode_flac_bytes_i16(
    interleaved: &[i16],
    options: &FlacEncodeOptions,
) -> CodecResult<Vec<u8>>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** `i16` インターリーブ列を FLAC バイト列へ一括符号化します。

### encode_flac_bytes_i32

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_i32)

```rust
pub fn encode_flac_bytes_i32(
    interleaved: &[i32],
    options: &FlacEncodeOptions,
) -> CodecResult<Vec<u8>>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** **左詰めフルスケール `i32`** インターリーブ列を `FlacEncoder::encode_frames_i32` 経由で FLAC バイト列へ一括符号化します。

### encode_flac_i32

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_i32)

```rust
pub fn encode_flac_i32(
    interleaved_raw: &[i32],
    options: &FlacEncodeOptions,
) -> CodecResult<Vec<u8>>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** 宣言ビット深度の **右詰め生真値 `i32`** インターリーブ列を `FlacEncoder::encode_i32` 経由で完全可逆符号化します。

---

## `dotrs-audio-codec` ファイル関数詳細

### write_flac_file_f32

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn write_flac_file_f32(
    path: impl AsPath,
    interleaved: &[f32],
    options: &FlacEncodeOptions,
) -> CodecResult<()>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** `f32` インターリーブ列を `FileWriter::create` 経由で FLAC ファイルへ書き出します。

### write_flac_file_f64

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_f64)

```rust
#[cfg(feature = "fs")]
pub fn write_flac_file_f64(
    path: impl AsPath,
    interleaved: &[f64],
    options: &FlacEncodeOptions,
) -> CodecResult<()>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** `f64` インターリーブ列を FLAC ファイルへ書き出します。

### write_flac_file_i16

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_i16)

```rust
#[cfg(feature = "fs")]
pub fn write_flac_file_i16(
    path: impl AsPath,
    interleaved: &[i16],
    options: &FlacEncodeOptions,
) -> CodecResult<()>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** `i16` インターリーブ列を FLAC ファイルへ書き出します。

### write_flac_file_i32

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn write_flac_file_i32(
    path: impl AsPath,
    interleaved_raw: &[i32],
    options: &FlacEncodeOptions,
) -> CodecResult<()>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** 宣言ビット深度の **右詰め生真値 `i32`** インターリーブ列を FLAC ファイルへ完全可逆書き出しします。

---

## `dotrs-audio` ブリッジ関数詳細

### encode_flac_bytes_with_options

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_bytes_with_options)

```rust
#[cfg(feature = "codec-flac")]
pub fn encode_flac_bytes_with_options(
    interleaved: &[f32],
    options: &FlacEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(feature = "codec-flac")]`）
* **説明：** `encode_flac_bytes_f32` を呼び出し、`CodecError` を `map_codec_error` で `AudioError` へ変換して返します。

### encode_flac_i32_with_options

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#encode_flac_i32_with_options)

```rust
#[cfg(feature = "codec-flac")]
pub fn encode_flac_i32_with_options(
    interleaved_raw: &[i32],
    options: &FlacEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(feature = "codec-flac")]`）
* **説明：** `encode_flac_i32` のブリッジであり、**右詰め生真値 `i32`** を完全可逆符号化します。

### write_flac_file_with_options

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_file_with_options)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn write_flac_file_with_options(
    path: impl AsPath,
    interleaved: &[f32],
    options: &FlacEncodeOptions,
) -> Result<(), AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(all(feature = "codec-flac", feature = "fs"))]`）
* **説明：** `write_flac_file_f32` の `AudioError` ブリッジです。

### write_flac_i32_file_with_options

[コード例を見る](../../examples/codec_flac/FlacEncodeHelpers.md#write_flac_i32_file_with_options)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn write_flac_i32_file_with_options(
    path: impl AsPath,
    interleaved_raw: &[i32],
    options: &FlacEncodeOptions,
) -> Result<(), AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(all(feature = "codec-flac", feature = "fs"))]`）
* **説明：** `write_flac_file_i32` の `AudioError` ブリッジであり、**右詰め生真値 `i32`** を FLAC ファイルへ完全可逆書き出しします。
