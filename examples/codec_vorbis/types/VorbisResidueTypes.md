[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisResidueTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md)

# VorbisResidueTypes コード例

## parse

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#parse)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook, VorbisResidue};

pub fn parse_residue(bytes: &[u8], codebooks: &[VorbisCodebook]) -> CodecResult<VorbisResidue> {
    let mut br = VorbisBitReader::new(bytes);
    VorbisResidue::parse(&mut br, 2, codebooks)
}
```

## from_params_for_test

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#from_params_for_test)

```rust
use alloc::vec;
use dotrs_audio::codec::{CodecResult, VorbisResidue, VorbisResidueType};

pub fn make_test_residue() -> CodecResult<VorbisResidue> {
    VorbisResidue::from_params_for_test(
        VorbisResidueType::Type1,
        0,
        128,
        16,
        2,
        0,
        2,
        vec![0, 1],
        vec![[-1; 8], [1, -1, -1, -1, -1, -1, -1, -1]],
    )
}
```

## residue_type

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#residue_type)

```rust
use dotrs_audio::codec::{VorbisResidue, VorbisResidueType};

pub fn is_type2(res: &VorbisResidue) -> bool {
    res.residue_type() == VorbisResidueType::Type2
}
```

## classbook

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#classbook)

```rust
use dotrs_audio::codec::VorbisResidue;

pub fn get_classbook(res: &VorbisResidue) -> u8 {
    res.classbook()
}
```

## decode_submap

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#decode_submap)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook, VorbisResidue};

pub fn run_decode_submap(
    res: &VorbisResidue,
    bytes: &[u8],
    codebooks: &[VorbisCodebook],
) -> CodecResult<()> {
    let mut br = VorbisBitReader::new(bytes);
    let mut residue_bufs = vec![vec![0.0_f32; 128]; 2];
    let mut classes = Vec::new();
    let mut interleaved = Vec::new();
    res.decode_submap(
        &mut br,
        codebooks,
        128,
        &[0, 1],
        &[false, false],
        &mut residue_bufs,
        &mut classes,
        &mut interleaved,
    )
}
```

## cascade

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#cascade)

```rust
use dotrs_audio::codec::VorbisResidue;

pub fn first_cascade(res: &VorbisResidue) -> Option<u8> {
    res.cascade().first().copied()
}
```

## books

[仕様を見る](../../../docs/codec_vorbis/types/VorbisResidueTypes.md#books)

```rust
use dotrs_audio::codec::VorbisResidue;

pub fn class_stage_count(res: &VorbisResidue) -> usize {
    res.books().len()
}
```
