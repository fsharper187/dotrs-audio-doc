[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisBitIo ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisBitIo.md)

# VorbisBitIo

Xiph.Org Vorbis I 仕様準拠の LSB-first ビットリーダ（`VorbisBitReader`）・ビットライター（`VorbisBitWriter`）および §9.2 数値ヘルパー関数群（計 7 シンボル）です。

- **収録公開シンボル（7 件）**: `VorbisBitReader`, `VorbisBitWriter`, `vorbis_float32_pack`, `vorbis_float32_unpack`, `vorbis_ilog`, `vorbis_ilog_u32`, `lookup1_values`
- **公開パス**: `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug)]
pub struct VorbisBitReader<'a> { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug, Default)]
pub struct VorbisBitWriter { /* 内部フィールド非公開 */ }
```

## 公開 API 一覧

| 名前 | 所属 | 戻り値型 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `VorbisBitReader` | `Self` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_new) |
| `total_bits` | `VorbisBitReader` | `usize` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_total_bits) |
| `bits_read` | `VorbisBitReader` | `usize` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_bits_read) |
| `remaining_bits` | `VorbisBitReader` | `usize` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_remaining_bits) |
| `is_eof` | `VorbisBitReader` | `bool` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_is_eof) |
| `read_bit` | `VorbisBitReader` | `Option<u8>` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bit) |
| `read_bool` | `VorbisBitReader` | `Option<bool>` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bool) |
| `read_bits` | `VorbisBitReader` | `Option<u32>` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bits) |
| `read_bits_u64` | `VorbisBitReader` | `Option<u64>` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bits_u64) |
| `remaining_bytes` | `VorbisBitReader` | `usize` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_remaining_bytes) |
| `new` | `VorbisBitWriter` | `Self` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_new) |
| `with_capacity` | `VorbisBitWriter` | `Self` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_with_capacity) |
| `clear` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_clear) |
| `bits_written` | `VorbisBitWriter` | `usize` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_bits_written) |
| `byte_len` | `VorbisBitWriter` | `usize` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_byte_len) |
| `write_bit` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bit) |
| `write_bool` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bool) |
| `write_bits` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bits) |
| `write_bits_u64` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bits_u64) |
| `write_huffman_msb` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_huffman_msb) |
| `finish_into` | `VorbisBitWriter` | `()` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_finish_into) |
| `into_bytes` | `VorbisBitWriter` | `Vec<u8>` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_into_bytes) |
| `vorbis_float32_pack` | 自由関数 | `u32` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_float32_pack) |
| `vorbis_float32_unpack` | 自由関数 | `f32` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_float32_unpack) |
| `vorbis_ilog` | 自由関数 | `u8` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_ilog) |
| `vorbis_ilog_u32` | 自由関数 | `u8` | [例](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_ilog_u32) |
| `lookup1_values` | 自由関数 | `u32` | [例](../../examples/codec_vorbis/VorbisBitIo.md#lookup1_values) |

## API 詳細

### vorbisbitreader_new

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_new)

```rust
pub const fn new(data: &'a [u8]) -> Self
```

バイトスライス先頭を指す `VorbisBitReader` を構築します。

### vorbisbitreader_total_bits

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_total_bits)

```rust
pub const fn total_bits(&self) -> usize
```

入力バイト列の総ビット数（`data.len().saturating_mul(8)`）を返します。

### vorbisbitreader_bits_read

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_bits_read)

```rust
pub const fn bits_read(&self) -> usize
```

すでに消費したビット数を返します。

### vorbisbitreader_remaining_bits

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_remaining_bits)

```rust
pub const fn remaining_bits(&self) -> usize
```

残余の未読ビット数を返します。

### vorbisbitreader_is_eof

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_is_eof)

```rust
pub const fn is_eof(&self) -> bool
```

入力スライスの終端に到達している場合に `true` を返します。

### vorbisbitreader_read_bit

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bit)

```rust
pub fn read_bit(&mut self) -> Option<u8>
```

1 ビット（`0` または `1`）を LSB-first で読み取ります。終端時は `None` を返します。

### vorbisbitreader_read_bool

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bool)

```rust
pub fn read_bool(&mut self) -> Option<bool>
```

1 ビットを真偽値として読み取ります。終端時は `None` を返します。

### vorbisbitreader_read_bits

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bits)

```rust
pub fn read_bits(&mut self, count: u8) -> Option<u32>
```

最大 32 ビットを LSB-first で読み取ります。`count == 0` は終端時でも `Some(0)`、`count > 32` は `None` を返します。

### vorbisbitreader_read_bits_u64

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_read_bits_u64)

```rust
pub fn read_bits_u64(&mut self, count: u8) -> Option<u64>
```

