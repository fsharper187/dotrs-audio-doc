[仕様トップ](../index.md) > [codec_flac](./index.md) > FlacMd5AndCrc ｜ [この型のコード例一覧へ](../../examples/codec_flac/FlacMd5AndCrc.md)

# FlacMd5AndCrc

RFC 1321 ストリーミング MD5 検証器 `FlacMd5` と、RFC 9639 FLAC フレームヘッダ用 CRC-8 / フレームフッタ用 CRC-16 の算出関数群（計 5 シンボル）を提供します。

* **所属クレート / モジュール：** `dotrs_audio_codec`（定義：`dotrs_audio_codec::flac::crc_md5`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> 内部の非公開テーブルは、CRC-8 が生成多項式 `0x07`（MSB-first、256 要素テーブル）、CRC-16 が生成多項式 `0x8005`（MSB-first、256 要素テーブル）でコンパイル時に生成されています。

---

## `FlacMd5` 型定義・実装トレイト

```rust
#[derive(Clone, Debug)]
pub struct FlacMd5 { /* 内部フィールド非公開 */ }
```

| トレイト | 備考 |
| :--- | :--- |
| `Default` | `FlacMd5::new()` を返します |
| `Clone` | 内部状態を複製します |
| `Debug` | デバッグ整形出力 |

---

## API 一覧

| API | 種別 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `FlacMd5` 関連関数 | 初期状態の MD5 検証器を構築（`const fn`） | [例](../../examples/codec_flac/FlacMd5AndCrc.md#new) |
| `reset` | `FlacMd5` メソッド | 内部状態を初期状態へ戻す | [例](../../examples/codec_flac/FlacMd5AndCrc.md#reset) |
| `update` | `FlacMd5` メソッド | 任意バイト列を MD5 計算へ投入 | [例](../../examples/codec_flac/FlacMd5AndCrc.md#update) |
| `update_samples_i32` | `FlacMd5` メソッド | RFC 9639 §8.2 規則で符号付きサンプル列を投入 | [例](../../examples/codec_flac/FlacMd5AndCrc.md#update_samples_i32) |
| `finalize` | `FlacMd5` メソッド | 非破壊で 16 バイト MD5 ダイジェストを返却 | [例](../../examples/codec_flac/FlacMd5AndCrc.md#finalize) |
| `hash` | `FlacMd5` 関連関数 | バイト列全体の MD5 を一括算出 | [例](../../examples/codec_flac/FlacMd5AndCrc.md#hash) |
| `flac_crc8_byte` | 自由関数 | 現在の CRC-8 値へ 1 バイト投入（`#[inline]`） | [例](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc8_byte) |
| `flac_crc8` | 自由関数 | バイト列全体の FLAC CRC-8 値を算出 | [例](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc8) |
| `flac_crc16_byte` | 自由関数 | 現在の CRC-16 値へ 1 バイト投入（`#[inline]`） | [例](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc16_byte) |
| `flac_crc16` | 自由関数 | バイト列全体の FLAC CRC-16 値を算出 | [例](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc16) |

---

## `FlacMd5` メソッド詳細

### new

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#new)

```rust
pub const fn new() -> Self
```

RFC 1321 の初期状態定数で初期化された MD5 検証器を構築します。`const` コンテキストでも呼び出せます。

### reset

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#reset)

```rust
pub fn reset(&mut self)
```

内部のハッシュ状態・総バイト数・作業ブロックバッファを初期状態へリセットし、インスタンスを再利用できるようにします。

### update

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#update)

```rust
pub fn update(&mut self, mut data: &[u8])
```

任意のバイト列 `data` をストリーミングで投入します。64 バイトブロック単位で圧縮処理を行い、端数は内部バッファへ保持します。

### update_samples_i32

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#update_samples_i32)

```rust
pub fn update_samples_i32(&mut self, samples: &[i32], bits_per_sample: u8)
```

RFC 9639 §8.2 の規則に従い、インターリーブ済み符号付きサンプル列を MD5 計算へ投入します。

* 左シフトは行わず、`bits_per_sample.div_ceil(8)` バイト幅（1 / 2 / 3 / 4 バイト）の符号拡張済み Little-Endian 2 の補数表現として直列化します。
* 内部では 512 バイトのスタックバッファを使用してバッチ投入します。`samples` が空の場合は何も行いません。

### finalize

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#finalize)

```rust
pub fn finalize(&self) -> [u8; 16]
```

内部状態をクローンしてパディングとビット長付加を実行するため **非破壊** です。呼び出し後もそのまま `update` を継続できます。

### hash

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#hash)

```rust
pub fn hash(data: &[u8]) -> [u8; 16]
```

バイト列 `data` 全体の 16 バイト MD5 ダイジェストをワンショットで算出します。

---

## CRC 自由関数詳細

### flac_crc8_byte

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc8_byte)

```rust
#[inline]
pub fn flac_crc8_byte(crc: u8, byte: u8) -> u8
```

現在の CRC-8 値 `crc` へ 1 バイト `byte` を投入した新しい CRC-8 値を返します（RFC 9639 §9.1.8、生成多項式 `0x07`）。

### flac_crc8

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc8)

```rust
pub fn flac_crc8(bytes: &[u8]) -> u8
```

初期値 `0` から `bytes` 全体の FLAC CRC-8 値を算出します。

### flac_crc16_byte

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc16_byte)

```rust
#[inline]
pub fn flac_crc16_byte(crc: u16, byte: u8) -> u16
```

現在の CRC-16 値 `crc` へ 1 バイト `byte` を投入した新しい CRC-16 値を返します（RFC 9639 §9.3、生成多項式 `0x8005`）。

### flac_crc16

[コード例を見る](../../examples/codec_flac/FlacMd5AndCrc.md#flac_crc16)

```rust
pub fn flac_crc16(bytes: &[u8]) -> u16
```

初期値 `0` から `bytes` 全体の FLAC CRC-16 値を算出します。
