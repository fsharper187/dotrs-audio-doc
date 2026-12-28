[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3BitIo ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3BitIo.md)

# Mp3BitIo

境界超過・パニックゼロの MSB-first ビットリーダ `Mp3BitReader` と、ヒープ再確保を行わない固定容量 MP3 ビットリザーバ `Mp3BitReservoir` および容量定数 `MP3_BIT_RESERVOIR_BYTES` を提供します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/bitreader.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 定数一覧（1 件）

| 定数名 | 型・値 | 用途 |
| :--- | :--- | :--- |
| `MP3_BIT_RESERVOIR_BYTES` | `pub const MP3_BIT_RESERVOIR_BYTES: usize = 4_096;` | ヒープ再確保ゼロの固定容量 MP3 ビットリザーバサイズ（バイト）。 |

## 構造体定義

```rust
pub struct Mp3BitReader<'a> { /* 内部フィールド非公開（data, bit_pos） */ }

pub struct Mp3BitReservoir { /* 内部フィールド非公開（buf, len） */ }
```

- `Mp3BitReader<'a>`：トレイト派生・実装なし。
- `Mp3BitReservoir`：`Default` を実装（`Self::new()` に委譲）。

## メソッド一覧

| アンカー | 対象型 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `mp3bitreader_new` | `Mp3BitReader` | `Self` | 先頭ビット位置 0 のリーダを生成 | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_new) |
| `mp3bitreader_bit_pos` | `Mp3BitReader` | `usize` | 現在のビット位置を返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_bit_pos) |
| `mp3bitreader_total_bits` | `Mp3BitReader` | `usize` | バッファ総ビット長を返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_total_bits) |
| `mp3bitreader_remaining_bits` | `Mp3BitReader` | `usize` | 末尾までの残りビット数を返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_remaining_bits) |
| `mp3bitreader_remaining_bits_to` | `Mp3BitReader` | `usize` | 指定終端ビットまでの残りビット数を返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_remaining_bits_to) |
| `mp3bitreader_seek_bit` | `Mp3BitReader` | `()` | ビット位置をクランプ移動 | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_seek_bit) |
| `mp3bitreader_advance_bits` | `Mp3BitReader` | `()` | ビット位置をクランプ前進 | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_advance_bits) |
| `mp3bitreader_read_bit` | `Mp3BitReader` | `Option<u32>` | 1 ビット読み取り | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bit) |
| `mp3bitreader_read_bits` | `Mp3BitReader` | `Option<u32>` | 0..=32 ビット読み取り | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bits) |
| `mp3bitreader_peek_bits_zero_padded` | `Mp3BitReader` | `u32` | `end_bit` 超過分ゼロ埋めで先読み | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_peek_bits_zero_padded) |
| `mp3bitreader_read_bits_clamped` | `Mp3BitReader` | `u32` | `end_bit` クランプ付き読み取り | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bits_clamped) |
| `mp3bitreservoir_new` | `Mp3BitReservoir` | `Self` | 空の固定容量リザーバを生成 | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_new) |
| `mp3bitreservoir_clear` | `Mp3BitReservoir` | `()` | 有効長を 0 にして空状態へ戻す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_clear) |
| `mp3bitreservoir_len` | `Mp3BitReservoir` | `usize` | 現在の蓄積バイト数を返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_len) |
| `mp3bitreservoir_is_empty` | `Mp3BitReservoir` | `bool` | 空かどうかを返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_is_empty) |
| `mp3bitreservoir_as_slice` | `Mp3BitReservoir` | `&[u8]` | 蓄積済みバイト列スライスを返す | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_as_slice) |
| `mp3bitreservoir_push_main_data` | `Mp3BitReservoir` | `()` | メインデータを追記（容量超過時は古い先頭を破棄） | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_push_main_data) |
| `mp3bitreservoir_prepare_frame` | `Mp3BitReservoir` | `Option<(&[u8], usize)>` | 追記と `main_data_begin` 遡り開始位置の取得 | [例](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_prepare_frame) |

## `Mp3BitReader` メソッド詳細

### mp3bitreader_new

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_new)

```rust
pub const fn new(data: &'a [u8]) -> Self
```

先頭ビット位置 `0` の MSB-first リーダを生成します。

### mp3bitreader_bit_pos

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_bit_pos)

