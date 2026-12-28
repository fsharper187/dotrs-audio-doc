[仕様トップ](../../index.md) > [core](../index.md) > SampleFormat ｜ [この型のコード例一覧へ](../../../examples/core/types/SampleFormat.md)

# SampleFormat

PCM サンプル 1 個あたりの数値表現形式を表す列挙体です。

- **定義元：** `dotrs-audio-core::format::SampleFormat`
- **再エクスポート：** `dotrs_audio::SampleFormat`
- **Feature 条件：** 常時有効（`no_std`・ヒープ確保不要）

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SampleFormat {
    F32,
    I16,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## バリアント一覧

| バリアント | 説明 | 1 サンプルあたりのバイト数 |
| :--- | :--- | ---: |
| `F32` | 32-bit IEEE 浮動小数点サンプル（通常範囲 `-1.0`〜`1.0`） | `4` |
| `I16` | 符号付き 16-bit 整数サンプル（`-32768`〜`32767`） | `2` |

---

## 公開メソッド一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `bytes_per_sample` | `usize` | 1 サンプルあたりのバイト数を返す（`const fn`） | [例](../../../examples/core/types/SampleFormat.md#bytes_per_sample) |

---

## メソッド詳細

### bytes_per_sample

[コード例を見る](../../../examples/core/types/SampleFormat.md#bytes_per_sample)

```rust
pub const fn bytes_per_sample(self) -> usize
```

サンプル形式に応じた 1 サンプルあたりのバイト数を返します。

- `SampleFormat::F32` → `4`
- `SampleFormat::I16` → `2`

---

## 関連項目

- [PcmFormat](../PcmFormat.md)
