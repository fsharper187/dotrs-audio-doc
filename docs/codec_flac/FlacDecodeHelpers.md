[仕様トップ](../index.md) > [codec_flac](./index.md) > FlacDecodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_flac/FlacDecodeHelpers.md)

# FlacDecodeHelpers

FLAC バイト列またはファイルを一括デコードするための自由関数群（計 13 関数）です。`dotrs-audio-codec` のインメモリ／ファイル関数と、`dotrs-audio` ブリッジ層の `AudioQuota` / `AudioError` 対応関数を収録しています。

* **所属クレート：** `dotrs_audio_codec`（9 関数）・`dotrs_audio`（4 関数）
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!IMPORTANT]
> **左詰めフルスケール `i32` と右詰め生真値 `i32` の違い**
> * `decode_flac_bytes_i32` は 32-bit **左詰めフルスケール** `i32` を返します。
> * `decode_flac_i32`・`decode_flac_i32_with_options`・`decode_flac_file_i32`・`decode_flac_bytes_to_i32`・`decode_flac_file_to_i32` はビットシフトなしの **生の符号付き真値** `i32`（例：24-bit なら `-8388608..=8388607`）を返します。

---

## 関数一覧

### `dotrs-audio-codec` インメモリ関数（`#[cfg(feature = "flac")]`）

| 関数 | 戻り値 | `i32` 表現 | コード例 |
| :--- | :--- | :--- | :--- |
| `decode_flac_bytes_f32` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_f32) |
| `decode_flac_bytes_f64` | `CodecResult<(AudioStreamInfo, Vec<f64>)>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_f64) |
| `decode_flac_bytes_i16` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_i16) |
| `decode_flac_bytes_i32` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | 左詰めフルスケール | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_i32) |
| `decode_flac_i32` | `CodecResult<(FlacStreamInfo, Vec<i32>)>` | 生真値（右詰め） | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_i32) |
| `decode_flac_i32_with_options` | `CodecResult<(FlacStreamInfo, Vec<i32>)>` | 生真値（右詰め） | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_i32_with_options) |

### `dotrs-audio-codec` ファイル関数（`#[cfg(all(feature = "flac", feature = "fs"))]`）

| 関数 | 戻り値 | `i32` 表現 | コード例 |
| :--- | :--- | :--- | :--- |
| `decode_flac_file_f32` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_f32) |
| `decode_flac_file_i16` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_i16) |
| `decode_flac_file_i32` | `CodecResult<(FlacStreamInfo, Vec<i32>)>` | 生真値（右詰め） | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_i32) |

### `dotrs-audio` ブリッジ関数（`#[cfg(feature = "codec-flac")]` / `#[cfg(all(feature = "codec-flac", feature = "fs"))]`）

| 関数 | Feature | 戻り値 | `i32` 表現 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode_flac_bytes_to_f32` | `codec-flac` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_to_f32) |
| `decode_flac_bytes_to_i32` | `codec-flac` | `Result<(FlacStreamInfo, Vec<i32>), AudioError>` | 生真値（右詰め） | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_to_i32) |
| `decode_flac_file_to_f32` | `all(codec-flac, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | 対象外 | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_to_f32) |
| `decode_flac_file_to_i32` | `all(codec-flac, fs)` | `Result<(FlacStreamInfo, Vec<i32>), AudioError>` | 生真値（右詰め） | [例](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_to_i32) |

※ファイル関数の `AsPath` は `dotrs::System::IO::AsPath` です。

---

## `dotrs-audio-codec` インメモリ関数詳細

### decode_flac_bytes_f32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_f32)

```rust
pub fn decode_flac_bytes_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** 既定オプション（MD5 検証有効）で `FlacDecoder::open_seekable` を開き、全フレームを `f32` へ一括復号します。

### decode_flac_bytes_f64

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_f64)

```rust
pub fn decode_flac_bytes_f64(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f64>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** 既定オプション（MD5 検証有効）で全フレームを `f64` へ一括復号します。

### decode_flac_bytes_i16

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_i16)

