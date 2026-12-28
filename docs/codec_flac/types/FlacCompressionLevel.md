[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacCompressionLevel ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacCompressionLevel.md)

# FlacCompressionLevel

FLAC エンコーダの圧縮レベル（`0` 最速〜`8` 高圧縮 Subset 準拠）を表す列挙型です。

* **所属クレート / モジュール：** `dotrs_audio_codec::FlacCompressionLevel`（定義：`dotrs_audio_codec::flac::options::FlacCompressionLevel`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・実装トレイト

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum FlacCompressionLevel {
    Level0,
    Level1,
    Level2,
    Level3,
    Level4,
    #[default]
    Level5,
    Level6,
    Level7,
    Level8,
}
```

| トレイト | 備考 |
| :--- | :--- |
| `Default` | `FlacCompressionLevel::Level5` |
| `Clone`, `Copy` | 軽量値型 |
| `Debug` | デバッグ整形出力 |
| `Eq`, `PartialEq` | 値比較 |

---

## レベル別既定パラメータ表

| レベル | `as_u8` | `default_block_size` | `default_max_lpc_order` | `default_max_partition_order` | `default_stereo_mode` |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `Level0` | `0` | `1_152` | `0` | `3` | `FlacStereoMode::Independent` |
| `Level1` | `1` | `1_152` | `0` | `3` | `FlacStereoMode::Adaptive` |
| `Level2` | `2` | `1_152` | `0` | `3` | `FlacStereoMode::Adaptive` |
| `Level3` | `3` | `4_096` | `6` | `4` | `FlacStereoMode::Independent` |
| `Level4` | `4` | `4_096` | `8` | `4` | `FlacStereoMode::Adaptive` |
| `Level5`（既定） | `5` | `4_096` | `8` | `5` | `FlacStereoMode::Adaptive` |
| `Level6` | `6` | `4_096` | `8` | `6` | `FlacStereoMode::Adaptive` |
| `Level7` | `7` | `4_096` | `12` | `6` | `FlacStereoMode::Adaptive` |
| `Level8` | `8` | `4_096` | `12` | `6` | `FlacStereoMode::Adaptive` |

---

## メソッド一覧

| メソッド | 概要 | コード例 |
| :--- | :--- | :--- |
| `from_u8` | 数値 `0..=8` から変換（範囲外は `None`） | [例](../../../examples/codec_flac/types/FlacCompressionLevel.md#from_u8) |
| `as_u8` | 数値 `0..=8` を取得 | [例](../../../examples/codec_flac/types/FlacCompressionLevel.md#as_u8) |
| `default_block_size` | レベル既定のブロックサイズを取得 | [例](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_block_size) |
| `default_max_lpc_order` | レベル既定の最大 LPC 次数を取得 | [例](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_max_lpc_order) |
| `default_max_partition_order` | レベル既定の最大 Rice パーティション次数を取得 | [例](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_max_partition_order) |
| `default_stereo_mode` | レベル既定のステレオ相関除去モードを取得 | [例](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_stereo_mode) |

---

## メソッド詳細

### from_u8

[コード例を見る](../../../examples/codec_flac/types/FlacCompressionLevel.md#from_u8)

```rust
pub const fn from_u8(level: u8) -> Option<Self>
```

数値 `0..=8` を対応するバリアントへ変換します。`9` 以上では `None` を返します。

### as_u8

[コード例を見る](../../../examples/codec_flac/types/FlacCompressionLevel.md#as_u8)

```rust
pub const fn as_u8(self) -> u8
```

対応する数値（`0..=8`）を返します。

### default_block_size

[コード例を見る](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_block_size)

```rust
pub const fn default_block_size(self) -> u16
```

この圧縮レベル既定のブロックサイズ（`1_152` または `4_096`）を返します。

### default_max_lpc_order

[コード例を見る](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_max_lpc_order)

```rust
pub const fn default_max_lpc_order(self) -> u8
```

この圧縮レベル既定の最大 LPC 予測次数（`0` / `6` / `8` / `12`）を返します。

### default_max_partition_order

[コード例を見る](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_max_partition_order)

```rust
pub const fn default_max_partition_order(self) -> u8
```

この圧縮レベル既定の最大 Rice パーティション次数（`3` / `4` / `5` / `6`）を返します。

### default_stereo_mode

[コード例を見る](../../../examples/codec_flac/types/FlacCompressionLevel.md#default_stereo_mode)

```rust
pub const fn default_stereo_mode(self) -> FlacStereoMode
```

この圧縮レベル既定の [FlacStereoMode](./FlacStereoMode.md)（`Independent` または `Adaptive`）を返します。
