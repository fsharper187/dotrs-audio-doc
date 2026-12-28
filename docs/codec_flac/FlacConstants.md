[仕様トップ](../index.md) > [codec_flac](./index.md) > FlacConstants ｜ [この型のコード例一覧へ](../../examples/codec_flac/FlacConstants.md)

# FlacConstants

RFC 9639 FLAC ストリームの識別・検証・メタデータ構成で使用する公開定数群（全 8 定数）です。

* **所属クレート：** `dotrs_audio_codec`
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 定数一覧

| 定数 | 型 | 値 | 定義ファイル | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `FLAC_DEFAULT_VENDOR_STRING` | `&str` | `"dotrs-audio 0.1.4"` | `flac/options.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_default_vendor_string) |
| `FLAC_MAGIC` | `[u8; 4]` | `*b"fLaC"` | `flac/metadata.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_magic) |
| `FLAC_MAX_CHANNELS` | `u16` | `8` | `flac/options.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_max_channels) |
| `FLAC_MAX_METADATA_BLOCK_BYTES` | `usize` | `0x00FF_FFFF` | `flac/options.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_max_metadata_block_bytes) |
| `FLAC_MAX_SAMPLE_RATE` | `u32` | `655_350` | `flac/options.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_max_sample_rate) |
| `FLAC_SEEKPOINT_BYTES` | `usize` | `18` | `flac/metadata.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_seekpoint_bytes) |
| `FLAC_SEEKPOINT_PLACEHOLDER` | `u64` | `0xFFFF_FFFF_FFFF_FFFF` | `flac/metadata.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_seekpoint_placeholder) |
| `FLAC_STREAMINFO_BYTES` | `usize` | `34` | `flac/metadata.rs` | [例](../../examples/codec_flac/FlacConstants.md#flac_streaminfo_bytes) |

---

## 定数詳細

### FLAC_DEFAULT_VENDOR_STRING

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_default_vendor_string)

```rust
pub const FLAC_DEFAULT_VENDOR_STRING: &str = "dotrs-audio 0.1.4";
```

`VORBIS_COMMENT` メタデータブロックのエンコード時に、ベンダ文字列が明示指定されなかった場合に使用される既定値です。

### FLAC_MAGIC

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_magic)

```rust
pub const FLAC_MAGIC: [u8; 4] = *b"fLaC";
```

FLAC ストリーム先頭の 4 バイトマジックシーケンス（ASCII `"fLaC"`）です。

### FLAC_MAX_CHANNELS

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_max_channels)

```rust
pub const FLAC_MAX_CHANNELS: u16 = 8;
```

RFC 9639 で規定されている最大チャンネル数（8 チャンネル）です。

### FLAC_MAX_METADATA_BLOCK_BYTES

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_max_metadata_block_bytes)

```rust
pub const FLAC_MAX_METADATA_BLOCK_BYTES: usize = 0x00FF_FFFF;
```

FLAC メタデータブロックヘッダの 24-bit 長フィールドで表現可能な最大ペイロード長（16,777,215 バイト）です。

### FLAC_MAX_SAMPLE_RATE

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_max_sample_rate)

```rust
pub const FLAC_MAX_SAMPLE_RATE: u32 = 655_350;
```

RFC 9639 で規定されている最大サンプルレート（655,350 Hz）です。

### FLAC_SEEKPOINT_BYTES

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_seekpoint_bytes)

```rust
pub const FLAC_SEEKPOINT_BYTES: usize = 18;
```

`SEEKTABLE` メタデータブロック内の 1 エントリあたりの固定長（`sample_number: u64` + `stream_offset: u64` + `frame_samples: u16` ＝ 18 バイト）です。

### FLAC_SEEKPOINT_PLACEHOLDER

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_seekpoint_placeholder)

```rust
pub const FLAC_SEEKPOINT_PLACEHOLDER: u64 = 0xFFFF_FFFF_FFFF_FFFF;
```

RFC 9639 §8.5 で定義された `SEEKTABLE` のプレースホルダ識別値（`sample_number` がこの値のエントリはデコード時にスキップされます）です。

### FLAC_STREAMINFO_BYTES

[コード例を見る](../../examples/codec_flac/FlacConstants.md#flac_streaminfo_bytes)

```rust
pub const FLAC_STREAMINFO_BYTES: usize = 34;
```

`STREAMINFO` メタデータブロックの固定ペイロード長（34 バイト）です。[FlacStreamInfo::parse_bytes](./types/FlacStreamInfo.md#parse_bytes) / `encode_bytes` が扱うバイト配列長と一致します。
