[仕様トップ](../../index.md) > [codec_mp3](../index.md) > MpegVersion ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/MpegVersion.md)

# MpegVersion

MPEG オーディオのバージョン識別列挙型です。MPEG-1、MPEG-2（LSF）、および MPEG-2.5（LSF）を表します。

- **再公開パス：** `dotrs_audio_codec::MpegVersion` / `dotrs_audio::codec::MpegVersion`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/header.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 列挙型定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum MpegVersion {
    Mpeg1,
    Mpeg2,
    Mpeg2_5,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## メソッド一覧

| アンカー | シグネチャ | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `is_lsf` | `pub const fn is_lsf(self) -> bool` | MPEG-2 / 2.5 LSF 拡張かどうかを返す | [例](../../../examples/codec_mp3/types/MpegVersion.md#is_lsf) |
| `granules_per_frame` | `pub const fn granules_per_frame(self) -> usize` | 1 フレームあたりグラニュール数を返す | [例](../../../examples/codec_mp3/types/MpegVersion.md#granules_per_frame) |
| `samples_per_frame` | `pub const fn samples_per_frame(self) -> u32` | 1 フレームあたりサンプルフレーム数を返す | [例](../../../examples/codec_mp3/types/MpegVersion.md#samples_per_frame) |
| `main_data_begin_bits` | `pub const fn main_data_begin_bits(self) -> usize` | `main_data_begin` のビット幅を返す | [例](../../../examples/codec_mp3/types/MpegVersion.md#main_data_begin_bits) |
| `from_bits` | `pub const fn from_bits(bits: u8) -> Option<Self>` | 2-bit ID から列挙値へ変換 | [例](../../../examples/codec_mp3/types/MpegVersion.md#from_bits) |

## メソッド詳細

### is_lsf

[コード例を見る](../../../examples/codec_mp3/types/MpegVersion.md#is_lsf)

```rust
pub const fn is_lsf(self) -> bool
```

`Mpeg2` または `Mpeg2_5`（低サンプルレート拡張）の場合に `true`、`Mpeg1` の場合に `false` を返します。

### granules_per_frame

[コード例を見る](../../../examples/codec_mp3/types/MpegVersion.md#granules_per_frame)

```rust
pub const fn granules_per_frame(self) -> usize
```

`Mpeg1` は `2`、`Mpeg2` / `Mpeg2_5` は `1` を返します。

### samples_per_frame

[コード例を見る](../../../examples/codec_mp3/types/MpegVersion.md#samples_per_frame)

```rust
pub const fn samples_per_frame(self) -> u32
```

`Mpeg1` は `MPEG1_FRAME_SAMPLES`（`1_152`）、`Mpeg2` / `Mpeg2_5` は `MPEG2_FRAME_SAMPLES`（`576`）を返します。

### main_data_begin_bits

[コード例を見る](../../../examples/codec_mp3/types/MpegVersion.md#main_data_begin_bits)

```rust
pub const fn main_data_begin_bits(self) -> usize
```

`Mpeg1` は `9`、`Mpeg2` / `Mpeg2_5` は `8` を返します。

### from_bits

[コード例を見る](../../../examples/codec_mp3/types/MpegVersion.md#from_bits)

```rust
pub const fn from_bits(bits: u8) -> Option<Self>
```

ヘッダの 2-bit ID（下位 2 bit）から列挙値へ変換します。`0b11` → `Some(Mpeg1)`、`0b10` → `Some(Mpeg2)`、`0b00` → `Some(Mpeg2_5)`、予約値 `0b01` → `None`。

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/MpegVersion.md)
- [Mp3FrameHeader](../Mp3FrameHeader.md)
- [Mp3ChannelMode](./Mp3ChannelMode.md)
