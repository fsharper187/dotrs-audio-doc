[仕様トップ](../index.md) > [codec_alac](./index.md) > CafHelpers ｜ [この型のコード例一覧へ](../../examples/codec_alac/CafHelpers.md)

# `CafHelpers`

Apple Core Audio Format（`.caf`）向けの定数 7 件、7-bit BE 可変長整数・`pakt`・コンテナ解析関数 4 件、`dotrs_audio_codec` 一括変換・ファイル I/O 関数 11 件、および `dotrs_audio::codec` ブリッジ関数 12 件を収録したリファレンスです。

> [!NOTE]
> 有効化 Feature: 非 `fs` 関数・定数は `dotrs_audio_codec` で `feature = "alac"`、`dotrs_audio::codec` で `feature = "codec-alac"`。ファイル I/O 関数はさらに `feature = "fs"` が必要です。

## 概要

- **収録公開シンボル数**: **34 件**（定数 7 + 解析関数 4 + `dotrs_audio_codec` 一括関数 11 + `dotrs_audio::codec` ブリッジ関数 12）
- **定義元**: `crates/dotrs-audio-codec/src/caf/{chunks,mod}.rs`、`crates/dotrs-audio/src/codec_bridge_alac.rs`
- **関連補助型**: [`CafEncodeOptions` / `CafOutputEncoding`](./types/CafEncodeOptions.md)、[`CafAudioDescription` / `CafPacketTable` / `ParsedCafContainer`](./types/CafContainerTypes.md)

## 公開定数（7 件・`caf/chunks.rs`）

| 定数名 | 宣言 | 説明 |
| :--- | :--- | :--- |
| `CAF_MAGIC` | `pub const CAF_MAGIC: [u8; 4] = *b"caff";` | CAF ファイルマジック識別子 |
| `CAF_VERSION` | `pub const CAF_VERSION: u16 = 1;` | CAF 標準バージョン |
| `CAF_DESC_CHUNK_BYTES` | `pub const CAF_DESC_CHUNK_BYTES: i64 = 32;` | `desc` チャンク固定本文バイト数 |
| `CAF_PAKT_HEADER_BYTES` | `pub const CAF_PAKT_HEADER_BYTES: usize = 24;` | `pakt` チャンクヘッダ部固定バイト数 |
| `CAF_LPCM_FLAG_IS_FLOAT` | `pub const CAF_LPCM_FLAG_IS_FLOAT: u32 = 1 << 0;` | `mFormatFlags`: IEEE Float フラグ（bit 0） |
| `CAF_LPCM_FLAG_IS_LITTLE_ENDIAN` | `pub const CAF_LPCM_FLAG_IS_LITTLE_ENDIAN: u32 = 1 << 1;` | `mFormatFlags`: Little-Endian フラグ（bit 1） |
| `CAF_VARINT_MAX_BYTES` | `pub const CAF_VARINT_MAX_BYTES: usize = 10;` | CAF 7-bit BE 可変長整数の最大バイト数（64-bit 保護） |

## 関数一覧

### コンテナ・可変長整数解析関数（4 件・`caf/chunks.rs`）

