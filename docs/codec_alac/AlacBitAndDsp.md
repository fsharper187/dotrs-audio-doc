[仕様トップ](../index.md) > [codec_alac](./index.md) > AlacBitAndDsp ｜ [この型のコード例一覧へ](../../examples/codec_alac/AlacBitAndDsp.md)

# `AlacBitAndDsp`

ALAC の共通定数 9 件、MSB-first ビットリーダー・ライター（`AlacBitReader` / `AlacBitWriter`）、設定検証・符号拡張・ステレオ相関変換・Shifted LSB 分離/再結合・標準チャンネル対応表の自由関数 7 件をまとめた基盤リファレンスです。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **収録公開シンボル数**: **18 件**（定数 9 + 構造体 2 + 自由関数 7）
- **定義元**: `crates/dotrs-audio-codec/src/alac/{bitstream,cookie,dp,matrix,types}.rs`
- **安全設計**: `AlacBitReader` / `AlacBitWriter` は直接添字アクセスを行わず `.get()` / 境界検査で動作します。`validate_alac_config` は `CodecQuota` を用いてチャンネル数・フレーム長・サンプルレート・デコードバッファ確保量を事前検証します。

## 公開定数（9 件・`alac/types.rs`）

| 定数名 | 宣言 | 説明 |
| :--- | :--- | :--- |
| `ALAC_SPECIFIC_CONFIG_BYTES` | `pub const ALAC_SPECIFIC_CONFIG_BYTES: usize = 24;` | `ALACSpecificConfig` 固定長バイトサイズ（Big-Endian） |
| `ALAC_CHANNEL_LAYOUT_INFO_BYTES` | `pub const ALAC_CHANNEL_LAYOUT_INFO_BYTES: usize = 24;` | `ALACChannelLayoutInfo`（`chan` チャンク）固定長バイトサイズ（Big-Endian） |
| `ALAC_DEFAULT_FRAME_LENGTH` | `pub const ALAC_DEFAULT_FRAME_LENGTH: u32 = 4_096;` | ALAC 既定フレーム長（1 パケットあたりの基準フレーム数） |
| `ALAC_MAX_FRAME_LENGTH` | `pub const ALAC_MAX_FRAME_LENGTH: u32 = 65_536;` | ALAC 最大許容フレーム長 |
| `ALAC_MAX_CHANNELS` | `pub const ALAC_MAX_CHANNELS: u8 = 8;` | ALAC 最大チャンネル数 |
| `ALAC_DEFAULT_PB` | `pub const ALAC_DEFAULT_PB: u8 = 40;` | ALAC 既定 Adaptive Golomb-Rice パラメータ `pb` |
| `ALAC_DEFAULT_MB` | `pub const ALAC_DEFAULT_MB: u8 = 10;` | ALAC 既定 Adaptive Golomb-Rice パラメータ `mb` |
| `ALAC_DEFAULT_KB` | `pub const ALAC_DEFAULT_KB: u8 = 14;` | ALAC 既定 Adaptive Golomb-Rice パラメータ `kb` |
| `ALAC_DEFAULT_MAX_RUN` | `pub const ALAC_DEFAULT_MAX_RUN: u16 = 255;` | ALAC 既定ゼロラン上限 `max_run` |

## 定義 / シグネチャ

### `AlacBitReader<'a>`

```rust
pub struct AlacBitReader<'a> { /* 内部フィールド非公開 */ }
```

- 定義元: `crates/dotrs-audio-codec/src/alac/bitstream.rs`
- 導出トレイト: なし

### `AlacBitWriter`

```rust
pub struct AlacBitWriter { /* 内部フィールド非公開 */ }
```

- 定義元: `crates/dotrs-audio-codec/src/alac/bitstream.rs`
- トレイト実装: `Default`（`AlacBitWriter::new()` を返します）

## メソッド・関数一覧

