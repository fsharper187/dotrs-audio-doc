[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md)

# VorbisEncodeOptions

[`OggVorbisEncoder`](../VorbisEncoder.md) および [`VorbisEncodeHelpers`](../VorbisEncodeHelpers.md) で使用するブロックモード列挙型 `VorbisBlockMode` とエンコード設定構造体 `VorbisEncodeOptions`（計 2 シンボル）を提供するページです。

- **収録公開シンボル（2 件）**: `VorbisBlockMode`, `VorbisEncodeOptions`
- **公開パス**: `dotrs_audio_codec::{VorbisBlockMode, VorbisEncodeOptions}` / `dotrs_audio::codec::{VorbisBlockMode, VorbisEncodeOptions}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連ドメイン**: [`codec_core`](../../codec/index.md)（`CodecQuota`） / [`codec_ogg`](../../codec_ogg/index.md)（`DEFAULT_OGG_STREAM_SERIAL`・`DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES`）

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum VorbisBlockMode {
    #[default]
    Auto,
    Hybrid { blocksize_0: u16, blocksize_1: u16 },
    Fixed(u16),
}

#[derive(Clone, Debug, PartialEq)]
pub struct VorbisEncodeOptions { /* 内部フィールド非公開 */ }
```

- **`VorbisEncodeOptions` 既定値（`Default` / `new()`）**:
  - `quality`: `0.5`（`VORBIS_DEFAULT_QUALITY`）
  - `nominal_bitrate_hint`: `None`
  - `block_mode`: `VorbisBlockMode::Auto`
  - `serial_number`: `DEFAULT_OGG_STREAM_SERIAL`
  - `vendor`: `None`（書出時は `VORBIS_DEFAULT_VENDOR_STRING` を使用）
  - `comments`: 空 `Vec`
  - `loop_start` / `loop_length` / `loop_end`: いずれも `None`
  - `max_page_payload_bytes`: `DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES`
  - `quota`: `CodecQuota::new()`

> [!IMPORTANT]
> エンコード時の内部検証ルール: サンプルレートは `1..=200_000` Hz、チャンネル数は `1..=8`、品質は `-0.1..=1.0` の有限値、各ブロックサイズは `64..=8192` の 2 のべき乗かつ `blocksize_0 <= blocksize_1`、ループ長は 1 以上（加算オーバーフローなし）、ループ終端は開始より大、コメントキーは非空かつ ASCII `0x20..=0x7D` で `'='` を含まない必要があります。

## 公開 API 一覧

### vorbisblockmode_resolve

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#vorbisblockmode_resolve)

```rust
pub const fn resolve(self) -> CodecResult<(u16, u16, bool)>
```

実効の `(blocksize_0, blocksize_1, is_hybrid)` を解決・検証します。不正なブロックサイズや `blocksize_0 > blocksize_1` の場合は `InvalidParameter` を返します。

### new

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値で `VorbisEncodeOptions` を構築します。

### with_quality

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_quality)

```rust
pub const fn with_quality(mut self, quality: f32) -> Self
```

品質パラメータ（`-0.1..=1.0`、既定 `0.5`）を設定します。

### with_nominal_bitrate_hint

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_nominal_bitrate_hint)

```rust
pub const fn with_nominal_bitrate_hint(mut self, bitrate_bps: u32) -> Self
```

Identification ヘッダに記録する公称ビットレートヒント（bps）を設定します。

### with_block_mode

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_block_mode)

```rust
pub const fn with_block_mode(mut self, block_mode: VorbisBlockMode) -> Self
```

ブロックサイズ制御モードを設定します。

### with_fixed_blocksize

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_fixed_blocksize)

```rust
pub const fn with_fixed_blocksize(mut self, blocksize: u16) -> Self
```

`VorbisBlockMode::Fixed(blocksize)` を設定します。

### with_hybrid_blocksizes

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_hybrid_blocksizes)

