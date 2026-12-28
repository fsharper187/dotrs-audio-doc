[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisMappingTypes ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisMappingTypes.md)

# VorbisMappingTypes

Vorbis I Mapping Type 0 のチャネル結合ステップ `VorbisCouplingStep` およびスペクトル復号パイプライン構造体 `VorbisMapping`（計 2 シンボル）を定義するページです。

- **収録公開シンボル（2 件）**: `VorbisCouplingStep`, `VorbisMapping`
- **公開パス**: `dotrs_audio_codec::{VorbisCouplingStep, VorbisMapping}` / `dotrs_audio::codec::{VorbisCouplingStep, VorbisMapping}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisCodebook`](./VorbisCodebook.md) / [`VorbisFloor`](./VorbisFloorTypes.md) / [`VorbisResidue`](./VorbisResidueTypes.md)

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct VorbisCouplingStep {
    pub magnitude: u8,
    pub angle: u8,
}

#[derive(Clone, Debug)]
pub struct VorbisMapping { /* 内部フィールド非公開 */ }
```

## API 詳細

### parse

[コード例を見る](../../../examples/codec_vorbis/types/VorbisMappingTypes.md#parse)

```rust
pub fn parse(
    br: &mut VorbisBitReader<'_>,
    channels: u8,
    floor_count: usize,
    residue_count: usize,
) -> CodecResult<Self>
```

Setup パケットの現在ビット位置から Mapping Type 0 構成（サブマップ数・結合ステップ・チャネル mux・サブマップ別 Floor / Residue 番号）を解析・検証します。

### submaps

[コード例を見る](../../../examples/codec_vorbis/types/VorbisMappingTypes.md#submaps)

```rust
pub const fn submaps(&self) -> u8
```

サブマップ数を返します。

### coupling_steps

[コード例を見る](../../../examples/codec_vorbis/types/VorbisMappingTypes.md#coupling_steps)

```rust
pub fn coupling_steps(&self) -> &[VorbisCouplingStep]
```

Square-Polar チャネル結合ステップ一覧参照を返します。

### decode_spectrum

[コード例を見る](../../../examples/codec_vorbis/types/VorbisMappingTypes.md#decode_spectrum)

```rust
pub fn decode_spectrum(
    &self,
    br: &mut VorbisBitReader<'_>,
    codebooks: &[VorbisCodebook],
    floors: &[VorbisFloor],
    residues: &[VorbisResidue],
    channels: usize,
    half_n: usize,
    is_long: bool,
    scratch: &mut VorbisDecodeScratch,
) -> CodecResult<()>
```

Vorbis I 仕様 §4.3.2〜§4.3.6 に従い、全チャネル Floor 復号・非ゼロフラグ順方向伝播・サブマップ別 Residue 復号・Square-Polar 逆チャネル結合（逆順）・Floor × Residue 内積を実行します。最終スペクトルは `scratch.residue_bufs` の各チャネル先頭 `half_n` 要素へ格納されます。

> [!NOTE]
> 引数型 `VorbisDecodeScratch` は `dotrs_audio_codec::vorbis::mapping::VorbisDecodeScratch` にのみ存在するサブモジュール専用型（`dotrs_audio::codec` およびクレートルート非再公開）です。`floor_bufs`・`residue_bufs`・`floor_unused`・`no_residue`・`floor1_db`・`classifications`・`interleaved`・`submap_channels` の各再利用バッファを保持し、`VorbisDecodeScratch::new(channels, max_half_n)` で初期化します。
