[仕様トップ](../index.md) > [codec_alac](./index.md) > M4aHelpers ｜ [この型のコード例一覧へ](../../examples/codec_alac/M4aHelpers.md)

# `M4aHelpers`

ISO BMFF / M4A 向けの定数 `M4A_MAX_BOX_DEPTH`、Box 解析・音声トラックプローブ関数 6 件、`dotrs_audio_codec` 一括変換・ファイル I/O 関数 11 件、および `dotrs_audio::codec` ブリッジ関数 14 件を収録したリファレンスです。

> [!NOTE]
> 有効化 Feature: 非 `fs` 関数・定数は `dotrs_audio_codec` で `feature = "alac"`、`dotrs_audio::codec` で `feature = "codec-alac"`。ファイル I/O 関数はさらに `feature = "fs"` が必要です。

## 概要

- **収録公開シンボル数**: **32 件**（定数 1 + 解析・プローブ関数 6 + `dotrs_audio_codec` 一括関数 11 + `dotrs_audio::codec` ブリッジ関数 14）
- **定義元**: `crates/dotrs-audio-codec/src/m4a/{boxes,decoder_core,mod}.rs`、`crates/dotrs-audio/src/codec_bridge_alac.rs`
- **関連補助型**: [`M4aEncodeOptions`](./types/M4aEncodeOptions.md)、[`M4aTrackInfo` / `ParsedAudioTrack`](./types/M4aTrackTypes.md)、[`BmffBoxHeader` / `ElstEntry` / `StscEntry` / `SttsEntry`](./types/BmffBoxTypes.md)

## 公開定数（1 件・`m4a/boxes.rs`）

| 定数名 | 宣言 | 説明 |
| :--- | :--- | :--- |
| `M4A_MAX_BOX_DEPTH` | `pub const M4A_MAX_BOX_DEPTH: usize = 16;` | ISO BMFF ボックス再帰探索（`wave` 等）の最大ネスト深さ上限 |

## 関数一覧

### ボックス解析・音声トラックプローブ関数（6 件）

| 関数名 | Feature | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_box_header` | `alac` / `codec-alac` | `CodecResult<Option<BmffBoxHeader>>` | 現在位置から BMFF Box ヘッダを読み取り | [例](../../examples/codec_alac/M4aHelpers.md#read_box_header) |
| `parse_moov_audio_tracks` | `alac` / `codec-alac` | `CodecResult<Vec<ParsedAudioTrack>>` | `moov` 本文から全 `soun` トラックを解析 | [例](../../examples/codec_alac/M4aHelpers.md#parse_moov_audio_tracks) |
| `probe_m4a_tracks_core` | `alac` / `codec-alac` | `CodecResult<Vec<M4aTrackInfo>>` | シーク位置を保持して音声トラックを列挙 | [例](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks_core) |
| `probe_m4a_tracks` | `alac` / `codec-alac` | `CodecResult<Vec<M4aTrackInfo>>` | ストリーム内の全音声トラックを列挙 | [例](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks) |
| `probe_m4a_tracks_from_bytes` | `alac` / `codec-alac` | `CodecResult<Vec<M4aTrackInfo>>` | バイト列内の全音声トラックを列挙 | [例](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks_from_bytes) |
| `probe_m4a_tracks_from_file` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<Vec<M4aTrackInfo>>` | ファイル内の全音声トラックを列挙 | [例](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks_from_file) |

### `dotrs_audio_codec` 一括変換・ファイル I/O 関数（11 件・`m4a/mod.rs`）

