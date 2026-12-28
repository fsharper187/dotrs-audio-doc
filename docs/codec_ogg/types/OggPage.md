[仕様トップ](../../index.md) > [codec_ogg](../index.md) > OggPage ｜ [この型のコード例一覧へ](../../../examples/codec_ogg/types/OggPage.md)

# OggPage

RFC 3533 §6 Ogg ページを表す `OggPage`、固定ヘッダおよびセグメントテーブルを保持する `OggPageHeader`、ならびに `header_type_flag` ビット集合 `OggPageFlags` の 3 型を定義します。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::page`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 固定 27 バイトヘッダ構造

| バイト位置 | サイズ | エンディアン | フィールド |
| :--- | ---: | :--- | :--- |
| `0..4` | 4 | 固定 | キャプチャパターン（`"OggS"`） |
| `4` | 1 | 符号なし | `version`（現行 `0`） |
| `5` | 1 | ビット集合 | `flags`（`0x01`: `CONTINUED`, `0x02`: `BOS`, `0x04`: `EOS`） |
| `6..14` | 8 | LE | `granule_position`（`i64`） |
| `14..18` | 4 | LE | `stream_serial`（`u32`） |
| `18..22` | 4 | LE | `page_sequence`（`u32`） |
| `22..26` | 4 | LE | `crc_checksum`（`u32`） |
| `26` | 1 | 符号なし | `page_segments`（`0..=255`） |

---

## 1. `OggPage`

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct OggPage {
    pub offset: u64,
    pub header: OggPageHeader,
    pub body: Vec<u8>,
}
```

### compute_crc

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#compute_crc)

```rust
pub fn compute_crc(&self) -> u32
```

`compute_ogg_page_crc` を用いて、現在のヘッダ（CRC 領域ゼロ扱い）・セグメントテーブル・ボディに対する RFC 3533 直接 CRC-32 を算出します。

### verify_crc

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#verify_crc)

```rust
pub fn verify_crc(&self) -> bool
```

`self.compute_crc() == self.header.crc_checksum` の結果を返します。

### encode_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#encode_bytes)

```rust
pub fn encode_bytes(&self) -> Vec<u8>
```

計算済みの CRC-32 を固定ヘッダ `22..26` へ埋め込み、固定ヘッダ＋セグメントテーブル＋ボディからなる生 Ogg ページバイト列を生成します。

---

## 2. `OggPageHeader`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OggPageHeader {
    pub version: u8,
    pub flags: OggPageFlags,
    pub granule_position: i64,
    pub stream_serial: u32,
    pub page_sequence: u32,
    pub crc_checksum: u32,
    pub page_segments: u8,
    /* 非公開フィールド segment_table: [u8; 255] */
}
```

### create

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#create)

```rust
pub fn create(
    flags: OggPageFlags,
    granule_position: i64,
    stream_serial: u32,
    page_sequence: u32,
    segments: &[u8],
) -> CodecResult<Self>
```

セグメント長スライスからページヘッダを構築します。`version` は `0`、`crc_checksum` は `0` で初期化されます。

- **主なエラー**：`InvalidParameter`（`segments.len() > 255`）

### granule_position_raw

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#granule_position_raw)

```rust
pub const fn granule_position_raw(&self) -> u64
```

`granule_position` を生の 64-bit 符号なし整数（`as u64`）として返します。

### has_known_granule

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#has_known_granule)

```rust
pub const fn has_known_granule(&self) -> bool
```

`self.granule_position >= 0` であるかを返します。

### segments

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#segments)

```rust
pub fn segments(&self) -> &[u8]
```

`page_segments` 個分の有効なセグメントテーブル切片を返します。

### body_byte_len

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#body_byte_len)

```rust
pub fn body_byte_len(&self) -> usize
```

セグメントテーブルの各要素の合計によるページボディ総バイト数を返します。

### header_byte_len

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#header_byte_len)

```rust
pub const fn header_byte_len(&self) -> usize
```

`27 + page_segments`（固定ヘッダ長＋セグメントテーブル長）を返します。

### total_page_byte_len

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#total_page_byte_len)

```rust
pub fn total_page_byte_len(&self) -> usize
```

ヘッダ長＋ボディ長の合計バイト数を返します。

### encode_fixed_header

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#encode_fixed_header)

```rust
pub fn encode_fixed_header(&self) -> [u8; OGG_PAGE_FIXED_HEADER_BYTES]
```

27 バイトの固定ヘッダ配列へリトルエンディアンで直列化します。`crc_checksum` もそのまま出力されます。

### parse_fixed_header

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#parse_fixed_header)

```rust
pub fn parse_fixed_header(
    raw: &[u8; OGG_PAGE_FIXED_HEADER_BYTES],
    strict_flags: bool,
) -> CodecResult<Self>
```

固定 27 バイト配列を検証・解析します（セグメントテーブルは別途充填されます）。

- **主なエラー**：
  - `InvalidMagic` — 先頭 4 バイトが `"OggS"` でない
  - `UnsupportedContainer` — `version` が `0` でない
  - `CorruptHeader` — `strict_flags = true` 時に未定義予約フラグビットが立っている

---

## 3. `OggPageFlags`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OggPageFlags(u8);
```

関連定数（5 件）：

| 定数名 | 値 | 意味 |
| :--- | :--- | :--- |
| `OggPageFlags::NONE` | `0x00` | フラグなし |
| `OggPageFlags::CONTINUED` | `0x01` | 前ページからの継続パケット |
| `OggPageFlags::BOS` | `0x02` | 論理ビットストリーム先頭 |
| `OggPageFlags::EOS` | `0x04` | 論理ビットストリーム終端 |
| `OggPageFlags::VALID_MASK` | `0x07` | 定義済み有効ビットマスク |

### from_bits_retain

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#from_bits_retain)

```rust
pub const fn from_bits_retain(bits: u8) -> Self
```

未定義予約ビットを含めた生の 8-bit 値を保持して `OggPageFlags` を構築します。

### from_bits_strict

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#from_bits_strict)

```rust
pub const fn from_bits_strict(bits: u8) -> Option<Self>
```

未定義予約ビット（`!0x07`）がすべて `0` の場合のみ `Some(Self)` を返します。

### bits

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#bits)

```rust
pub const fn bits(self) -> u8
```

生の 8-bit フラグ値を返します。

### is_continued

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#is_continued)

```rust
pub const fn is_continued(self) -> bool
```

`CONTINUED`（`0x01`）ビットが立っているかを返します。

### is_bos

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#is_bos)

```rust
pub const fn is_bos(self) -> bool
```

`BOS`（`0x02`）ビットが立っているかを返します。

### is_eos

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#is_eos)

```rust
pub const fn is_eos(self) -> bool
```

`EOS`（`0x04`）ビットが立っているかを返します。

### has_reserved_bits

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#has_reserved_bits)

```rust
pub const fn has_reserved_bits(self) -> bool
```

未定義予約ビット（`!0x07`）が 1 つでもセットされているかを返します。

### union

[コード例を見る](../../../examples/codec_ogg/types/OggPage.md#union)

```rust
pub const fn union(self, other: Self) -> Self
```

2 つの `OggPageFlags` のビット論理和を返します。

関連：[OggSyncReader](../OggSyncReader.md)、[OggCrc32](../OggCrc32.md)、[OggConstants](../OggConstants.md)
