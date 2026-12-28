[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusEncodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusEncodeHelpers.md)

# OpusEncodeHelpers

インターリーブ PCM を Ogg Opus バイト列・ファイルへ一括符号化する自由関数群（計 10 件）です。`dotrs-audio-codec` の `CodecQuota` / `CodecResult` ベース関数 6 件と、`dotrs-audio` ブリッジ層の `AudioQuota` / `AudioError` 統合関数 4 件を収録します。

- **定義元：** `dotrs_audio_codec::opus`（6 件）、`dotrs_audio::codec_bridge`（4 件、`dotrs_audio::codec` でも再エクスポート）
- **関連補助型：** [OpusEncodeOptions](./types/OpusEncodeOptions.md), [OpusEncoderEnums](./types/OpusEncoderEnums.md)

## 収録関数一覧

| 関数 | Feature | 戻り値 | コード例 |
| :--- | :--- | :--- | :--- |
| `encode_opus_bytes_f32` | `opus` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_f32) |
| `encode_opus_bytes_f64` | `opus` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_f64) |
| `encode_opus_bytes_i16` | `opus` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_i16) |
| `encode_opus_bytes_i32` | `opus` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_i32) |
| `write_opus_file_f32` | `all(feature = "opus", feature = "fs")` | `CodecResult<()>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#write_opus_file_f32) |
| `write_opus_file_i16` | `all(feature = "opus", feature = "fs")` | `CodecResult<()>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#write_opus_file_i16) |
| `encode_opus_bytes` | `codec-opus` | `Result<Vec<u8>, AudioError>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes) |
| `encode_opus_bytes_with_options` | `codec-opus` | `Result<Vec<u8>, AudioError>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_with_options) |
| `encode_opus_file` | `all(feature = "codec-opus", feature = "fs")` | `Result<(), AudioError>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_file) |
| `write_opus_file_with_options` | `all(feature = "codec-opus", feature = "fs")` | `Result<(), AudioError>` | [例](../../examples/codec_opus/OpusEncodeHelpers.md#write_opus_file_with_options) |

## `dotrs-audio-codec` 一括エンコード関数（6 件）

### encode_opus_bytes_f32

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_f32)

```rust
pub fn encode_opus_bytes_f32(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &CodecQuota,
) -> CodecResult<Vec<u8>>
```

- **Feature：** `opus`

インターリーブ `f32` PCM を Ogg Opus バイト列へ一括符号化します。内部で `VecWriter`（上限 `quota.max_memory_encode_bytes()`）と `OggOpusEncoder` を用いて `finalize()` まで完結します。

### encode_opus_bytes_f64

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_f64)

```rust
pub fn encode_opus_bytes_f64(
    interleaved: &[f64],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &CodecQuota,
) -> CodecResult<Vec<u8>>
```

- **Feature：** `opus`

インターリーブ `f64` PCM をサニタイズ済み `f32` へ変換して Ogg Opus バイト列へ一括符号化します。

### encode_opus_bytes_i16

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_i16)

```rust
pub fn encode_opus_bytes_i16(
    interleaved: &[i16],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &CodecQuota,
) -> CodecResult<Vec<u8>>
```

- **Feature：** `opus`

インターリーブ `i16` PCM を Ogg Opus バイト列へ一括符号化します。

### encode_opus_bytes_i32

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_i32)

```rust
pub fn encode_opus_bytes_i32(
    interleaved: &[i32],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &CodecQuota,
) -> CodecResult<Vec<u8>>
```

- **Feature：** `opus`

インターリーブ左詰めフルスケール `i32` PCM を Ogg Opus バイト列へ一括符号化します。

### write_opus_file_f32

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#write_opus_file_f32)

```rust
pub fn write_opus_file_f32(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &CodecQuota,
) -> CodecResult<()>
```

- **Feature：** `all(feature = "opus", feature = "fs")`

インターリーブ `f32` PCM を `FileWriter` 経由で Ogg Opus ファイルへ書き出します。

### write_opus_file_i16

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#write_opus_file_i16)

```rust
pub fn write_opus_file_i16(
    path: impl AsPath,
    interleaved: &[i16],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &CodecQuota,
) -> CodecResult<()>
```

- **Feature：** `all(feature = "opus", feature = "fs")`

インターリーブ `i16` PCM を `FileWriter` 経由で Ogg Opus ファイルへ書き出します。

## `dotrs-audio` ブリッジ関数（4 件）

### encode_opus_bytes

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes)

```rust
pub fn encode_opus_bytes(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

- **Feature：** `codec-opus`

既定の `OggOpusEncodeOptions::new()` と `AudioQuota` を用いて、インターリーブ `f32` PCM を Ogg Opus バイト列へ符号化します。

### encode_opus_bytes_with_options

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_with_options)

```rust
pub fn encode_opus_bytes_with_options(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

- **Feature：** `codec-opus`

指定した [OggOpusEncodeOptions](./types/OpusEncodeOptions.md) と `AudioQuota` を用いて Ogg Opus バイト列へ符号化します。

### encode_opus_file

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#encode_opus_file)

```rust
pub fn encode_opus_file(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

- **Feature：** `all(feature = "codec-opus", feature = "fs")`

既定の `OggOpusEncodeOptions::new()` と `AudioQuota` を用いて、インターリーブ `f32` PCM を Ogg Opus ファイルへ書き出します。

### write_opus_file_with_options

[コード例を見る](../../examples/codec_opus/OpusEncodeHelpers.md#write_opus_file_with_options)

```rust
pub fn write_opus_file_with_options(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &OggOpusEncodeOptions,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

- **Feature：** `all(feature = "codec-opus", feature = "fs")`

指定した [OggOpusEncodeOptions](./types/OpusEncodeOptions.md) と `AudioQuota` を用いて、インターリーブ `f32` PCM を Ogg Opus ファイルへ書き出します。
