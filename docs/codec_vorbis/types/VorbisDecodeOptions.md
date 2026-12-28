[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisDecodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md)

# VorbisDecodeOptions

[`VorbisDecoder`](../VorbisDecoder.md) の詳細デコードオプション構造体 `VorbisDecodeOptions` およびループ情報付き一括デコード戻り値エイリアス `VorbisDecodedAudio<T>`（計 2 シンボル）を定義するページです。

- **収録公開シンボル（2 件）**: `VorbisDecodeOptions`, `VorbisDecodedAudio`
- **公開パス**: `dotrs_audio_codec::{VorbisDecodeOptions, VorbisDecodedAudio}` / `dotrs_audio::codec::{VorbisDecodeOptions, VorbisDecodedAudio}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連ドメイン**: [`codec_core`](../../codec/index.md)（`CodecQuota`・`AudioStreamInfo`）

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct VorbisDecodeOptions { /* 内部フィールド非公開 */ }

pub type VorbisDecodedAudio<T> = (AudioStreamInfo, Option<VorbisLoopInfo>, Vec<T>);
```

- **既定値（`Default` / `VorbisDecodeOptions::new()`）**:
  - `quota`: `CodecQuota::new()`
  - `allow_chained_streams`: `true`
  - `resync_corrupt_pages`: `false`

## 公開 API 一覧

| 名前 | 戻り値型 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定オプションを構築 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#new) |
| `with_quota` | `Self` | コーデッククォータを設定 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#with_quota) |
| `with_allow_chained_streams` | `Self` | 連鎖ストリーム継続を設定 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#with_allow_chained_streams) |
| `with_resync_corrupt_pages` | `Self` | 破損ページ再同期スキップを設定 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#with_resync_corrupt_pages) |
| `quota` | `CodecQuota` | 適用中クォータを取得 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#quota) |
| `allow_chained_streams` | `bool` | 連鎖ストリーム許可状態を取得 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#allow_chained_streams) |
| `resync_corrupt_pages` | `bool` | 破損ページ再同期状態を取得 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#resync_corrupt_pages) |
| `VorbisDecodedAudio` | 型エイリアス | ループタグ付き一括復号戻り値 | [例](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#vorbisdecodedaudio) |

## API 詳細

### new

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`CodecQuota::new()`、連鎖許可、再同期無効）でオプションを構築します。

### with_quota

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

適用する `CodecQuota` を差し替えます。

### with_allow_chained_streams

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#with_allow_chained_streams)

```rust
pub const fn with_allow_chained_streams(mut self, allow: bool) -> Self
```

Chained Ogg Vorbis ストリームの後続論理ストリームを継続復号するかどうかを設定します。

### with_resync_corrupt_pages

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#with_resync_corrupt_pages)

```rust
pub const fn with_resync_corrupt_pages(mut self, resync: bool) -> Self
```

CRC 不一致などの破損 Ogg ページを検出した際に再同期スキップを行うかどうかを設定します。

### quota

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

現在設定されている `CodecQuota` を返します。

### allow_chained_streams

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#allow_chained_streams)

```rust
pub const fn allow_chained_streams(&self) -> bool
```

連鎖ストリーム継続が有効な場合に `true` を返します。

### resync_corrupt_pages

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#resync_corrupt_pages)

```rust
pub const fn resync_corrupt_pages(&self) -> bool
```

破損ページ再同期スキップが有効な場合に `true` を返します。

### vorbisdecodedaudio

[コード例を見る](../../../examples/codec_vorbis/types/VorbisDecodeOptions.md#vorbisdecodedaudio)

```rust
pub type VorbisDecodedAudio<T> = (AudioStreamInfo, Option<VorbisLoopInfo>, Vec<T>);
```

[`VorbisDecodeHelpers`](../VorbisDecodeHelpers.md) のループタグ付き一括デコード関数（`decode_vorbis_bytes_f32_with_loop`・`decode_vorbis_file_f32_with_loop`・`decode_vorbis_bytes_with_loop`・`decode_vorbis_file_with_loop`）が返すタプル型エイリアスです。
