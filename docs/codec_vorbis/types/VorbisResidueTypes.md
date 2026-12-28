[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisResidueTypes ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisResidueTypes.md)

# VorbisResidueTypes

Vorbis I の Residue 種別列挙型 `VorbisResidueType` およびマルチパス VQ 復号構造体 `VorbisResidue`（計 2 シンボル）を定義するページです。

- **収録公開シンボル（2 件）**: `VorbisResidueType`, `VorbisResidue`
- **公開パス**: `dotrs_audio_codec::{VorbisResidueType, VorbisResidue}` / `dotrs_audio::codec::{VorbisResidueType, VorbisResidue}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum VorbisResidueType {
    Type0,
    Type1,
    Type2,
}

#[derive(Clone, Debug)]
pub struct VorbisResidue { /* 内部フィールド非公開 */ }
```

- `Type0`: ストライド配置インタリーブ VQ
- `Type1`: 連続配置 VQ
- `Type2`: 複数チャネルインターリーブ単一ベクトル VQ

## API 詳細

### parse

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#parse)

```rust
pub fn parse(
    br: &mut VorbisBitReader<'_>,
    residue_type_raw: u16,
    codebooks: &[VorbisCodebook],
) -> CodecResult<Self>
```

Setup パケットの現在ビット位置から Residue Type 0 / 1 / 2 構成を解析します。`residue_type_raw` が `0..=2` 以外または `classbook` 参照範囲外の場合は `CorruptHeader` を返します。

### from_params_for_test

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#from_params_for_test)

```rust
pub fn from_params_for_test(
    residue_type: VorbisResidueType,
    begin: u32,
    end: u32,
    partition_size: u32,
    classifications: u8,
    classbook: u8,
    class_words: u8,
    cascade: Vec<u8>,
    books: Vec<[i16; 8]>,
) -> CodecResult<Self>
```

単体検証向けにパラメータから直接 `VorbisResidue` を構築します。

### residue_type

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#residue_type)

```rust
pub const fn residue_type(&self) -> VorbisResidueType
```

Residue 符号化種別を返します。

### classbook

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#classbook)

```rust
pub const fn classbook(&self) -> u8
```

パーティション分類に使用するコードブック番号を返します。

### decode_submap

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#decode_submap)

```rust
pub fn decode_submap(
    &self,
    br: &mut VorbisBitReader<'_>,
    codebooks: &[VorbisCodebook],
    half_n: usize,
    channel_indices: &[usize],
    do_not_decode: &[bool],
    residue_bufs: &mut [Vec<f32>],
    classifications_scratch: &mut Vec<u8>,
    interleaved_scratch: &mut Vec<f32>,
) -> CodecResult<()>
```

サブマップに属するチャネル群のマルチパス Residue VQ 復号を実行します。パケット途中でビット終端に達した場合はエラーにせず、累積済みの値を保持したまま `Ok(())` を返します。

### cascade

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#cascade)

```rust
pub fn cascade(&self) -> &[u8]
```

各分類クラスで使用するステージビットマスク配列参照を返します。

### books

[コード例を見る](../../../examples/codec_vorbis/types/VorbisResidueTypes.md#books)

```rust
pub fn books(&self) -> &[[i16; 8]]
```

各分類クラス × ステージ（最大 8 段）のコードブック番号テーブル参照を返します。未使用スロットは負値です。