```rust
pub const fn with_hybrid_blocksizes(mut self, blocksize_0: u16, blocksize_1: u16) -> Self
```

`VorbisBlockMode::Hybrid { blocksize_0, blocksize_1 }` を設定します。

### with_serial_number

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_serial_number)

```rust
pub const fn with_serial_number(mut self, serial_number: u32) -> Self
```

Ogg 論理ストリームのシリアル番号を設定します。

### with_vendor

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_vendor)

```rust
pub fn with_vendor(mut self, vendor: impl Into<String>) -> Self
```

Vorbis Comment に書き込むベンダ文字列を設定します。

### with_comment

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_comment)

```rust
pub fn with_comment(mut self, key: impl Into<String>, value: impl Into<String>) -> Self
```

Vorbis Comment のユーザーエントリ（`KEY=VALUE`）を 1 件追加します。

### with_loop_start

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_start)

```rust
pub const fn with_loop_start(mut self, start_frame: u64) -> Self
```

ゲーム用ループ開始フレーム（`LOOPSTART`）を設定します。

### with_loop_length

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_length)

```rust
pub const fn with_loop_length(mut self, length_frames: u64) -> Self
```

ゲーム用ループ長（`LOOPLENGTH`）を設定します。

### with_loop_end

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_end)

```rust
pub const fn with_loop_end(mut self, end_frame: u64) -> Self
```

ゲーム用ループ終端フレーム（`LOOPEND`）を設定します。

### with_loop_region

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_region)

```rust
pub const fn with_loop_region(mut self, start_frame: u64, length_frames: u64) -> Self
```

`LOOPSTART` と `LOOPLENGTH` を一括設定し、`loop_end` を `None` にリセットします。

### with_loop_points

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_loop_points)

```rust
pub const fn with_loop_points(mut self, start_frame: u64, end_frame: u64) -> Self
```

`LOOPSTART` と `LOOPEND` を一括設定し、`loop_length` を `None` にリセットします。

### with_max_page_payload_bytes

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_max_page_payload_bytes)

```rust
pub const fn with_max_page_payload_bytes(mut self, max_bytes: usize) -> Self
```

Ogg 1 ページあたりの最大ペイロード長（バイト）を設定します。

### with_quota

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

共通コーデッククォータを設定します。

### quality

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#quality)

```rust
pub const fn quality(&self) -> f32
```

設定済みの品質パラメータを返します。

### nominal_bitrate_hint

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#nominal_bitrate_hint)

```rust
pub const fn nominal_bitrate_hint(&self) -> Option<u32>
```

明示指定された公称ビットレートヒントを返します。

### block_mode

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#block_mode)

```rust
pub const fn block_mode(&self) -> VorbisBlockMode
```

現在のブロックサイズ制御モードを返します。

### serial_number

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#serial_number)

```rust
pub const fn serial_number(&self) -> u32
```

現在の Ogg 論理ストリームシリアル番号を返します。

### vendor

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#vendor)

```rust
pub fn vendor(&self) -> Option<&str>
```

明示指定されたベンダ文字列参照を返します。

### comments

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#comments)

```rust
pub fn comments(&self) -> &[(String, String)]
```

追加済みのコメントエントリ一覧参照を返します。

### loop_start

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#loop_start)

```rust
pub const fn loop_start(&self) -> Option<u64>
```

ゲーム用ループ開始フレームを返します。

### loop_length

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#loop_length)

```rust
pub const fn loop_length(&self) -> Option<u64>
```

ゲーム用ループ長（フレーム）を返します。

### loop_end

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#loop_end)

```rust
pub const fn loop_end(&self) -> Option<u64>
```

ゲーム用ループ終端フレームを返します。

### max_page_payload_bytes

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#max_page_payload_bytes)

```rust
pub const fn max_page_payload_bytes(&self) -> usize
```

Ogg 1 ページあたりの最大ペイロード長を返します。

### quota

[コード例を見る](../../../examples/codec_vorbis/types/VorbisEncodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の `CodecQuota` を返します。
