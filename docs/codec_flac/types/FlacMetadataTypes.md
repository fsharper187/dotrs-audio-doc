[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacMetadataTypes ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacMetadataTypes.md)

# FlacMetadataTypes

FLAC のメタデータブロックを表現する `FlacSeekPoint`（RFC 9639 §8.5 `SEEKTABLE`）と `FlacVorbisComments`（RFC 9639 §8.6 `VORBIS_COMMENT`）の 2 型です。

* **所属クレート / モジュール：** `dotrs_audio_codec`（定義：`dotrs_audio_codec::flac::metadata`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## `FlacSeekPoint`

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct FlacSeekPoint {
    pub sample_number: u64,
    pub stream_offset: u64,
    pub frame_samples: u16,
}
```

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `sample_number` | `u64` | 対象フレームの開始サンプル番号 |
| `stream_offset` | `u64` | `first_frame_offset` からの相対バイト位置 |
| `frame_samples` | `u16` | 対象フレームに含まれるサンプルフレーム数 |

※`FlacSeekPoint` は純粋データ型のため、構築・参照例は [basic_usage](../../../examples/codec_flac/types/FlacMetadataTypes.md#basic_usage) に掲載しています。プレースホルダ識別値については [FLAC_SEEKPOINT_PLACEHOLDER](../FlacConstants.md#flac_seekpoint_placeholder) を参照してください。

---

## `FlacVorbisComments`

* **実装トレイト：** `Clone`, `Debug`, `Eq`, `PartialEq`

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct FlacVorbisComments {
    pub vendor: String,
    pub comments: Vec<String>,
}
```

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `vendor` | `alloc::string::String` | エンコーダのベンダ文字列 |
| `comments` | `alloc::vec::Vec<alloc::string::String>` | `"KEY=VALUE"` 形式のタグ文字列一覧 |

### get_first

[コード例を見る](../../../examples/codec_flac/types/FlacMetadataTypes.md#get_first)

```rust
pub fn get_first(&self, key: &str) -> Option<&str>
```

ASCII 大文字・小文字を区別せず、指定された `key` に一致する最初のタグエントリの値部分（`=` より後ろ）を返します。該当エントリが存在しない場合は `None` を返します。
