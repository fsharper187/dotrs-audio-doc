[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisMappingTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisMappingTypes.md)

# VorbisMappingTypes コード例

## parse

[仕様を見る](../../../docs/codec_vorbis/types/VorbisMappingTypes.md#parse)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisMapping};

pub fn parse_mapping(bytes: &[u8]) -> CodecResult<u8> {
    let mut br = VorbisBitReader::new(bytes);
    let mapping = VorbisMapping::parse(&mut br, 2, 1, 1)?;
    Ok(mapping.submaps())
}
```

## submaps

[仕様を見る](../../../docs/codec_vorbis/types/VorbisMappingTypes.md#submaps)

```rust
use dotrs_audio::codec::VorbisMapping;

pub fn get_submap_count(mapping: &VorbisMapping) -> u8 {
    mapping.submaps()
}
```

## coupling_steps

[仕様を見る](../../../docs/codec_vorbis/types/VorbisMappingTypes.md#coupling_steps)

```rust
use dotrs_audio::codec::{VorbisCouplingStep, VorbisMapping};

pub fn first_coupling(mapping: &VorbisMapping) -> Option<(u8, u8)> {
    let step: &VorbisCouplingStep = mapping.coupling_steps().first()?;
    Some((step.magnitude, step.angle))
}
```

## decode_spectrum

[仕様を見る](../../../docs/codec_vorbis/types/VorbisMappingTypes.md#decode_spectrum)

```rust
use dotrs_audio::codec::{
    CodecResult, VorbisBitReader, VorbisCodebook, VorbisFloor, VorbisMapping, VorbisResidue,
};
use dotrs_audio_codec::vorbis::mapping::VorbisDecodeScratch;

pub fn run_decode_spectrum(
    mapping: &VorbisMapping,
    bytes: &[u8],
    codebooks: &[VorbisCodebook],
    floors: &[VorbisFloor],
    residues: &[VorbisResidue],
) -> CodecResult<()> {
    let mut br = VorbisBitReader::new(bytes);
    let mut scratch = VorbisDecodeScratch::new(2, 128);
    mapping.decode_spectrum(&mut br, codebooks, floors, residues, 2, 128, false, &mut scratch)
}
```