| 関数名 | Feature | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode_m4a_bytes_f32` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | バイト列を全フレーム `f32` へ復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_f32) |
| `decode_m4a_bytes_i16` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | バイト列を全フレーム `i16` へ復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_i16) |
| `decode_m4a_bytes_i32` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | バイト列を全フレーム左詰め `i32` へ復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_i32) |
| `decode_m4a_i32` | `alac` / `codec-alac` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | バイト列を ALAC 右詰め生 `i32` へ可逆復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_i32) |
| `encode_m4a_bytes_f32` | `alac` / `codec-alac` | `CodecResult<Vec<u8>>` | `f32` を M4A バイト列へ符号化 | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes_f32) |
| `encode_m4a_bytes_i16` | `alac` / `codec-alac` | `CodecResult<Vec<u8>>` | `i16` を M4A バイト列へ符号化 | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes_i16) |
| `encode_m4a_i32` | `alac` / `codec-alac` | `CodecResult<Vec<u8>>` | 右詰め生 `i32` を M4A バイト列へ可逆符号化 | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_i32) |
| `decode_m4a_file_f32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | ファイルを全フレーム `f32` へ復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_f32) |
| `decode_m4a_file_i32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | ファイルを ALAC 右詰め生 `i32` へ可逆復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_i32) |
| `write_m4a_file_f32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<()>` | `f32` を M4A ファイルへ書き出し | [例](../../examples/codec_alac/M4aHelpers.md#write_m4a_file_f32) |
| `write_m4a_file_i32` | `all(alac, fs)` / `all(codec-alac, fs)` | `CodecResult<()>` | 右詰め生 `i32` を M4A ファイルへ可逆書き出し | [例](../../examples/codec_alac/M4aHelpers.md#write_m4a_file_i32) |

### `dotrs_audio::codec` ブリッジ関数（14 件・`codec_bridge_alac.rs`）

| 関数名 | Feature | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `probe_m4a_bytes_with_quota` | `codec-alac` | `Result<Vec<M4aTrackInfo>, AudioError>` | バイト列内の音声トラックを列挙 | [例](../../examples/codec_alac/M4aHelpers.md#probe_m4a_bytes_with_quota) |
| `decode_m4a_bytes` | `codec-alac` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | `AudioQuota` 防御付きで `f32` へ復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes) |
| `decode_m4a_bytes_to_f32` | `codec-alac` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | `decode_m4a_bytes` の明示型名別名 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_to_f32) |
| `decode_m4a_bytes_to_i32` | `codec-alac` | `Result<(AudioStreamInfo, Vec<i32>), AudioError>` | `AudioQuota` 防御付きで生 `i32` へ可逆復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_to_i32) |
| `encode_m4a_bytes` | `codec-alac` | `Result<Vec<u8>, AudioError>` | 既定オプション（ALAC 16-bit）で符号化 | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes) |
| `encode_m4a_bytes_with_options` | `codec-alac` | `Result<Vec<u8>, AudioError>` | 指定オプションで `f32` を符号化 | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes_with_options) |
| `encode_m4a_i32_with_options` | `codec-alac` | `Result<Vec<u8>, AudioError>` | 指定オプションで生 `i32` を可逆符号化 | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_i32_with_options) |
| `probe_m4a_file_with_quota` | `all(codec-alac, fs)` | `Result<Vec<M4aTrackInfo>, AudioError>` | ファイル内の音声トラックを列挙 | [例](../../examples/codec_alac/M4aHelpers.md#probe_m4a_file_with_quota) |
| `decode_m4a_file` | `all(codec-alac, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | ファイルを `f32` へ復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file) |
| `decode_m4a_file_to_f32` | `all(codec-alac, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | `decode_m4a_file` の明示型名別名 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_to_f32) |
| `decode_m4a_file_to_i32` | `all(codec-alac, fs)` | `Result<(AudioStreamInfo, Vec<i32>), AudioError>` | ファイルを生 `i32` へ可逆復号 | [例](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_to_i32) |
| `encode_m4a_file` | `all(codec-alac, fs)` | `Result<(), AudioError>` | 既定オプションでファイルへ書き出し | [例](../../examples/codec_alac/M4aHelpers.md#encode_m4a_file) |
| `write_m4a_file_with_options` | `all(codec-alac, fs)` | `Result<(), AudioError>` | 指定オプションで `f32` をファイルへ書き出し | [例](../../examples/codec_alac/M4aHelpers.md#write_m4a_file_with_options) |
| `write_m4a_i32_file_with_options` | `all(codec-alac, fs)` | `Result<(), AudioError>` | 指定オプションで生 `i32` をファイルへ書き出し | [例](../../examples/codec_alac/M4aHelpers.md#write_m4a_i32_file_with_options) |

## 関数詳細

### read_box_header

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#read_box_header)

```rust
pub fn read_box_header(
    reader: &mut dyn CodecReadSeek,
    container_end: u64,
) -> CodecResult<Option<BmffBoxHeader>>
```

現在位置から ISO BMFF Box ヘッダ（32-bit・64-bit `largesize`・サイズ `0`・`uuid` 16 バイト拡張）を読み取ります。`container_end` に到達している場合は `Ok(None)` を返します。

### parse_moov_audio_tracks

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#parse_moov_audio_tracks)

```rust
pub fn parse_moov_audio_tracks(
    moov_body: &[u8],
    quota: &CodecQuota,
) -> CodecResult<Vec<ParsedAudioTrack>>
```

`moov` ボックス本文からすべての `soun` 音声トラック（`stsd` / `stts` / `stsc` / `stsz` / `stz2` / `stco` / `co64` / `elst`）を解析し、[`ParsedAudioTrack`](./types/M4aTrackTypes.md) 一覧を返します。

### probe_m4a_tracks_core

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks_core)

```rust
pub fn probe_m4a_tracks_core(
    reader: &mut dyn CodecReadSeek,
    quota: &CodecQuota,
) -> CodecResult<Vec<M4aTrackInfo>>
```

リーダーのシーク位置を保存・復元しつつ `moov` を探索・解析し、全音声トラックの [`M4aTrackInfo`](./types/M4aTrackTypes.md) を列挙します。`probe_m4a_tracks` の実装実体です。

### probe_m4a_tracks

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks)

```rust
pub fn probe_m4a_tracks(
    reader: &mut dyn CodecReadSeek,
    quota: &CodecQuota,
) -> CodecResult<Vec<M4aTrackInfo>>
```

シーク可能 ISO BMFF ストリーム内の全音声トラック（`soun`）を列挙します。

### probe_m4a_tracks_from_bytes

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks_from_bytes)

```rust
pub fn probe_m4a_tracks_from_bytes(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<Vec<M4aTrackInfo>>
```

ISO BMFF バイト列内の全音声トラック（`soun`）を列挙します。

### probe_m4a_tracks_from_file

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#probe_m4a_tracks_from_file)

```rust
#[cfg(feature = "fs")]
pub fn probe_m4a_tracks_from_file(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<Vec<M4aTrackInfo>>
```

Feature `fs` 併用時に有効。ISO BMFF ファイル内の全音声トラック（`soun`）を列挙します。

### decode_m4a_bytes_f32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_f32)

```rust
pub fn decode_m4a_bytes_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

M4A バイト列の最初の対応 ALAC 音声トラックを全フレーム `f32` へ一括復号します。

### decode_m4a_bytes_i16

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_i16)

```rust
pub fn decode_m4a_bytes_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

M4A バイト列を全フレーム `i16` へ一括復号します。

### decode_m4a_bytes_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_i32)

```rust
pub fn decode_m4a_bytes_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

M4A バイト列を全フレーム左詰めフルスケール `i32` へ一括復号します。

### decode_m4a_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_i32)

```rust
pub fn decode_m4a_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

M4A バイト列を ALAC 宣言ビット深度の右詰め符号付き生 `i32` へ一括可逆復号します。

### encode_m4a_bytes_f32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes_f32)

```rust
pub fn encode_m4a_bytes_f32(
    interleaved: &[f32],
    options: &M4aEncodeOptions,
) -> CodecResult<Vec<u8>>
```

指定オプションで `f32` サンプル列を M4A バイト列へ一括エンコードします。

### encode_m4a_bytes_i16

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes_i16)

```rust
pub fn encode_m4a_bytes_i16(
    interleaved: &[i16],
    options: &M4aEncodeOptions,
) -> CodecResult<Vec<u8>>
```

指定オプションで `i16` サンプル列を M4A バイト列へ一括エンコードします。

### encode_m4a_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_i32)

```rust
pub fn encode_m4a_i32(
    interleaved_raw: &[i32],
    options: &M4aEncodeOptions,
) -> CodecResult<Vec<u8>>
```

指定オプションで右詰め生 `i32` サンプル列を M4A バイト列へ一括可逆エンコードします。

### decode_m4a_file_f32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn decode_m4a_file_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

Feature `fs` 併用時に有効。M4A ファイルを全フレーム `f32` へ一括復号します。

### decode_m4a_file_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn decode_m4a_file_i32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

Feature `fs` 併用時に有効。M4A ファイルを ALAC 右詰め生 `i32` へ一括可逆復号します。

### write_m4a_file_f32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#write_m4a_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn write_m4a_file_f32(
    path: impl AsPath,
    interleaved: &[f32],
    options: &M4aEncodeOptions,
) -> CodecResult<()>
```

Feature `fs` 併用時に有効。指定オプションで `f32` サンプル列を M4A ファイルへ書き出します。

### write_m4a_file_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#write_m4a_file_i32)

```rust
#[cfg(feature = "fs")]
pub fn write_m4a_file_i32(
    path: impl AsPath,
    interleaved_raw: &[i32],
    options: &M4aEncodeOptions,
) -> CodecResult<()>
```

Feature `fs` 併用時に有効。指定オプションで右詰め生 `i32` サンプル列を M4A ファイルへ書き出します。

### probe_m4a_bytes_with_quota

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#probe_m4a_bytes_with_quota)

```rust
pub fn probe_m4a_bytes_with_quota(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<Vec<M4aTrackInfo>, AudioError>
```

`dotrs_audio::codec`（`feature = "codec-alac"`）提供。M4A バイト列内の全音声トラック（`soun`）を列挙します。

### decode_m4a_bytes

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes)

