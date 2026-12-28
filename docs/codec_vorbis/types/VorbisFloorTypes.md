[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisFloorTypes ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisFloorTypes.md)

# VorbisFloorTypes

Vorbis I の Floor 統一列挙型 `VorbisFloor`、Floor Type 0（Bark マップ・LSP 余弦積）`VorbisFloor0`、および Floor Type 1（近傍予測・Bresenham 線分・逆 dB テーブル）`VorbisFloor1`（計 3 シンボル）を定義するページです。

- **収録公開シンボル（3 件）**: `VorbisFloor`, `VorbisFloor0`, `VorbisFloor1`
- **公開パス**: `dotrs_audio_codec::{VorbisFloor, VorbisFloor0, VorbisFloor1}` / `dotrs_audio::codec::{VorbisFloor, VorbisFloor0, VorbisFloor1}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連定数・関数**: [`FLOOR1_INVERSE_DB_TABLE`・`floor1_render_line`・`floor1_render_point`](../VorbisFloorResidueCoupling.md)

## 型定義とトレイト実装

```rust
#[derive(Clone, Debug)]
pub enum VorbisFloor {
    Floor0(VorbisFloor0),
    Floor1(VorbisFloor1),
}

#[derive(Clone, Debug)]
pub struct VorbisFloor0 { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug)]
pub struct VorbisFloor1 { /* 内部フィールド非公開 */ }
```

## API 詳細

### vorbisfloor0_parse

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_parse)

```rust
pub fn parse(
    br: &mut VorbisBitReader<'_>,
    codebooks: &[VorbisCodebook],
    blocksize_0: u16,
    blocksize_1: u16,
) -> CodecResult<Self>
```

Setup パケットの現在ビット位置から Floor Type 0 構成を解析し、短長 2 組の Bark マップを事前生成します。

### vorbisfloor0_from_params_for_test

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_from_params_for_test)

```rust
pub fn from_params_for_test(
    order: u8,
    rate: u16,
    bark_map_size: u16,
    amplitude_bits: u8,
    amplitude_offset: u8,
    book_list: Vec<u8>,
    blocksize_0: u16,
    blocksize_1: u16,
) -> CodecResult<Self>
```

単体検証向けにパラメータから直接 `VorbisFloor0` を構築します。

### vorbisfloor0_bark_map

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_bark_map)

```rust
pub fn bark_map(&self, is_long: bool) -> &[u16]
```

短ブロックまたは長ブロック用の事前計算済み Bark マップ参照を返します。

### vorbisfloor0_order

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_order)

```rust
pub const fn order(&self) -> u8
```

LSP 多項式次数 `order` を返します。

### vorbisfloor0_rate

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_rate)

```rust
pub const fn rate(&self) -> u16
```

Floor 0 の基準サンプルレート `rate` を返します。

### vorbisfloor0_synthesize_from_lsp

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_synthesize_from_lsp)

```rust
pub fn synthesize_from_lsp(
    &self,
    amp: u64,
    lsp_angles: &[f32],
    is_long: bool,
    out_floor: &mut [f32],
)
```

振幅値と LSP 角度列から余弦積カーブを計算して `out_floor` に書き込みます。

### vorbisfloor0_decode_packet

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_decode_packet)

```rust
pub fn decode_packet(
    &self,
    br: &mut VorbisBitReader<'_>,
    codebooks: &[VorbisCodebook],
    is_long: bool,
    out_floor: &mut [f32],
) -> CodecResult<bool>
```

オーディオパケットから Floor 0 曲線を復号します。未使用（無音）の場合は `Ok(false)` を返します。

### vorbisfloor1_parse

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_parse)

```rust
pub fn parse(br: &mut VorbisBitReader<'_>, codebooks: &[VorbisCodebook]) -> CodecResult<Self>
```

Setup パケットの現在ビット位置から Floor Type 1 構成を解析します。

### vorbisfloor1_values

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_values)

```rust
pub const fn values(&self) -> usize
```

定義されている X 座標ポスト総数を返します。

### vorbisfloor1_multiplier

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_multiplier)

```rust
pub const fn multiplier(&self) -> u8
```

量子化乗数（`1..=4`）を返します。

### vorbisfloor1_rangebits

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_rangebits)

```rust
pub const fn rangebits(&self) -> u8
```

X 座標のビット幅 `rangebits` を返します。

### vorbisfloor1_synthesize_from_post_y

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_synthesize_from_post_y)

```rust
pub fn synthesize_from_post_y(
    &self,
    post_y: &[i32; VORBIS_FLOOR1_MAX_POSTS],
    out_floor: &mut [f32],
    out_db: &mut [u8],
)
```

確定済みポスト Y 値列から Bresenham 補間と逆 dB 表変換により `out_floor` および `out_db` を合成します。

### vorbisfloor1_decode_packet

[コード例を見る](../../../examples/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_decode_packet)

```rust
pub fn decode_packet(
    &self,
    br: &mut VorbisBitReader<'_>,
    codebooks: &[VorbisCodebook],
    out_floor: &mut [f32],
    scratch_db: &mut [u8],
) -> CodecResult<bool>
```

オーディオパケットから Floor 1 曲線を復号します。`nonzero` ビットが `0`（未使用）の場合は `Ok(false)` を返します。