### `AlacBitReader<'a>` メソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | バイトスライスからリーダーを構築（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#alacbitreader_new) |
| `remaining_bits` | `usize` | 残りの未読ビット数を返却（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#remaining_bits) |
| `bit_position` | `usize` | 現在のビット位置を返却（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#bit_position) |
| `read_bit` | `CodecResult<u32>` | 1 ビットを読み取り | [例](../../examples/codec_alac/AlacBitAndDsp.md#read_bit) |
| `read_bits` | `CodecResult<u32>` | `0..=32` ビット幅の無符号整数を MSB-first で読み取り | [例](../../examples/codec_alac/AlacBitAndDsp.md#read_bits) |
| `read_signed_bits` | `CodecResult<i32>` | `1..=32` ビット幅の 2 の補数符号付き整数を読み取り | [例](../../examples/codec_alac/AlacBitAndDsp.md#read_signed_bits) |
| `align_to_byte` | `CodecResult<()>` | 次のバイト境界へ位置揃え | [例](../../examples/codec_alac/AlacBitAndDsp.md#align_to_byte) |
| `skip_bytes` | `CodecResult<()>` | 指定バイト数だけスキップ | [例](../../examples/codec_alac/AlacBitAndDsp.md#skip_bytes) |
| `read_unary_ones` | `CodecResult<(u32, bool)>` | 連続 `1` ビット数を上限付きで計数 | [例](../../examples/codec_alac/AlacBitAndDsp.md#read_unary_ones) |

### `AlacBitWriter` メソッド

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 空のライターを構築（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#alacbitwriter_new) |
| `with_capacity` | `Self` | 容量ヒント付きでライターを構築 | [例](../../examples/codec_alac/AlacBitAndDsp.md#with_capacity) |
| `clear` | `()` | 確保メモリを再利用して内容を初期化 | [例](../../examples/codec_alac/AlacBitAndDsp.md#clear) |
| `bit_len` | `usize` | 書き込み済み総ビット数を返却（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#bit_len) |
| `byte_len_aligned` | `usize` | バイト境界揃え後のバイト長を返却（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#byte_len_aligned) |
| `write_bits` | `()` | `0..=32` ビットを MSB-first で書き込み | [例](../../examples/codec_alac/AlacBitAndDsp.md#write_bits) |
| `write_bit` | `()` | 1 ビット（`bit & 1`）を書き込み | [例](../../examples/codec_alac/AlacBitAndDsp.md#write_bit) |
| `write_signed_bits` | `()` | `1..=32` ビット幅の符号付き 2 の補数値を書き込み | [例](../../examples/codec_alac/AlacBitAndDsp.md#write_signed_bits) |
| `align_to_byte_zero` | `()` | 端数ビットをゼロパディングしてバイト境界へ揃え | [例](../../examples/codec_alac/AlacBitAndDsp.md#align_to_byte_zero) |
| `into_bytes` | `Vec<u8>` | バイト境界揃え後に所有バイト列を返却 | [例](../../examples/codec_alac/AlacBitAndDsp.md#into_bytes) |
| `finish_slice` | `&[u8]` | バイト境界揃え後の参照スライスを返却 | [例](../../examples/codec_alac/AlacBitAndDsp.md#finish_slice) |

### 自由関数（7 件）

| 関数名 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `validate_alac_config` | `CodecResult<()>` | `AlacConfig` の妥当性とクォータ上限を検証 | [例](../../examples/codec_alac/AlacBitAndDsp.md#validate_alac_config) |
| `sign_extend` | `i32` | 符号付き `bits` ビット幅へ符号拡張（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#sign_extend) |
| `mix_stereo_pair` | `(i32, i32)` | ステレオ相関除去（エンコード側） | [例](../../examples/codec_alac/AlacBitAndDsp.md#mix_stereo_pair) |
| `unmix_stereo_pair` | `(i32, i32)` | ステレオ相関復元（デコード側） | [例](../../examples/codec_alac/AlacBitAndDsp.md#unmix_stereo_pair) |
| `split_shifted_lsb` | `()` | サンプル列を上位ビットと下位 shifted LSB に分離 | [例](../../examples/codec_alac/AlacBitAndDsp.md#split_shifted_lsb) |
| `combine_shifted_lsb` | `i32` | 上位ビットと下位 shifted LSB を再結合（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#combine_shifted_lsb) |
| `standard_slot_to_pcm` | `&'static [usize]` | 標準チャンネル数 `1..=8` のスロット → PCM 対応表（`const fn`） | [例](../../examples/codec_alac/AlacBitAndDsp.md#standard_slot_to_pcm) |

## メソッド・関数詳細

### alacbitreader_new

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#alacbitreader_new)

```rust
pub const fn new(data: &'a [u8]) -> Self
```

バイトスライス `data` から `AlacBitReader` を構築します。初期位置は `0`、総ビット数は `data.len().saturating_mul(8)` です。

### remaining_bits

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#remaining_bits)

```rust
pub const fn remaining_bits(&self) -> usize
```

残りの未読ビット数（`total_bits.saturating_sub(bit_pos)`）を返します。

### bit_position

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#bit_position)

```rust
pub const fn bit_position(&self) -> usize
```

先頭からの現在の読み取りビット位置を返します。

### read_bit

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#read_bit)

```rust
pub fn read_bit(&mut self) -> CodecResult<u32>
```

1 ビットを MSB-first で読み取り `0` または `1` を返します。終端超過時は `CodecErrorKind::UnexpectedEof` を返します。

### read_bits

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#read_bits)

```rust
pub fn read_bits(&mut self, bits: u32) -> CodecResult<u32>
```

指定ビット幅 `0..=32` の無符号整数を MSB-first で読み取ります。`bits == 0` では位置を進めず `Ok(0)` を返します。`bits > 32` は `InvalidParameter`、残ビット不足は `UnexpectedEof` を返します。

### read_signed_bits

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#read_signed_bits)

```rust
pub fn read_signed_bits(&mut self, bits: u32) -> CodecResult<i32>
```

指定ビット幅 `1..=32` の 2 の補数符号付き整数を MSB-first で読み取ります。`bits == 0` または `bits >= 32` の場合は読み取った生 `u32` をそのまま `i32` へキャストして返します。

### align_to_byte

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#align_to_byte)

```rust
pub fn align_to_byte(&mut self) -> CodecResult<()>
```

次のバイト境界へ読み取り位置を揃えます。既にバイト境界上にある場合は位置を移動しません。残りビット不足時は `UnexpectedEof` を返します。

### skip_bytes

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#skip_bytes)

```rust
pub fn skip_bytes(&mut self, count: usize) -> CodecResult<()>
```

指定バイト数 `count`（`count * 8` ビット）だけスキップします。桁あふれ時は `ArithmeticOverflow`、境界超過時は `UnexpectedEof` を返します。

### read_unary_ones

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#read_unary_ones)

```rust
pub fn read_unary_ones(&mut self, max_count: u32) -> CodecResult<(u32, bool)>
```

現在位置から連続する `1` ビット個数を `max_count` 上限で計数し、`(count, hit_zero)` を返します。`0` ビットに到達して停止した場合は `hit_zero = true`、`max_count` 上限に達して停止した場合は `hit_zero = false` です。

### alacbitwriter_new

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#alacbitwriter_new)

```rust
pub const fn new() -> Self
```

空の `AlacBitWriter` を構築します。`Default::default()` と等価です。

### with_capacity

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#with_capacity)

```rust
pub fn with_capacity(bytes: usize) -> Self
```

指定バイト容量ヒントで `Vec<u8>` を事前確保した `AlacBitWriter` を構築します。

### clear

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#clear)

```rust
pub fn clear(&mut self)
```

確保済みヒープメモリを再利用しつつ、出力バッファとビットキャッシュを空の状態へ初期化します。

### bit_len

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#bit_len)

```rust
pub const fn bit_len(&self) -> usize
```

現時点で書き込まれている総ビット数を返します。

### byte_len_aligned

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#byte_len_aligned)

```rust
pub const fn byte_len_aligned(&self) -> usize
```

端数ビットをゼロパディングしてバイト境界へ揃えた後のバイト長（`bit_len().div_ceil(8)`）を返します。

### write_bits

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#write_bits)

```rust
pub fn write_bits(&mut self, value: u32, bits: u32)
```

`value` の下位 `bits`（`0..=32`）ビットを MSB-first で書き込みます。`bits == 0` では何もしません。

### write_bit

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#write_bit)

```rust
pub fn write_bit(&mut self, bit: u32)
```

1 ビット（`bit & 1`）を書き込みます。

### write_signed_bits

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#write_signed_bits)

```rust
pub fn write_signed_bits(&mut self, value: i32, bits: u32)
```

`bits`（`1..=32`）ビット幅の符号付き 2 の補数値として書き込みます。

### align_to_byte_zero

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#align_to_byte_zero)

```rust
pub fn align_to_byte_zero(&mut self)
```

1 バイト未満の端数ビットがある場合、下位をゼロで埋めてバイト境界へ揃えます。

### into_bytes

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#into_bytes)

```rust
pub fn into_bytes(mut self) -> Vec<u8>
```

バイト境界へゼロパディングして揃えた後、出力バイト列 `Vec<u8>` を消費して返します。

### finish_slice

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#finish_slice)

```rust
pub fn finish_slice(&mut self) -> &[u8]
```

バイト境界へゼロパディングして揃えた後、内部出力バッファの不変スライスを返します。

### validate_alac_config

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#validate_alac_config)

```rust
pub fn validate_alac_config(config: &AlacConfig, quota: &CodecQuota) -> CodecResult<()>
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/cookie.rs`
- **検証項目**:
  1. `config.compatible_version == 0`（違反時 `UnsupportedEncoding`）
  2. `config.bit_depth` が `16 | 20 | 24 | 32`（違反時 `InvalidBitsPerSample`）
  3. `config.kb <= 31`（違反時 `InvalidParameter`）
  4. `config.num_channels` が `1..=8` かつ `quota.validate_channels` 通過（違反時 `InvalidChannelCount` 等）
  5. `config.frame_length` が `1..=65536` かつ `quota.validate_frames` 通過（違反時 `InvalidParameter` 等）
  6. `quota.validate_sample_rate(config.sample_rate)` 通過
  7. `frame_length * num_channels * 4` バイトが `quota.validate_decode_alloc_bytes` 通過（桁あふれ時 `ArithmeticOverflow`）

### sign_extend

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#sign_extend)

```rust
pub const fn sign_extend(val: i32, bits: u32) -> i32
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/dp.rs`
- **概要**: `val` の下位 `bits` ビットを符号付き `bits` ビット整数として 32-bit `i32` へ符号拡張します。`bits == 0` または `bits >= 32` の場合は `val` をそのまま返します。

### mix_stereo_pair

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#mix_stereo_pair)

```rust
pub fn mix_stereo_pair(l: i32, r: i32, mix_bits: u8, mix_res: i8) -> (i32, i32)
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/matrix.rs`
- **概要**: ステレオ相関除去（エンコード側）を実行し、`(l, r)` から `(u, v)` を算出します。`mix_res == 0` の場合は無変換で `(l, r)` を返します。計算式は `v = l.wrapping_sub(r)`、`u = r.wrapping_add(((i64::from(mix_res).wrapping_mul(i64::from(v))) >> mix_bits) as i32)` です。

### unmix_stereo_pair

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#unmix_stereo_pair)

```rust
pub fn unmix_stereo_pair(u: i32, v: i32, mix_bits: u8, mix_res: i8) -> (i32, i32)
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/matrix.rs`
- **概要**: ステレオ相関復元（デコード側）を実行し、`(u, v)` から `(l, r)` を完全可逆で復元します。`mix_res == 0` の場合は無変換で `(u, v)` を返します。

### split_shifted_lsb

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#split_shifted_lsb)

```rust
pub fn split_shifted_lsb(
    samples: &[i32],
    bytes_shifted: u8,
    upper: &mut [i32],
    lower: &mut [u16],
)
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/matrix.rs`
- **概要**: 符号付きサンプル列を上位ビット（`upper`）と下位 `bytes_shifted * 8` ビットの shifted LSB（`lower`）に分離します。`bytes_shifted == 0` の場合は `upper` へそのままコピーし、`lower` には書き込みません。

### combine_shifted_lsb

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#combine_shifted_lsb)

```rust
pub const fn combine_shifted_lsb(upper: i32, lower: u16, bytes_shifted: u8) -> i32
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/matrix.rs`
- **概要**: 分離された上位ビット `upper` と下位 shifted LSB `lower` を誤差ゼロで再結合します。`bytes_shifted == 0` の場合は `upper` をそのまま返します。

### standard_slot_to_pcm

[コード例を見る](../../examples/codec_alac/AlacBitAndDsp.md#standard_slot_to_pcm)

```rust
pub const fn standard_slot_to_pcm(channels: u8) -> &'static [usize]
```

- **定義元**: `crates/dotrs-audio-codec/src/alac/types.rs`
- **概要**: 標準チャンネル数 `1..=8` に対する「エレメントスロット → PCM チャンネル番号」対応表を返します。範囲外（`0` または `9` 以上）は空スライス `&[]` を返します。

| `channels` | 対応表（スロット → PCM） |
| :---: | :--- |
| 1 | `&[0]` |
| 2 | `&[0, 1]` |
| 3 | `&[2, 0, 1]` |
| 4 | `&[2, 0, 1, 3]` |
| 5 | `&[2, 0, 1, 3, 4]` |
| 6 | `&[2, 0, 1, 4, 5, 3]` |
| 7 | `&[2, 0, 1, 4, 5, 6, 3]` |
| 8 | `&[2, 6, 7, 0, 1, 4, 5, 3]` |

## 関連リンク

- [AlacPacketDecoder](./AlacPacketDecoder.md)
- [AlacPacketEncoder](./AlacPacketEncoder.md)
- [AlacConfig](./types/AlacConfig.md)
- [AlacChannelTypes](./types/AlacChannelTypes.md)
- [codec ドメイン](../codec/index.md)
