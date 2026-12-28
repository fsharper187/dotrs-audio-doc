[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisEncodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisEncodeHelpers.md)

# VorbisEncodeHelpers

インターリーブ PCM 波形を Ogg Vorbis バイト列またはファイルへ一括エンコードする自由関数群（計 10 シンボル）です。`CodecResult` ベースの 6 関数は `dotrs-audio-codec` と `dotrs-audio::codec` の双方に公開され、`AudioQuota` / `Result<T, AudioError>` ベースのブリッジ 4 関数は `dotrs-audio::codec` にのみ公開されます。

- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisEncodeOptions`](./types/VorbisEncodeOptions.md)
- **関連ドメイン**: [`codec_core`](../codec/index.md) / [`codec_bridge`](../codec/DecoderStreamBridge.md) / [`core`](../core/index.md)

## 公開関数一覧

| 関数名 | 公開パス | Feature 条件 | 戻り値型 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_vorbis_bytes_f32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_f32) |
| `encode_vorbis_bytes_f64` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_f64) |
| `encode_vorbis_bytes_i16` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_i16) |
| `encode_vorbis_bytes_i32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<Vec<u8>>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_i32) |
| `write_vorbis_file_f32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `all(vorbis, fs)` / `all(codec-vorbis, fs)` | `CodecResult<()>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_f32) |
| `write_vorbis_file_i16` | `dotrs_audio_codec` / `dotrs_audio::codec` | `all(vorbis, fs)` / `all(codec-vorbis, fs)` | `CodecResult<()>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_i16) |
| `encode_vorbis_bytes` | `dotrs_audio::codec`（`codec_bridge` 経由） | `codec-vorbis` | `Result<Vec<u8>, AudioError>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes) |
| `encode_vorbis_bytes_with_options` | `dotrs_audio::codec`（`codec_bridge` 経由） | `codec-vorbis` | `Result<Vec<u8>, AudioError>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_with_options) |
| `encode_vorbis_file` | `dotrs_audio::codec`（`codec_bridge` 経由） | `all(codec-vorbis, fs)` | `Result<(), AudioError>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_file) |
| `write_vorbis_file_with_options` | `dotrs_audio::codec`（`codec_bridge` 経由） | `all(codec-vorbis, fs)` | `Result<(), AudioError>` | [例](../../examples/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_with_options) |

> [!NOTE]
> `*_with_options` ブリッジ関数は `options.clone().with_quota(quota_to_codec_quota(quota))` により、引数で渡された `AudioQuota` を最優先で上書き適用します。`encode_vorbis_bytes` および `encode_vorbis_file` は `VorbisEncodeOptions::new()` を既定設定として使用します。

## 関数詳細

### encode_vorbis_bytes_f32

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_f32)

```rust
pub fn encode_vorbis_bytes_f32(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<Vec<u8>>
```

インターリーブ `f32` PCM 波形を Ogg Vorbis バイト列へ一括エンコードします。出力バッファ上限は `options.quota().max_memory_encode_bytes()` に従います。

### encode_vorbis_bytes_f64

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_f64)

```rust
pub fn encode_vorbis_bytes_f64(
    interleaved: &[f64],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<Vec<u8>>
```

インターリーブ `f64` PCM 波形を Ogg Vorbis バイト列へ一括エンコードします。

### encode_vorbis_bytes_i16

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_i16)

```rust
pub fn encode_vorbis_bytes_i16(
    interleaved: &[i16],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<Vec<u8>>
```

インターリーブ `i16` PCM 波形を Ogg Vorbis バイト列へ一括エンコードします。

### encode_vorbis_bytes_i32

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_i32)

```rust
pub fn encode_vorbis_bytes_i32(
    interleaved: &[i32],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<Vec<u8>>
```

インターリーブ左詰めフルスケール `i32` PCM 波形を Ogg Vorbis バイト列へ一括エンコードします。

### write_vorbis_file_f32

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn write_vorbis_file_f32(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<()>
```

インターリーブ `f32` PCM 波形を Ogg Vorbis ファイルへ書き出します（`fs` Feature 必須）。

### write_vorbis_file_i16

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_i16)

```rust
#[cfg(feature = "fs")]
pub fn write_vorbis_file_i16(
    path: impl AsPath,
    interleaved: &[i16],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<()>
```

インターリーブ `i16` PCM 波形を Ogg Vorbis ファイルへ書き出します（`fs` Feature 必須）。

### encode_vorbis_bytes

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes)

```rust
pub fn encode_vorbis_bytes(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。既定 `VorbisEncodeOptions::new()` に `AudioQuota` を適用して Ogg Vorbis バイト列へ符号化します。

### encode_vorbis_bytes_with_options

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_bytes_with_options)

```rust
pub fn encode_vorbis_bytes_with_options(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。指定オプションのクォータを `quota` で上書き適用し、Ogg Vorbis バイト列へ符号化します。

### encode_vorbis_file

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#encode_vorbis_file)

```rust
#[cfg(feature = "fs")]
pub fn encode_vorbis_file(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。既定オプションと `AudioQuota` で Ogg Vorbis ファイルへ書き出します（`codec-vorbis` ＋ `fs` 必須）。

### write_vorbis_file_with_options

[コード例を見る](../../examples/codec_vorbis/VorbisEncodeHelpers.md#write_vorbis_file_with_options)

```rust
#[cfg(feature = "fs")]
pub fn write_vorbis_file_with_options(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。指定オプションのクォータを `quota` で上書き適用し、Ogg Vorbis ファイルへ書き出します（`codec-vorbis` ＋ `fs` 必須）。
