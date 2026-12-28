[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisDecodeHelpers ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisDecodeHelpers.md)

# VorbisDecodeHelpers

Ogg Vorbis バイト列およびファイルを一括デコードする自由関数群（計 11 シンボル）です。`CodecQuota` / `CodecResult` ベースの 7 関数は `dotrs-audio-codec` と `dotrs-audio::codec` の双方に公開され、`AudioQuota` / `Result<T, AudioError>` ベースのブリッジ 4 関数は `dotrs-audio::codec` にのみ公開されます。

- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisDecodedAudio`](./types/VorbisDecodeOptions.md) / [`VorbisLoopInfo`](./types/VorbisCommentAndLoop.md)
- **関連ドメイン**: [`codec_core`](../codec/index.md) / [`codec_bridge`](../codec/DecoderStreamBridge.md) / [`core`](../core/index.md)

## 公開関数一覧

| 関数名 | 公開パス | Feature 条件 | 戻り値型 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode_vorbis_bytes_f32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f32) |
| `decode_vorbis_bytes_f32_with_loop` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<VorbisDecodedAudio<f32>>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f32_with_loop) |
| `decode_vorbis_bytes_f64` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<(AudioStreamInfo, Vec<f64>)>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f64) |
| `decode_vorbis_bytes_i16` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<(AudioStreamInfo, Vec<i16>)>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_i16) |
| `decode_vorbis_bytes_i32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `vorbis` / `codec-vorbis` | `CodecResult<(AudioStreamInfo, Vec<i32>)>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_i32) |
| `decode_vorbis_file_f32` | `dotrs_audio_codec` / `dotrs_audio::codec` | `all(vorbis, fs)` / `all(codec-vorbis, fs)` | `CodecResult<(AudioStreamInfo, Vec<f32>)>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_f32) |
| `decode_vorbis_file_f32_with_loop` | `dotrs_audio_codec` / `dotrs_audio::codec` | `all(vorbis, fs)` / `all(codec-vorbis, fs)` | `CodecResult<VorbisDecodedAudio<f32>>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_f32_with_loop) |
| `decode_vorbis_bytes_to_f32` | `dotrs_audio::codec`（`codec_bridge` 経由） | `codec-vorbis` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_to_f32) |
| `decode_vorbis_bytes_with_loop` | `dotrs_audio::codec`（`codec_bridge` 経由） | `codec-vorbis` | `Result<VorbisDecodedAudio<f32>, AudioError>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_with_loop) |
| `decode_vorbis_file_to_f32` | `dotrs_audio::codec`（`codec_bridge` 経由） | `all(codec-vorbis, fs)` | `Result<(AudioStreamInfo, Vec<f32>), AudioError>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_to_f32) |
| `decode_vorbis_file_with_loop` | `dotrs_audio::codec`（`codec_bridge` 経由） | `all(codec-vorbis, fs)` | `Result<VorbisDecodedAudio<f32>, AudioError>` | [例](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_with_loop) |

> [!NOTE]
> `AsPath` は `dotrs::System::IO::AsPath`（`fs` Feature 有効時）です。ブリッジ 4 関数は内部で `quota_to_codec_quota(quota)` による上限変換を行い、発生エラーは `map_codec_error` で日本語メッセージを維持したまま `AudioError` へ変換します。

## 関数詳細

### decode_vorbis_bytes_f32

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f32)

```rust
pub fn decode_vorbis_bytes_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

メモリ上の Ogg Vorbis バイト列をクォータ検証付きで全フレーム `f32` インターリーブ PCM へ一括デコードします。

### decode_vorbis_bytes_f32_with_loop

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f32_with_loop)

```rust
pub fn decode_vorbis_bytes_f32_with_loop(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<VorbisDecodedAudio<f32>>
```

Ogg Vorbis バイト列を全フレーム `f32` へ一括デコードし、`(AudioStreamInfo, Option<VorbisLoopInfo>, Vec<f32>)` を返します。

### decode_vorbis_bytes_f64

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_f64)

```rust
pub fn decode_vorbis_bytes_f64(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f64>)>
```

Ogg Vorbis バイト列を全フレーム `f64` インターリーブ PCM へ一括デコードします。

### decode_vorbis_bytes_i16

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_i16)

```rust
pub fn decode_vorbis_bytes_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

Ogg Vorbis バイト列を全フレーム `i16` インターリーブ PCM へ一括デコードします。

### decode_vorbis_bytes_i32

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_i32)

```rust
pub fn decode_vorbis_bytes_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

Ogg Vorbis バイト列を全フレーム左詰めフルスケール `i32` インターリーブ PCM へ一括デコードします。

### decode_vorbis_file_f32

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_f32)

```rust
#[cfg(feature = "fs")]
pub fn decode_vorbis_file_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

ファイルから Ogg Vorbis ストリームを読み込み、`f32` インターリーブ PCM へ一括デコードします（`fs` Feature 必須）。

### decode_vorbis_file_f32_with_loop

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_f32_with_loop)

```rust
#[cfg(feature = "fs")]
pub fn decode_vorbis_file_f32_with_loop(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<VorbisDecodedAudio<f32>>
```

ファイルから Ogg Vorbis ストリームを読み込み、ループタグ情報付きで `f32` へ一括デコードします（`fs` Feature 必須）。

### decode_vorbis_bytes_to_f32

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_to_f32)

```rust
pub fn decode_vorbis_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。`AudioQuota` 防御付きで Ogg Vorbis バイト列を全フレーム `f32` へ復号し、エラーを `AudioError` へ変換して返します。

### decode_vorbis_bytes_with_loop

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_bytes_with_loop)

```rust
pub fn decode_vorbis_bytes_with_loop(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<VorbisDecodedAudio<f32>, AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。`AudioQuota` 防御・ループタグ情報付きで Ogg Vorbis バイト列を全フレーム `f32` へ復号します。

### decode_vorbis_file_to_f32

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_to_f32)

```rust
#[cfg(feature = "fs")]
pub fn decode_vorbis_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。`AudioQuota` 防御付きで Ogg Vorbis ファイルを全フレーム `f32` へ復号します（`codec-vorbis` ＋ `fs` 必須）。

### decode_vorbis_file_with_loop

[コード例を見る](../../examples/codec_vorbis/VorbisDecodeHelpers.md#decode_vorbis_file_with_loop)

```rust
#[cfg(feature = "fs")]
pub fn decode_vorbis_file_with_loop(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<VorbisDecodedAudio<f32>, AudioError>
```

`dotrs_audio::codec` ブリッジ関数です。`AudioQuota` 防御・ループタグ情報付きで Ogg Vorbis ファイルを全フレーム `f32` へ復号します（`codec-vorbis` ＋ `fs` 必須）。
