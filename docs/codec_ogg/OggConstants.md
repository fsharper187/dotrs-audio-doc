[仕様トップ](../index.md) > [codec_ogg](./index.md) > OggConstants ｜ [この型のコード例一覧へ](../../examples/codec_ogg/OggConstants.md)

# OggConstants

RFC 3533 Ogg ページ構造および `OggMuxer` で使用される公開定数群（全 10 件）です。

- 所属クレート：`dotrs-audio-codec`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 定数一覧（全 10 件）

| 定数名 | 型 | 値 | 定義ファイル | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES` | `usize` | `4_096` | `ogg/muxer.rs` | [例](../../examples/codec_ogg/OggConstants.md#default_ogg_max_page_payload_bytes) |
| `DEFAULT_OGG_STREAM_SERIAL` | `u32` | `1` | `ogg/muxer.rs` | [例](../../examples/codec_ogg/OggConstants.md#default_ogg_stream_serial) |
| `OGG_CAPTURE_PATTERN` | `[u8; 4]` | `*b"OggS"` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_capture_pattern) |
| `OGG_GRANULE_UNKNOWN` | `i64` | `-1` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_granule_unknown) |
| `OGG_MAX_PAGE_BODY_BYTES` | `usize` | `65_025` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_max_page_body_bytes) |
| `OGG_MAX_PAGE_BYTES` | `usize` | `65_307` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_max_page_bytes) |
| `OGG_MAX_SEGMENT_LEN` | `usize` | `255` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_max_segment_len) |
| `OGG_MAX_SEGMENTS` | `usize` | `255` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_max_segments) |
| `OGG_PAGE_FIXED_HEADER_BYTES` | `usize` | `27` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_page_fixed_header_bytes) |
| `OGG_STREAM_STRUCTURE_VERSION` | `u8` | `0` | `ogg/page.rs` | [例](../../examples/codec_ogg/OggConstants.md#ogg_stream_structure_version) |

## 定数詳細

### DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES

[コード例を見る](../../examples/codec_ogg/OggConstants.md#default_ogg_max_page_payload_bytes)

```rust
pub const DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES: usize = 4_096;
```

`OggMuxOptions::new()` が既定で採用する 1 ページあたり最大ペイロード長（4 KiB）です。

### DEFAULT_OGG_STREAM_SERIAL

[コード例を見る](../../examples/codec_ogg/OggConstants.md#default_ogg_stream_serial)

```rust
pub const DEFAULT_OGG_STREAM_SERIAL: u32 = 1;
```

`OggMuxOptions::new()` が既定で採用する決定論的な論理ストリームシリアル番号です（OS 乱数に依存しません）。

### OGG_CAPTURE_PATTERN

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_capture_pattern)

```rust
pub const OGG_CAPTURE_PATTERN: [u8; 4] = *b"OggS";
```

すべての Ogg ページ先頭 4 バイトに配置されるキャプチャパターンです。

### OGG_GRANULE_UNKNOWN

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_granule_unknown)

```rust
pub const OGG_GRANULE_UNKNOWN: i64 = -1;
```

ページ内に完了パケットが存在しない（またはパケット単位で有効な Granule Position が付与されない）ことを示す番兵値（`-1`）です。

### OGG_MAX_PAGE_BODY_BYTES

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_max_page_body_bytes)

```rust
pub const OGG_MAX_PAGE_BODY_BYTES: usize = 65_025;
```

1 ページあたりの最大ボディ長（`OGG_MAX_SEGMENTS * OGG_MAX_SEGMENT_LEN = 255 * 255` バイト）です。`OggMuxOptions::with_max_page_payload_bytes` のクランプ上限にも使用されます。

### OGG_MAX_PAGE_BYTES

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_max_page_bytes)

```rust
pub const OGG_MAX_PAGE_BYTES: usize = 65_307;
```

1 ページ全体の理論最大長（`27 + 255 + 65_025` バイト）です。

### OGG_MAX_SEGMENT_LEN

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_max_segment_len)

```rust
pub const OGG_MAX_SEGMENT_LEN: usize = 255;
```

1 セグメントあたりの最大データ長（バイト）です。`OggMuxOptions::with_max_page_payload_bytes` のクランプ下限にも使用されます。

### OGG_MAX_SEGMENTS

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_max_segments)

```rust
pub const OGG_MAX_SEGMENTS: usize = 255;
```

1 ページのセグメントテーブルに格納できる最大セグメント数です。

### OGG_PAGE_FIXED_HEADER_BYTES

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_page_fixed_header_bytes)

```rust
pub const OGG_PAGE_FIXED_HEADER_BYTES: usize = 27;
```

セグメントテーブルを除いた Ogg ページ固定ヘッダのバイト長（27 バイト）です。

### OGG_STREAM_STRUCTURE_VERSION

[コード例を見る](../../examples/codec_ogg/OggConstants.md#ogg_stream_structure_version)

```rust
pub const OGG_STREAM_STRUCTURE_VERSION: u8 = 0;
```

RFC 3533 で定義される現行の Ogg ストリーム構造バージョン番号（`0`）です。

関連：[OggPage](./types/OggPage.md)、[OggMuxOptions](./types/OggMuxOptions.md)、[OggCrc32](./OggCrc32.md)
