[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3DecodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3DecodeHelpers.md)

# Mp3DecodeHelpers

MP3 バイト列およびファイルを全フレーム一括で復号するための高レベル関数群（計 11 関数）です。`dotrs-audio-codec` 側 7 関数は [`CodecQuota`](../codec/CodecQuota.md) / [`Mp3DecodeOptions`](./types/Mp3DecodeOptions.md) を受け取って `CodecResult<T>` を返し、`dotrs-audio::codec_bridge` 側 4 関数は [`AudioQuota`](../core/AudioQuota.md) を受け取って `map_codec_error` で変換した `Result<T, AudioError>` を返します。

- **定義元：** `crates/dotrs-audio-codec/src/mp3/mod.rs`（7 関数）、`crates/dotrs-audio/src/codec_bridge.rs`（4 関数）
- **ライセンス：** `MITNC-1.0 OR Commercial`
- **関連補助型：** [`Mp3DecodeOptions`](./types/Mp3DecodeOptions.md)、[`Mp3DecodedAudio`](./types/Mp3DecodeOptions.md)、[`AudioStreamInfo`](../codec/types/AudioStreamInfo.md)

## 関数一覧

| 関数 | 公開ルート | 必要 Feature | 戻り値 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode_mp3_bytes_f32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `mp3` / `codec-mp3` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f32) |
| `decode_mp3_bytes_f32_with_gapless` | `dotrs_audio_codec` / `dotrs_audio::codec` | `mp3` / `codec-mp3` | `CodecResult<Mp3DecodedAudio<f32>>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f32_with_gapless) |
| `decode_mp3_bytes_f64` | `dotrs_audio_codec` / `dotrs_audio::codec` | `mp3` / `codec-mp3` | `CodecResult<(AudioStreamInfo, Vec<f64>)>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f64) |
| `decode_mp3_bytes_i16` | `dotrs_audio_codec` / `dotrs_audio::codec` | `mp3` / `codec-mp3` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_i16) |
| `decode_mp3_bytes_i32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `mp3` / `codec-mp3` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_i32) |
| `decode_mp3_file_f32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `all(mp3, fs)` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_f32) |
| `decode_mp3_file_f32_with_gapless` | `dotrs_audio_codec` / `dotrs_audio::codec` | `all(mp3, fs)` | `CodecResult<Mp3DecodedAudio<f32>>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_f32_with_gapless) |
| `decode_mp3_bytes_to_f32` | `dotrs_audio::codec_bridge` / `dotrs_audio::codec` | `codec-mp3` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_to_f32) |
| `decode_mp3_bytes_with_gapless` | `dotrs_audio::codec_bridge` / `dotrs_audio::codec` | `codec-mp3` | `Result<Mp3DecodedAudio<f32>, AudioError>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_with_gapless) |
| `decode_mp3_file_to_f32` | `dotrs_audio::codec_bridge` / `dotrs_audio::codec` | `all(codec-mp3, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_to_f32) |
| `decode_mp3_file_with_gapless` | `dotrs_audio::codec_bridge` / `dotrs_audio::codec` | `all(codec-mp3, fs)` | `Result<Mp3DecodedAudio<f32>, AudioError>` | [例](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_with_gapless) |

## `dotrs-audio-codec` 一括復号関数詳細（7 件）

### decode_mp3_bytes_f32

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f32)

```rust
pub fn decode_mp3_bytes_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

MP3 バイト列を全フレーム `f32` PCM へ一括復号します（ギャップレストリム既定有効）。Feature は `mp3`（`dotrs-audio` 経由は `codec-mp3`）。内部で `Mp3Decoder::open_with_quota(SliceReader::new(data), *quota)` と `decode_all_f32` を使用します。

### decode_mp3_bytes_f32_with_gapless

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f32_with_gapless)

```rust
pub fn decode_mp3_bytes_f32_with_gapless(
    data: &[u8],
    options: &Mp3DecodeOptions,
) -> CodecResult<Mp3DecodedAudio<f32>>
```

MP3 バイト列を [`Mp3DecodeOptions`](./types/Mp3DecodeOptions.md) 指定・ギャップレス情報付きで `f32` 一括復号します。戻り値 [`Mp3DecodedAudio<f32>`](./types/Mp3DecodeOptions.md) は `(AudioStreamInfo, Mp3GaplessInfo, Vec<f32>)` です。Feature は `mp3`。