最大 64 ビットを LSB-first で読み取ります。`count == 0` は終端時でも `Some(0)`、`count > 64` は `None` を返します。残余ビット数が不足している場合はリーダを終端へ進めて `None` を返します。

### vorbisbitreader_remaining_bytes

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitreader_remaining_bytes)

```rust
pub fn remaining_bytes(&self) -> usize
```

現在バイトを含む残余バイト数（`data.len().saturating_sub(byte_pos)`）を返します。

### vorbisbitwriter_new

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_new)

```rust
pub const fn new() -> Self
```

空の `VorbisBitWriter` を構築します。

### vorbisbitwriter_with_capacity

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_with_capacity)

```rust
pub fn with_capacity(byte_cap: usize) -> Self
```

指定バイト容量を事前予約した `VorbisBitWriter` を構築します。

### vorbisbitwriter_clear

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_clear)

```rust
pub fn clear(&mut self)
```

内部バイトバッファおよびビット位置を初期化し、容量を保ったまま再利用します。

### vorbisbitwriter_bits_written

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_bits_written)

```rust
pub const fn bits_written(&self) -> usize
```

これまでに書き込んだ総ビット数を返します。

### vorbisbitwriter_byte_len

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_byte_len)

```rust
pub const fn byte_len(&self) -> usize
```

未確定末尾バイトを 0 パディングした際の総バイト長を返します。

### vorbisbitwriter_write_bit

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bit)

```rust
pub fn write_bit(&mut self, bit: u8)
```

`bit & 1` の 1 ビットを LSB-first で書き込みます。

### vorbisbitwriter_write_bool

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bool)

```rust
pub fn write_bool(&mut self, flag: bool)
```

真偽値を 1 ビットとして書き込みます。

### vorbisbitwriter_write_bits

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bits)

```rust
pub fn write_bits(&mut self, val: u32, count: u8)
```

最大 32 ビットを LSB-first で書き込みます。`count == 0` は無処理、`count > 32` は 32 にクランプされます。

### vorbisbitwriter_write_bits_u64

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_bits_u64)

```rust
pub fn write_bits_u64(&mut self, val: u64, count: u8)
```

最大 64 ビットを LSB-first で書き込みます。`count > 64` は 64 にクランプされます。

### vorbisbitwriter_write_huffman_msb

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_write_huffman_msb)

```rust
pub fn write_huffman_msb(&mut self, code_msb: u32, len: u8)
```

MSB-first カノニカルハフマン符号語を先頭ビットから LSB-first パケットへビット反転して書き込みます。

### vorbisbitwriter_finish_into

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_finish_into)

```rust
pub fn finish_into(&mut self, out: &mut Vec<u8>)
```

`out` をクリアして確定バイト列（未確定末尾ビットは 0 パディング）を書き込み、自身を `clear()` します。

### vorbisbitwriter_into_bytes

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbisbitwriter_into_bytes)

```rust
pub fn into_bytes(self) -> Vec<u8>
```

未確定末尾ビットを 0 パディングして最終バイト列を取り出します。

### vorbis_float32_pack

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_float32_pack)

```rust
pub const fn vorbis_float32_pack(val: f32) -> u32
```

Vorbis I 仕様 §9.2.2 の独自 32-bit 浮動小数点形式（符号 1・指数 10 バイアス 788・仮数 21）へ純粋整数演算で変換します。`NaN`・`Inf`・ゼロは `0` へ正規化し、最近接偶数丸めを行います。

### vorbis_float32_unpack

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_float32_unpack)

```rust
pub const fn vorbis_float32_unpack(x: u32) -> f32
```

Vorbis I 仕様 §9.2.2 の `float32_unpack(x)` を `dotrs::System::MathF::scale_b` により算出します。21-bit 仮数が IEEE-754 `f32` に誤差ゼロで収まるため、全 3 環境で 0 ULP 完全一致を保証します。

### vorbis_ilog

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_ilog)

```rust
pub const fn vorbis_ilog(x: i64) -> u8
```

Vorbis I 仕様 §9.2.1 の `ilog(x)` です。`x <= 0` のときは `0`、それ以外は最上位セットビットの 1-based 位置を返します。

### vorbis_ilog_u32

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#vorbis_ilog_u32)

```rust
pub const fn vorbis_ilog_u32(x: u32) -> u8
```

Vorbis I 仕様 §9.2.1 の非負 `u32` 版 `ilog(x)` です。`x == 0` のときは `0` を返します。

### lookup1_values

[コード例を見る](../../examples/codec_vorbis/VorbisBitIo.md#lookup1_values)

```rust
pub const fn lookup1_values(entries: u32, dimensions: u16) -> u32
```

Vorbis I 仕様 §9.2.3 の `lookup1_values(entries, dimensions)` です。厳密整数二分探索により `r^dimensions <= entries` を満たす最大の非負整数 `r` を算出します。