```rust
pub const fn bit_pos(&self) -> usize
```

現在のビット位置を返します。

### mp3bitreader_total_bits

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_total_bits)

```rust
pub const fn total_bits(&self) -> usize
```

`self.data.len().saturating_mul(8)` を返します。

### mp3bitreader_remaining_bits

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_remaining_bits)

```rust
pub const fn remaining_bits(&self) -> usize
```

`self.total_bits().saturating_sub(self.bit_pos)` を返します。

### mp3bitreader_remaining_bits_to

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_remaining_bits_to)

```rust
pub const fn remaining_bits_to(&self, end_bit: usize) -> usize
```

`end_bit.saturating_sub(self.bit_pos)` を返します。

### mp3bitreader_seek_bit

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_seek_bit)

```rust
pub fn seek_bit(&mut self, pos: usize)
```

ビット位置を `pos.min(self.total_bits())` へ移動します。

### mp3bitreader_advance_bits

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_advance_bits)

```rust
pub fn advance_bits(&mut self, count: usize)
```

ビット位置をバッファ総ビット長上限で前進させます。

### mp3bitreader_read_bit

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bit)

```rust
pub fn read_bit(&mut self) -> Option<u32>
```

1 ビット（`0` または `1`）を読み取り、ビット位置を 1 進めます。終端到達時は `None` を返します。

### mp3bitreader_read_bits

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bits)

```rust
pub fn read_bits(&mut self, count: usize) -> Option<u32>
```

`0..=32` ビットを MSB-first で読み取ります。`count == 0` は `Some(0)`、`count > 32` または残量不足時は `None` を返します。

### mp3bitreader_peek_bits_zero_padded

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_peek_bits_zero_padded)

```rust
pub fn peek_bits_zero_padded(&self, count: usize, end_bit: usize) -> u32
```

`end_bit`（およびバッファ終端）を超える部分を LSB 側ゼロ埋めして先読みします。ビット位置は進みません。`count == 0` または `count > 32` の場合は `0` を返します。

### mp3bitreader_read_bits_clamped

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreader_read_bits_clamped)

```rust
pub fn read_bits_clamped(&mut self, count: usize, end_bit: usize) -> u32
```

`end_bit` 境界でクランプしつつ不足分を LSB 側ゼロ埋めして読み取り、実際に読めたビット数だけ位置を進めます。

## `Mp3BitReservoir` メソッド詳細

### mp3bitreservoir_new

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_new)

```rust
pub const fn new() -> Self
```

空の固定容量ビットリザーバ（容量 `MP3_BIT_RESERVOIR_BYTES`）を生成します。

### mp3bitreservoir_clear

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_clear)

```rust
pub fn clear(&mut self)
```

有効長を `0` にして空状態へ戻します。

### mp3bitreservoir_len

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_len)

```rust
pub const fn len(&self) -> usize
```

現在の蓄積バイト数を返します。

### mp3bitreservoir_is_empty

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_is_empty)

```rust
pub const fn is_empty(&self) -> bool
```

`self.len == 0` を返します。

### mp3bitreservoir_as_slice

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_as_slice)

```rust
pub fn as_slice(&self) -> &[u8]
```

蓄積済みのバイト列スライスを返します。

### mp3bitreservoir_push_main_data

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_push_main_data)

```rust
pub fn push_main_data(&mut self, main_data: &[u8])
```

メインデータを追記します。容量超過時は古い先頭バイトをシフト破棄して最新バイト列を保持します。シーク時の事前充填に使用します。

### mp3bitreservoir_prepare_frame

[コード例を見る](../../examples/codec_mp3/Mp3BitIo.md#mp3bitreservoir_prepare_frame)

```rust
pub fn prepare_frame(
    &mut self,
    main_data_begin: usize,
    main_data: &[u8],
) -> Option<(&[u8], usize)>
```

現フレームのメインデータを追記し、`main_data_begin` バイト遡った開始バイト位置とリザーバ全体のスライスを返します。蓄積不足または先頭破棄で遡れない場合（ストリーム途中開始等）は蓄積のみ更新して `None` を返します。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3BitIo.md)
- [Mp3HuffmanAndRequant](./Mp3HuffmanAndRequant.md)
- [Mp3Decoder](./Mp3Decoder.md)