### decode_mp3_bytes_f64

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_f64)

```rust
pub fn decode_mp3_bytes_f64(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f64>)>
```

MP3 バイト列を全フレーム `f64` PCM へ一括復号します（ギャップレストリム既定有効）。Feature は `mp3`。

### decode_mp3_bytes_i16

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_i16)

```rust
pub fn decode_mp3_bytes_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

MP3 バイト列を全フレーム `i16` PCM へ一括復号します（ギャップレストリム既定有効）。Feature は `mp3`。

### decode_mp3_bytes_i32

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_i32)

```rust
pub fn decode_mp3_bytes_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

MP3 バイト列を全フレーム左詰めフルスケール `i32` PCM へ一括復号します（ギャップレストリム既定有効）。Feature は `mp3`。

### decode_mp3_file_f32

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn decode_mp3_file_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

MP3 ファイルを `FileReader::open` で開き、全フレーム `f32` PCM へ一括復号します。Feature は `all(mp3, fs)`。`AsPath` は `dotrs::System::IO::AsPath` です。

### decode_mp3_file_f32_with_gapless

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_f32_with_gapless)

```rust
#[cfg(feature = "fs")]
pub fn decode_mp3_file_f32_with_gapless(
    path: impl AsPath,
    options: &Mp3DecodeOptions,
) -> CodecResult<Mp3DecodedAudio<f32>>
```

MP3 ファイルをギャップレス情報付きで全フレーム `f32` PCM へ一括復号します。Feature は `all(mp3, fs)`。

## `dotrs-audio::codec_bridge` ブリッジ関数詳細（4 件）

### decode_mp3_bytes_to_f32

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_to_f32)

```rust
#[cfg(feature = "codec-mp3")]
pub fn decode_mp3_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`AudioQuota` を `quota_to_codec_quota` で変換して `decode_mp3_bytes_f32` を呼び出し、エラーを `map_codec_error` で [`AudioError`](../core/types/AudioError.md) へ変換して返します。Feature は `codec-mp3`。

### decode_mp3_bytes_with_gapless

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_bytes_with_gapless)

```rust
#[cfg(feature = "codec-mp3")]
pub fn decode_mp3_bytes_with_gapless(
    data: &[u8],
    gapless_trim: bool,
    quota: &AudioQuota,
) -> Result<Mp3DecodedAudio<f32>, AudioError>
```

`Mp3DecodeOptions::new().with_gapless_trim(gapless_trim).with_quota(quota_to_codec_quota(quota))` を構築して `decode_mp3_bytes_f32_with_gapless` を呼び出し、エラーを `AudioError` へ変換します。Feature は `codec-mp3`。

### decode_mp3_file_to_f32

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_to_f32)

```rust
#[cfg(all(feature = "codec-mp3", feature = "fs"))]
pub fn decode_mp3_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

MP3 ファイルを `AudioQuota` 防御付きで全フレーム `f32` PCM へ一括復号します。Feature は `all(codec-mp3, fs)`。

### decode_mp3_file_with_gapless

[コード例を見る](../../examples/codec_mp3/Mp3DecodeHelpers.md#decode_mp3_file_with_gapless)

```rust
#[cfg(all(feature = "codec-mp3", feature = "fs"))]
pub fn decode_mp3_file_with_gapless(
    path: impl AsPath,
    gapless_trim: bool,
    quota: &AudioQuota,
) -> Result<Mp3DecodedAudio<f32>, AudioError>
```

MP3 ファイルを `AudioQuota` 防御・ギャップレス情報付きで全フレーム `f32` PCM へ一括復号します。Feature は `all(codec-mp3, fs)`。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3DecodeHelpers.md)
- [Mp3Decoder](./Mp3Decoder.md)
- [codec_bridge](../codec/DecoderStreamBridge.md)
- [AudioError](../core/types/AudioError.md)
- [AudioQuota](../core/AudioQuota.md)
- [CodecError](../codec/types/CodecError.md)
- [CodecQuota](../codec/CodecQuota.md)