| 関数名 | Feature | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_caf_varint_u64` | `alac` / `codec-alac` | `()` | CAF 7-bit BE varint を符号化追記 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_varint_u64) |
| `read_caf_varint_u64` | `alac` / `codec-alac` | `CodecResult<u64>` | CAF 7-bit BE varint を読み取り | [例](../../examples/codec_alac/CafHelpers.md#read_caf_varint_u64) |
| `parse_caf_pakt` | `alac` / `codec-alac` | `CodecResult<CafPacketTable>` | `pakt` チャンク本文を解析 | [例](../../examples/codec_alac/CafHelpers.md#parse_caf_pakt) |
| `parse_caf_container` | `alac` / `codec-alac` | `CodecResult<ParsedCafContainer>` | CAF コンテナ全体を走査・解析 | [例](../../examples/codec_alac/CafHelpers.md#parse_caf_container) |

### `dotrs_audio_codec` 一括変換・ファイル I/O 関数（11 件・`caf/mod.rs`）

| 関数名 | Feature | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode_caf_bytes_f32` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | バイト列を全フレーム `f32` へ復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_f32) |
| `decode_caf_bytes_i16` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | バイト列を全フレーム `i16` へ復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_i16) |
| `decode_caf_bytes_i32` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | バイト列を全フレーム左詰め `i32` へ復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_i32) |
| `decode_caf_i32` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | バイト列を ALAC 右詰め生 `i32` へ可逆復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_i32) |
| `encode_caf_bytes_f32` | `alac` / `codec-alac` | `CodecResult<Vec<u8>>` | `f32` を CAF バイト列へ符号化 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes_f32) |
| `encode_caf_bytes_i16` | `alac` / `codec-alac` | `CodecResult<Vec<u8>>` | `i16` を CAF バイト列へ符号化 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes_i16) |
| `encode_caf_i32` | `alac` / `codec-alac` | `CodecResult<Vec<u8>>` | 右詰め生 `i32` を CAF バイト列へ可逆符号化 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_i32) |
| `decode_caf_file_f32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | ファイルを全フレーム `f32` へ復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_file_f32) |
| `decode_caf_file_i32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | ファイルを ALAC 右詰め生 `i32` へ可逆復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_file_i32) |
| `write_caf_file_f32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<()>` | `f32` を CAF ファイルへ書き出し | [例](../../examples/codec_alac/CafHelpers.md#write_caf_file_f32) |
| `write_caf_file_i32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<()>` | 右詰め生 `i32` を CAF ファイルへ可逆書き出し | [例](../../examples/codec_alac/CafHelpers.md#write_caf_file_i32) |

### `dotrs_audio::codec` ブリッジ関数（12 件・`codec_bridge_alac.rs`）

| 関数名 | Feature | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode_caf_bytes` | `codec-alac` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | `AudioQuota` 防御付きで `f32` へ復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes) |
| `decode_caf_bytes_to_f32` | `codec-alac` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | `decode_caf_bytes` の明示型名別名 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_to_f32) |
| `decode_caf_bytes_to_i32` | `codec-alac` | `Result<(AudioStreamInfo, Vec<i32>), AudioError>` | `AudioQuota` 防御付きで生 `i32` へ可逆復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_to_i32) |
| `encode_caf_bytes` | `codec-alac` | `Result<Vec<u8>, AudioError>` | 既定オプション（ALAC 16-bit）で符号化 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes) |
| `encode_caf_bytes_with_options` | `codec-alac` | `Result<Vec<u8>, AudioError>` | 指定オプションで `f32` を符号化 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes_with_options) |
| `encode_caf_i32_with_options` | `codec-alac` | `Result<Vec<u8>, AudioError>` | 指定オプションで生 `i32` を可逆符号化 | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_i32_with_options) |
| `decode_caf_file` | `all(codec-alac, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | ファイルを `f32` へ復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_file) |
| `decode_caf_file_to_f32` | `all(codec-alac, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | `decode_caf_file` の明示型名別名 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_file_to_f32) |
| `decode_caf_file_to_i32` | `all(codec-alac, fs)` | `Result<(AudioStreamInfo, Vec<i32>), AudioError>` | ファイルを生 `i32` へ可逆復号 | [例](../../examples/codec_alac/CafHelpers.md#decode_caf_file_to_i32) |
| `encode_caf_file` | `all(codec-alac, fs)` | `Result<(), AudioError>` | 既定オプションでファイルへ書き出し | [例](../../examples/codec_alac/CafHelpers.md#encode_caf_file) |
| `write_caf_file_with_options` | `all(codec-alac, fs)` | `Result<(), AudioError>` | 指定オプションで `f32` をファイルへ書き出し | [例](../../examples/codec_alac/CafHelpers.md#write_caf_file_with_options) |
| `write_caf_i32_file_with_options` | `all(codec-alac, fs)` | `Result<(), AudioError>` | 指定オプションで生 `i32` をファイルへ書き出し | [例](../../examples/codec_alac/CafHelpers.md#write_caf_i32_file_with_options) |

## 関数詳細

### encode_caf_varint_u64

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_varint_u64)

```rust
pub fn encode_caf_varint_u64(mut val: u64, out: &mut Vec<u8>)
```

MSB 継続ビット方式の CAF 7-bit Big-Endian 可変長整数を符号化して `out` へ追記します。

### read_caf_varint_u64

[コード例を見る](../../examples/codec_alac/CafHelpers.md#read_caf_varint_u64)

```rust
pub fn read_caf_varint_u64(data: &[u8], pos: &mut usize) -> CodecResult<u64>
```

`data` の `*pos` から CAF 7-bit BE 可変長整数を読み取り、`*pos` を進めます。`CAF_VARINT_MAX_BYTES`（10 バイト）超過・64-bit 超過・桁あふれ・EOF を検出してエラーを返します。

### parse_caf_pakt

[コード例を見る](../../examples/codec_alac/CafHelpers.md#parse_caf_pakt)

```rust
pub fn parse_caf_pakt(
    body: &[u8],
    desc: &CafAudioDescription,
    quota: &CodecQuota,
) -> CodecResult<CafPacketTable>
```

CAF `pakt` チャンク本文を解析し、各パケットのサイズ・フレーム数・オフセットを格納した [`CafPacketTable`](./types/CafContainerTypes.md) を返します。

### parse_caf_container

[コード例を見る](../../examples/codec_alac/CafHelpers.md#parse_caf_container)

```rust
pub fn parse_caf_container(
    reader: &mut dyn CodecReadSeek,
    quota: &CodecQuota,
) -> CodecResult<ParsedCafContainer>
```

CAF コンテナ全体を走査し、`desc`・`kuki`・`pakt`・`chan`・`info`・`data` チャンク位置を解決した [`ParsedCafContainer`](./types/CafContainerTypes.md) を返します。

### decode_caf_bytes_f32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_f32)

```rust
pub fn decode_caf_bytes_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

CAF バイト列を全フレーム `f32` へ一括復号します。

### decode_caf_bytes_i16

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_i16)

```rust
pub fn decode_caf_bytes_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

CAF バイト列を全フレーム `i16` へ一括復号します。

### decode_caf_bytes_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_i32)

```rust
pub fn decode_caf_bytes_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

CAF バイト列を全フレーム左詰めフルスケール `i32` へ一括復号します。

### decode_caf_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_i32)

```rust
pub fn decode_caf_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

CAF バイト列を ALAC 右詰め符号付き生 `i32`（LPCM 時は左詰め `i32`）へ一括可逆復号します。内部では `quota.validate_frames` と `quota.validate_decode_alloc_bytes` によりメモリ使用量を防御します。

### encode_caf_bytes_f32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes_f32)

```rust
pub fn encode_caf_bytes_f32(
    interleaved: &[f32],
    options: &CafEncodeOptions,
) -> CodecResult<Vec<u8>>
```

指定オプションで `f32` サンプル列を CAF バイト列へ一括エンコードします。

### encode_caf_bytes_i16

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes_i16)

```rust
pub fn encode_caf_bytes_i16(
    interleaved: &[i16],
    options: &CafEncodeOptions,
) -> CodecResult<Vec<u8>>
```

指定オプションで `i16` サンプル列を CAF バイト列へ一括エンコードします。

### encode_caf_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_i32)

```rust
pub fn encode_caf_i32(
    interleaved_raw: &[i32],
    options: &CafEncodeOptions,
) -> CodecResult<Vec<u8>>
```

指定オプションで右詰め生 `i32`（LPCM 時は左詰め `i32`）サンプル列を CAF バイト列へ一括可逆エンコードします。

### decode_caf_file_f32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn decode_caf_file_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

Feature `all(feature = "alac", feature = "fs")`（または `all(feature = "codec-alac", feature = "fs")`）で有効。CAF ファイルを全フレーム `f32` へ一括復号します。

### decode_caf_file_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn decode_caf_file_i32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

Feature `fs` 併用時に有効。CAF ファイルを ALAC 右詰め生 `i32`（LPCM 時は左詰め `i32`）へ一括可逆復号します。

### write_caf_file_f32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#write_caf_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn write_caf_file_f32(
    path: impl AsPath,
    interleaved: &[f32],
    options: &CafEncodeOptions,
) -> CodecResult<()>
```

Feature `fs` 併用時に有効。指定オプションで `f32` サンプル列を CAF ファイルへ書き出します。

### write_caf_file_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#write_caf_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn write_caf_file_i32(
    path: impl AsPath,
    interleaved_raw: &[i32],
    options: &CafEncodeOptions,
) -> CodecResult<()>
```

Feature `fs` 併用時に有効。指定オプションで右詰め生 `i32` サンプル列を CAF ファイルへ書き出します。

### decode_caf_bytes

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes)

```rust
pub fn decode_caf_bytes(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`dotrs_audio::codec`（`feature = "codec-alac"`）提供。CAF バイト列を `AudioQuota` 防御付きで全フレーム `f32` へ復号します。

### decode_caf_bytes_to_f32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_to_f32)

```rust
pub fn decode_caf_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`decode_caf_bytes` の明示型名別名です。

### decode_caf_bytes_to_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_bytes_to_i32)

```rust
pub fn decode_caf_bytes_to_i32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>
```

`dotrs_audio::codec`（`feature = "codec-alac"`）提供。CAF バイト列を `AudioQuota` 防御付きで生 `i32` へ可逆復号します。

### encode_caf_bytes

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes)

```rust
pub fn encode_caf_bytes(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

インターリーブ `f32` PCM を既定オプション（ALAC 16-bit）で CAF バイト列へ符号化します。

### encode_caf_bytes_with_options

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_bytes_with_options)

```rust
pub fn encode_caf_bytes_with_options(
    interleaved: &[f32],
    options: &CafEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

指定した [`CafEncodeOptions`](./types/CafEncodeOptions.md) で `f32` PCM を CAF バイト列へ符号化します。

### encode_caf_i32_with_options

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_i32_with_options)

```rust
pub fn encode_caf_i32_with_options(
    interleaved_raw: &[i32],
    options: &CafEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

指定した [`CafEncodeOptions`](./types/CafEncodeOptions.md) で生 `i32` PCM を CAF バイト列へ可逆符号化します。

### decode_caf_file

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_file)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn decode_caf_file(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

CAF ファイルを全フレーム `f32` へ復号します。

### decode_caf_file_to_f32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_file_to_f32)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn decode_caf_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`decode_caf_file` の明示型名別名です。

### decode_caf_file_to_i32

[コード例を見る](../../examples/codec_alac/CafHelpers.md#decode_caf_file_to_i32)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn decode_caf_file_to_i32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>
```

CAF ファイルを生 `i32` へ可逆復号します。

### encode_caf_file

[コード例を見る](../../examples/codec_alac/CafHelpers.md#encode_caf_file)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn encode_caf_file(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

インターリーブ `f32` PCM を既定オプション（ALAC 16-bit）で CAF ファイルへ書き出します。

### write_caf_file_with_options

[コード例を見る](../../examples/codec_alac/CafHelpers.md#write_caf_file_with_options)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn write_caf_file_with_options(
    path: impl AsPath,
    interleaved: &[f32],
    options: &CafEncodeOptions,
) -> Result<(), AudioError>
```

指定した [`CafEncodeOptions`](./types/CafEncodeOptions.md) で `f32` PCM を CAF ファイルへ書き出します。

### write_caf_i32_file_with_options

[コード例を見る](../../examples/codec_alac/CafHelpers.md#write_caf_i32_file_with_options)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn write_caf_i32_file_with_options(
    path: impl AsPath,
    interleaved_raw: &[i32],
    options: &CafEncodeOptions,
) -> Result<(), AudioError>
```

指定した [`CafEncodeOptions`](./types/CafEncodeOptions.md) で生 `i32` PCM を CAF ファイルへ可逆書き出しします。

## 関連リンク

- [CafDecoder](./CafDecoder.md)
- [CafEncoder](./CafEncoder.md)
- [CafEncodeOptions](./types/CafEncodeOptions.md)
- [CafContainerTypes](./types/CafContainerTypes.md)
- [codec ドメイン](../codec/index.md)
- [core ドメイン](../core/index.md)