```rust
pub fn decode_flac_bytes_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** 既定オプション（MD5 検証有効）で全フレームを `i16` へ一括復号します。

### decode_flac_bytes_i32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_i32)

```rust
pub fn decode_flac_bytes_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** 既定オプション（MD5 検証有効）で全フレームを **左詰めフルスケール `i32`** へ一括復号します。生真値が必要な場合は [decode_flac_i32](#decode_flac_i32) を使用してください。

### decode_flac_i32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_i32)

```rust
pub fn decode_flac_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(FlacStreamInfo, Vec<i32>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** 既定オプション（MD5 検証有効）で [decode_flac_i32_with_options](#decode_flac_i32_with_options) を呼び出し、**生の符号付き真値 `i32`** と [FlacStreamInfo](./types/FlacStreamInfo.md) を返します。

### decode_flac_i32_with_options

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_i32_with_options)

```rust
pub fn decode_flac_i32_with_options(
    data: &[u8],
    options: &FlacDecodeOptions,
) -> CodecResult<(FlacStreamInfo, Vec<i32>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(feature = "flac")]`）
* **説明：** [FlacDecodeOptions](./types/FlacDecodeOptions.md) 指定付きで、1,024 サンプル固定長スタックチャンクを用いて **生の符号付き真値 `i32`** へ一括可逆復号します。
* **エラー条件：** 累積フレーム数または確保バイト数がクォータを超過した場合は `QuotaExceeded`、桁あふれは `ArithmeticOverflow`。

---

## `dotrs-audio-codec` ファイル関数詳細

### decode_flac_file_f32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn decode_flac_file_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** 指定パスから `FileReader::open` で FLAC ファイルを開き、全フレームを `f32` へ一括復号します。

### decode_flac_file_i16

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_i16)

```rust
#[cfg(feature = "fs")]
pub fn decode_flac_file_i16(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** 指定パスの FLAC ファイルから全フレームを `i16` へ一括復号します。

### decode_flac_file_i32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn decode_flac_file_i32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(FlacStreamInfo, Vec<i32>)>
```

* **定義元：** `dotrs_audio_codec::flac::mod`（`#[cfg(all(feature = "flac", feature = "fs"))]`）
* **説明：** 指定パスの FLAC ファイルから、1,024 サンプル固定長チャンク経由で **生の符号付き真値 `i32`** へ一括可逆復号します。

---

## `dotrs-audio` ブリッジ関数詳細

### decode_flac_bytes_to_f32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_to_f32)

```rust
#[cfg(feature = "codec-flac")]
pub fn decode_flac_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(feature = "codec-flac")]`）
* **説明：** `quota_to_codec_quota` と `map_codec_error` を経由して `decode_flac_bytes_f32` を呼び出します。

### decode_flac_bytes_to_i32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_bytes_to_i32)

```rust
#[cfg(feature = "codec-flac")]
pub fn decode_flac_bytes_to_i32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(FlacStreamInfo, Vec<i32>), AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(feature = "codec-flac")]`）
* **説明：** `decode_flac_i32` を経由して **生の符号付き真値 `i32`** へ一括可逆復号します。

### decode_flac_file_to_f32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_to_f32)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn decode_flac_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(all(feature = "codec-flac", feature = "fs"))]`）
* **説明：** `decode_flac_file_f32` の `AudioQuota` / `AudioError` ブリッジです。

### decode_flac_file_to_i32

[コード例を見る](../../examples/codec_flac/FlacDecodeHelpers.md#decode_flac_file_to_i32)

```rust
#[cfg(all(feature = "codec-flac", feature = "fs"))]
pub fn decode_flac_file_to_i32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(FlacStreamInfo, Vec<i32>), AudioError>
```

* **定義元：** `dotrs_audio::codec_bridge`（`#[cfg(all(feature = "codec-flac", feature = "fs"))]`）
* **説明：** `decode_flac_file_i32` の `AudioQuota` / `AudioError` ブリッジであり、**生の符号付き真値 `i32`** を返します。