```rust
pub fn decode_m4a_bytes(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

M4A バイト列を `AudioQuota` 防御付きで全フレーム `f32` へ復号します。

### decode_m4a_bytes_to_f32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_to_f32)

```rust
pub fn decode_m4a_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`decode_m4a_bytes` の明示型名別名です。

### decode_m4a_bytes_to_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_bytes_to_i32)

```rust
pub fn decode_m4a_bytes_to_i32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>
```

M4A バイト列を `AudioQuota` 防御付きで生 `i32` へ可逆復号します。

### encode_m4a_bytes

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes)

```rust
pub fn encode_m4a_bytes(
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

インターリーブ `f32` PCM を既定オプション（ALAC 16-bit）で M4A バイト列へ符号化します。

### encode_m4a_bytes_with_options

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_bytes_with_options)

```rust
pub fn encode_m4a_bytes_with_options(
    interleaved: &[f32],
    options: &M4aEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

指定した [`M4aEncodeOptions`](./types/M4aEncodeOptions.md) で `f32` PCM を M4A バイト列へ符号化します。

### encode_m4a_i32_with_options

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_i32_with_options)

```rust
pub fn encode_m4a_i32_with_options(
    interleaved_raw: &[i32],
    options: &M4aEncodeOptions,
) -> Result<Vec<u8>, AudioError>
```

