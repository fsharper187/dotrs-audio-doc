[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusDecodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusDecodeHelpers.md)

# OpusDecodeHelpers

Ogg Opus バイト列・ファイルを一括復号する自由関数群（計 11 件）です。`dotrs-audio-codec` の `CodecQuota` / `CodecResult` ベース関数 7 件と、`dotrs-audio` ブリッジ層の `AudioQuota` / `AudioError` 統合関数 4 件を収録します。出力サンプルレートはいずれも RFC 7845 固定で 48 kHz です。

- **定義元：** `dotrs_audio_codec::opus`（7 件）、`dotrs_audio::codec_bridge`（4 件、`dotrs_audio::codec` でも再エクスポート）
- **関連補助型：** [OpusDecodeOptions](./types/OpusDecodeOptions.md)（`OpusDecodedAudio<T>`）, [OpusGaplessAndLoop](./types/OpusGaplessAndLoop.md)

## 収録関数一覧

| 関数 | Feature | 戻り値 | コード例 |
| :--- | :--- | :--- | :--- |
| `decode_opus_bytes_f32` | `opus` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f32) |
| `decode_opus_bytes_f32_with_loop` | `opus` | `CodecResult<OpusDecodedAudio<f32>>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f32_with_loop) |
| `decode_opus_bytes_f64` | `opus` | `CodecResult<(AudioStreamInfo, Vec<f64>)>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f64) |
| `decode_opus_bytes_i16` | `opus` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_i16) |
| `decode_opus_bytes_i32` | `opus` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_i32) |
| `decode_opus_file_f32` | `all(feature = "opus", feature = "fs")` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_f32) |
| `decode_opus_file_f32_with_loop` | `all(feature = "opus", feature = "fs")` | `CodecResult<OpusDecodedAudio<f32>>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_f32_with_loop) |
| `decode_opus_bytes_to_f32` | `codec-opus` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_to_f32) |
| `decode_opus_bytes_with_loop` | `codec-opus` | `Result<OpusDecodedAudio<f32>, AudioError>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_with_loop) |
| `decode_opus_file_to_f32` | `all(feature = "codec-opus", feature = "fs")` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_to_f32) |
| `decode_opus_file_with_loop` | `all(feature = "codec-opus", feature = "fs")` | `Result<OpusDecodedAudio<f32>, AudioError>` | [例](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_with_loop) |

## `dotrs-audio-codec` 一括デコード関数（7 件）

### decode_opus_bytes_f32

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f32)

```rust
pub fn decode_opus_bytes_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

- **Feature：** `opus`

Ogg Opus バイト列を `CodecQuota` 防御付きで全フレーム `f32`（48 kHz）へ一括復号し、ストリーム情報とインターリーブ PCM を返します。

### decode_opus_bytes_f32_with_loop

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f32_with_loop)

```rust
pub fn decode_opus_bytes_f32_with_loop(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<OpusDecodedAudio<f32>>
```

- **Feature：** `opus`

ループタグ情報（`Option<OpusLoopInfo>`）付きで Ogg Opus バイト列を全フレーム `f32`（48 kHz）へ一括復号します。

### decode_opus_bytes_f64

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f64)

```rust
pub fn decode_opus_bytes_f64(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f64>)>
```

- **Feature：** `opus`

Ogg Opus バイト列を全フレーム `f64`（48 kHz）へ一括復号します。

### decode_opus_bytes_i16

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_i16)

```rust
pub fn decode_opus_bytes_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

- **Feature：** `opus`

Ogg Opus バイト列を全フレーム `i16`（48 kHz）へ一括復号します。

### decode_opus_bytes_i32

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_i32)

```rust
pub fn decode_opus_bytes_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

- **Feature：** `opus`

Ogg Opus バイト列を全フレーム左詰めフルスケール `i32`（48 kHz）へ一括復号します。

### decode_opus_file_f32

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_f32)

```rust
pub fn decode_opus_file_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

- **Feature：** `all(feature = "opus", feature = "fs")`

指定パスの Ogg Opus ファイルを `FileReader` で開き、全フレーム `f32`（48 kHz）へ一括復号します。

### decode_opus_file_f32_with_loop

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_f32_with_loop)

```rust
pub fn decode_opus_file_f32_with_loop(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<OpusDecodedAudio<f32>>
```

- **Feature：** `all(feature = "opus", feature = "fs")`

指定パスの Ogg Opus ファイルをループタグ情報付きで全フレーム `f32`（48 kHz）へ一括復号します。

## `dotrs-audio` ブリッジ関数（4 件）

### decode_opus_bytes_to_f32

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_to_f32)

```rust
pub fn decode_opus_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

- **Feature：** `codec-opus`

`AudioQuota` を `CodecQuota` へ変換して防御適用し、Ogg Opus バイト列を `f32`（48 kHz）へ一括復号します。エラーは `AudioError` へ変換されます。

### decode_opus_bytes_with_loop

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_with_loop)

```rust
pub fn decode_opus_bytes_with_loop(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<OpusDecodedAudio<f32>, AudioError>
```

- **Feature：** `codec-opus`

`AudioQuota` 防御・ループタグ情報付きで Ogg Opus バイト列を `f32`（48 kHz）へ一括復号します。

### decode_opus_file_to_f32

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_to_f32)

```rust
pub fn decode_opus_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

- **Feature：** `all(feature = "codec-opus", feature = "fs")`

`AudioQuota` 防御付きで Ogg Opus ファイルを `f32`（48 kHz）へ一括復号します。

### decode_opus_file_with_loop

[コード例を見る](../../examples/codec_opus/OpusDecodeHelpers.md#decode_opus_file_with_loop)

```rust
pub fn decode_opus_file_with_loop(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<OpusDecodedAudio<f32>, AudioError>
```

- **Feature：** `all(feature = "codec-opus", feature = "fs")`

`AudioQuota` 防御・ループタグ情報付きで Ogg Opus ファイルを `f32`（48 kHz）へ一括復号します。
