[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisCommentAndLoop ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md)

# VorbisCommentAndLoop

Vorbis Comment（Packet 2）メタデータおよびゲーム用ループタグ情報の構造体群（計 3 シンボル: `VorbisCommentEntry`, `VorbisLoopInfo`, `VorbisComment`）を定義するページです。

- **収録公開シンボル（3 件）**: `VorbisCommentEntry`, `VorbisLoopInfo`, `VorbisComment`
- **公開パス**: `dotrs_audio_codec::{VorbisCommentEntry, VorbisLoopInfo, VorbisComment}` / `dotrs_audio::codec::{VorbisCommentEntry, VorbisLoopInfo, VorbisComment}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`

## 型定義とトレイト実装

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct VorbisCommentEntry {
    pub key: String,
    pub value: String,
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct VorbisLoopInfo {
    pub start_frame: u64,
    pub end_frame: Option<u64>,
    pub length_frames: Option<u64>,
}

#[derive(Clone, Debug, Eq, PartialEq)]
pub struct VorbisComment { /* 内部フィールド非公開 */ }
```

### ループタグ自動抽出ルール（ASCII 大文字小文字非依存）

- 開始フレーム: `LOOPSTART` / `LOOP_START` / `LOOPPOINT`
- ループ長: `LOOPLENGTH` / `LOOP_LENGTH`
- 終端フレーム: `LOOPEND` / `LOOP_END`

## API 詳細

### vorbiscommententry_key

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscommententry_key)

```rust
pub fn key(&self) -> &str
```

エントリのキー文字列参照を返します。

### vorbiscommententry_value

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscommententry_value)

```rust
pub fn value(&self) -> &str
```

エントリの値文字列参照を返します。

### vorbisloopinfo_resolve_for_total_frames

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbisloopinfo_resolve_for_total_frames)

```rust
pub const fn resolve_for_total_frames(&self, total_frames: u64) -> Option<(u64, u64)>
```

総フレーム数が判明している場合に有効なループ区間 `(start, end)` を解決します。`start_frame >= total_frames` または実効終端 `<= start_frame` のときは `None` を返します。`end_frame` が `None` の場合は `total_frames` が終端上限になります。

### vorbiscomment_from_parts

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_from_parts)

```rust
pub fn from_parts(vendor: String, entries: Vec<VorbisCommentEntry>) -> Self
```

ベンダ文字列とエントリ一覧から `VorbisComment` を構築し、ループタグを自動抽出します。

### vorbiscomment_empty

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_empty)

```rust
pub fn empty() -> Self
```

空のベンダ文字列と空のエントリ一覧を持つ `VorbisComment` を返します。

### vorbiscomment_parse_packet

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_parse_packet)

```rust
pub fn parse_packet(packet: &[u8], quota: &CodecQuota) -> CodecResult<Self>
```

Packet 2（先頭識別子 `VORBIS_PACKET_COMMENT`）をクォータ検証付きで解析し、`VorbisComment` を返します。

### vorbiscomment_vendor

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_vendor)

```rust
pub fn vendor(&self) -> &str
```

ベンダ文字列参照を返します。

### vorbiscomment_entries

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_entries)

```rust
pub fn entries(&self) -> &[VorbisCommentEntry]
```

すべての `VorbisCommentEntry` スライス参照を返します。

### vorbiscomment_len

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_len)

```rust
pub fn len(&self) -> usize
```

登録されているコメントエントリ数を返します。

### vorbiscomment_is_empty

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_is_empty)

```rust
pub fn is_empty(&self) -> bool
```

コメントエントリ数が `0` の場合に `true` を返します。

### vorbiscomment_get_first

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_get_first)

```rust
pub fn get_first(&self, key: &str) -> Option<&str>
```

ASCII 大文字小文字非依存で先頭に一致するエントリの値参照を返します。

### vorbiscomment_loop_info

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_loop_info)

```rust
pub const fn loop_info(&self) -> Option<VorbisLoopInfo>
```

解析時に抽出された `VorbisLoopInfo` を返します。