指定した [`M4aEncodeOptions`](./types/M4aEncodeOptions.md) で生 `i32` PCM を M4A バイト列へ可逆符号化します。

### probe_m4a_file_with_quota

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#probe_m4a_file_with_quota)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn probe_m4a_file_with_quota(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<Vec<M4aTrackInfo>, AudioError>
```

M4A ファイル内の全音声トラック（`soun`）を列挙します。

### decode_m4a_file

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn decode_m4a_file(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

M4A ファイルを全フレーム `f32` へ復号します。

### decode_m4a_file_to_f32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_to_f32)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn decode_m4a_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`decode_m4a_file` の明示型名別名です。

### decode_m4a_file_to_i32

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#decode_m4a_file_to_i32)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn decode_m4a_file_to_i32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<i32>), AudioError>
```

M4A ファイルを生 `i32` へ可逆復号します。

### encode_m4a_file

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#encode_m4a_file)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn encode_m4a_file(
    path: impl AsPath,
    interleaved: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

インターリーブ `f32` PCM を既定オプション（ALAC 16-bit）で M4A ファイルへ書き出します。

### write_m4a_file_with_options

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#write_m4a_file_with_options)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn write_m4a_file_with_options(
    path: impl AsPath,
    interleaved: &[f32],
    options: &M4aEncodeOptions,
) -> Result<(), AudioError>
```

指定した [`M4aEncodeOptions`](./types/M4aEncodeOptions.md) で `f32` PCM を M4A ファイルへ書き出します。

### write_m4a_i32_file_with_options

[コード例を見る](../../examples/codec_alac/M4aHelpers.md#write_m4a_i32_file_with_options)

```rust
#[cfg(all(feature = "codec-alac", feature = "fs"))]
pub fn write_m4a_i32_file_with_options(
    path: impl AsPath,
    interleaved_raw: &[i32],
    options: &M4aEncodeOptions,
) -> Result<(), AudioError>
```

指定した [`M4aEncodeOptions`](./types/M4aEncodeOptions.md) で生 `i32` PCM を M4A ファイルへ可逆書き出しします。

## 関連リンク

- [M4aDecoder](./M4aDecoder.md)
- [M4aEncoder](./M4aEncoder.md)
- [M4aEncodeOptions](./types/M4aEncodeOptions.md)
- [M4aTrackTypes](./types/M4aTrackTypes.md)
- [BmffBoxTypes](./types/BmffBoxTypes.md)
- [codec ドメイン](../codec/index.md)
- [core ドメイン](../core/index.md)
