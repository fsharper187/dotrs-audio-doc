[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisCodebook ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisCodebook.md)

# VorbisCodebook

Vorbis I の VQ ルックアップ方式列挙型 `VorbisLookupType`、復号用コードブック `VorbisCodebook`、およびエンコード用コードブック `EncCodebook`（計 3 シンボル）を定義するページです。

- **収録公開シンボル（3 件）**: `VorbisLookupType`, `VorbisCodebook`, `EncCodebook`
- **公開パス**: `dotrs_audio_codec::{VorbisLookupType, VorbisCodebook, EncCodebook}` / `dotrs_audio::codec::{VorbisLookupType, VorbisCodebook, EncCodebook}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum VorbisLookupType {
    None,
    Lattice,
    Direct,
}

#[derive(Clone, Debug)]
pub struct VorbisCodebook { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug)]
pub struct EncCodebook { /* 内部フィールド非公開 */ }
```

- `VorbisLookupType::None`: スカラー専用（VQ ベクトル展開なし）
- `VorbisLookupType::Lattice`: Lookup Type 1（格子状乗数テーブル VQ）
- `VorbisLookupType::Direct`: Lookup Type 2（直接乗数テーブル VQ）
- `VorbisCodebook` 内部エントリ上限は `262_144` です。

## API 詳細

### vorbiscodebook_parse

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_parse)

```rust
pub fn parse(br: &mut VorbisBitReader<'_>, quota: &CodecQuota) -> CodecResult<Self>
```

ビットリーダの現在位置から 24-bit 同期パターン `VORBIS_CODEBOOK_SYNC`（`0x564342`）に続くコードブック定義を解析します。

### vorbiscodebook_from_lengths_for_test

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_from_lengths_for_test)

```rust
pub fn from_lengths_for_test(
    dimensions: u16,
    lengths: &[u8],
    lookup_type: VorbisLookupType,
    minimum_value: f32,
    delta_value: f32,
    sequence_p: bool,
    multiplicands: Vec<u16>,
) -> CodecResult<Self>
```

符号長列と VQ パラメータから単体テスト・検証用の `VorbisCodebook` を直接構築します。

### vorbiscodebook_dimensions

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_dimensions)

```rust
pub const fn dimensions(&self) -> u16
```

コードブックのベクトル次元数を返します。

### vorbiscodebook_entries

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_entries)

```rust
pub const fn entries(&self) -> u32
```

コードブックのエントリ総数を返します。

### vorbiscodebook_lookup_type

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_lookup_type)

```rust
pub const fn lookup_type(&self) -> VorbisLookupType
```

VQ ルックアップ方式を返します。

### vorbiscodebook_decode_scalar

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_decode_scalar)

```rust
pub fn decode_scalar(&self, br: &mut VorbisBitReader<'_>) -> CodecResult<u32>
```

ハフマン木をたどりスカラーエントリ番号を復号します。終端不足または不正符号語は `Err(CodecError)` を返します。

### vorbiscodebook_decode_scalar_or_eof

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_decode_scalar_or_eof)

```rust
pub fn decode_scalar_or_eof(&self, br: &mut VorbisBitReader<'_>) -> CodecResult<Option<u32>>
```

スカラーエントリ番号を復号します。パケット終端に到達した場合はエラーではなく `Ok(None)` を返します。

### vorbiscodebook_lookup_vq

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_lookup_vq)

```rust
pub fn lookup_vq(&self, entry: u32, out: &mut [f32]) -> CodecResult<()>
```

エントリ番号に対応する VQ ベクトルを逆量子化して `out` に上書き出力します。

### vorbiscodebook_decode_vq_add

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_decode_vq_add)

```rust
pub fn decode_vq_add(&self, entry: u32, out: &mut [f32]) -> CodecResult<()>
```

エントリ番号に対応する VQ ベクトルを逆量子化して `out` の各要素に加算します。

### enccodebook_lengths

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#enccodebook_lengths)

```rust
pub fn lengths(&self) -> &[u8]
```

エンコード用コードブックの各エントリ符号長列参照を返します。

### enccodebook_lookup_type

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#enccodebook_lookup_type)

```rust
pub const fn lookup_type(&self) -> u8
```

VQ Lookup 種別（`0` = None、`1` = Lattice）を返します。

### enccodebook_entries

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#enccodebook_entries)

```rust
pub const fn entries(&self) -> u32
```

コードブックのエントリ数を返します。

### enccodebook_encode_symbol

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#enccodebook_encode_symbol)

```rust
pub fn encode_symbol(&self, bw: &mut VorbisBitWriter, sym: usize)
```

指定シンボル番号に対応する LSB-first ビット反転済みカノニカル符号語をビットライターへ出力します。

### enccodebook_quantize_encode_2d

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#enccodebook_quantize_encode_2d)

```rust
pub fn quantize_encode_2d(&self, bw: &mut VorbisBitWriter, v0: f32, v1: f32) -> (f32, f32)
```

2 次元残差 `(v0, v1)` を `O(1)` 格子量子化して符号を書き出し、再構成値 `(r0, r1)` を返します。

### enccodebook_write_to_setup

[コード例を見る](../../../examples/codec_vorbis/types/VorbisCodebook.md#enccodebook_write_to_setup)

```rust
pub fn write_to_setup(&self, bw: &mut VorbisBitWriter)
```

Setup パケット（Vorbis I §3.2）へこのコードブック定義を書き出します。
