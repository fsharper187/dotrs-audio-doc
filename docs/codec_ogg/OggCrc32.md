[仕様トップ](../index.md) > [codec_ogg](./index.md) > OggCrc32 ｜ [この型のコード例一覧へ](../../examples/codec_ogg/OggCrc32.md)

# OggCrc32

RFC 3533 §6 準拠の Ogg 直接 MSB-first CRC-32（`refin = false`、`refout = false`、初期値 `0`、最終 XOR `0`、生成多項式 `0x04C1_1DB7`）定数および計算関数群です。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::crc`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

> [!NOTE]
> IEEE 802.3 の反転 CRC-32（`0xEDB8_8320`、初期値／最終 XOR `0xFFFF_FFFF`）とはパラメータが異なるため、Ogg ページの検証・生成には必ず本モジュールの関数を使用してください。

## 収録シンボル一覧（全 6 件）

| シンボル | 種別 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `OGG_CRC32_POLY` | `pub const u32` | 生成多項式 `0x04C1_1DB7` | [例](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_poly) |
| `OGG_CRC32_TABLE` | `pub const [u32; 256]` | コンパイル時生成の 256 エントリ参照テーブル | [例](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_table) |
| `ogg_crc32_byte` | `pub fn` | 現在の CRC に 1 バイトを投入（`#[inline]`） | [例](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_byte) |
| `ogg_crc32_update` | `pub fn` | 任意長バイト列を逐次投入 | [例](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_update) |
| `ogg_crc32` | `pub fn` | バイト列全体の Ogg CRC-32 を一括算出 | [例](../../examples/codec_ogg/OggCrc32.md#ogg_crc32) |
| `compute_ogg_page_crc` | `pub fn` | 複製ゼロで CRC フィールドをゼロ扱いしページ CRC-32 を算出 | [例](../../examples/codec_ogg/OggCrc32.md#compute_ogg_page_crc) |

## シンボル詳細

### OGG_CRC32_POLY

[コード例を見る](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_poly)

```rust
pub const OGG_CRC32_POLY: u32 = 0x04C1_1DB7;
```

RFC 3533 §6 で規定された直接 MSB-first CRC-32 生成多項式（非反転）です。

### OGG_CRC32_TABLE

[コード例を見る](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_table)

```rust
pub const OGG_CRC32_TABLE: [u32; 256] = build_ogg_crc32_table();
```

`OGG_CRC32_POLY` からコンパイル時 `const fn` 関数 `build_ogg_crc32_table()` で生成される 256 エントリの CRC-32 ルックアップテーブルです。全 256 要素の定義は `crates/dotrs-audio-codec/src/ogg/crc.rs` の `OGG_CRC32_TABLE` を参照してください。

### ogg_crc32_byte

[コード例を見る](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_byte)

```rust
#[inline]
pub fn ogg_crc32_byte(crc: u32, byte: u8) -> u32
```

現在の CRC-32 値 `crc` に 1 バイト `byte` を投入した新しい CRC-32 値を返します。内部ではテーブル参照に `.get(idx)` を用い、境界チェック付きで安全に計算します。

- **引数**：
  - `crc: u32` — 現在の CRC-32 累積値
  - `byte: u8` — 投入する 1 バイト
- **戻り値**：更新後の CRC-32 値

### ogg_crc32_update

[コード例を見る](../../examples/codec_ogg/OggCrc32.md#ogg_crc32_update)

```rust
pub fn ogg_crc32_update(mut crc: u32, bytes: &[u8]) -> u32
```

現在の CRC-32 値 `crc` に任意長バイト列 `bytes` を逐次投入した結果を返します。空スライス `&[]` の場合は `crc` をそのまま返します。

- **引数**：
  - `crc: u32` — 現在の CRC-32 累積値
  - `bytes: &[u8]` — 追加するバイト列
- **戻り値**：更新後の CRC-32 値

### ogg_crc32

[コード例を見る](../../examples/codec_ogg/OggCrc32.md#ogg_crc32)

```rust
pub fn ogg_crc32(bytes: &[u8]) -> u32
```

初期値 `0`・最終 XOR `0` でバイト列全体の Ogg 直接 CRC-32 値を算出します。

- **引数**：`bytes: &[u8]` — 対象バイト列
- **戻り値**：算出された CRC-32 値（`b""` では `0`）

### compute_ogg_page_crc

[コード例を見る](../../examples/codec_ogg/OggCrc32.md#compute_ogg_page_crc)

```rust
pub fn compute_ogg_page_crc(
    fixed_header_27: &[u8; 27],
    segment_table: &[u8],
    body: &[u8],
) -> u32
```

ページ全体の結合バッファを複製することなく、固定ヘッダのバイト `22..26`（`crc_checksum` 領域）を `[0, 0, 0, 0]` 扱いにして、固定ヘッダ・セグメントテーブル・ボディ全体の Ogg CRC-32 を算出します。

- **引数**：
  - `fixed_header_27: &[u8; 27]` — 27 バイト固定ヘッダ配列
  - `segment_table: &[u8]` — セグメントテーブル切片
  - `body: &[u8]` — ページボディバイト列
- **戻り値**：算出したページ CRC-32 値

関連：[OggPage](./types/OggPage.md)、[OggMuxer](./OggMuxer.md)、[OggSyncReader](./OggSyncReader.md)
