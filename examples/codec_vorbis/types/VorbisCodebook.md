[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisCodebook ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisCodebook.md)

# VorbisCodebook コード例

## vorbiscodebook_parse

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_parse)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, VorbisBitReader, VorbisCodebook};

pub fn parse_codebook(bytes: &[u8]) -> CodecResult<u32> {
    let mut br = VorbisBitReader::new(bytes);
    let quota = CodecQuota::new();
    let cb = VorbisCodebook::parse(&mut br, &quota)?;
    Ok(cb.entries())
}
```

## vorbiscodebook_from_lengths_for_test

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_from_lengths_for_test)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, VorbisCodebook, VorbisLookupType};

pub fn make_test_codebook() -> CodecResult<VorbisCodebook> {
    VorbisCodebook::from_lengths_for_test(
        1,
        &[1_u8, 2_u8, 2_u8],
        VorbisLookupType::None,
        0.0,
        0.0,
        false,
        Vec::new(),
    )
}
```

## vorbiscodebook_dimensions

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_dimensions)

```rust
use dotrs_audio::codec::VorbisCodebook;

pub fn get_dims(cb: &VorbisCodebook) -> u16 {
    cb.dimensions()
}
```

## vorbiscodebook_entries

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_entries)

```rust
use dotrs_audio::codec::VorbisCodebook;

pub fn get_entries(cb: &VorbisCodebook) -> u32 {
    cb.entries()
}
```

## vorbiscodebook_lookup_type

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_lookup_type)

```rust
use dotrs_audio::codec::{VorbisCodebook, VorbisLookupType};

pub fn is_lattice(cb: &VorbisCodebook) -> bool {
    cb.lookup_type() == VorbisLookupType::Lattice
}
```

## vorbiscodebook_decode_scalar

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_decode_scalar)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook};

pub fn read_scalar(cb: &VorbisCodebook, bytes: &[u8]) -> CodecResult<u32> {
    let mut br = VorbisBitReader::new(bytes);
    cb.decode_scalar(&mut br)
}
```

## vorbiscodebook_decode_scalar_or_eof

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_decode_scalar_or_eof)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook};

pub fn try_read_scalar(cb: &VorbisCodebook, bytes: &[u8]) -> CodecResult<Option<u32>> {
    let mut br = VorbisBitReader::new(bytes);
    cb.decode_scalar_or_eof(&mut br)
}
```

## vorbiscodebook_lookup_vq

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_lookup_vq)

```rust
use dotrs_audio::codec::{CodecResult, VorbisCodebook};

pub fn fetch_vq(cb: &VorbisCodebook, entry: u32) -> CodecResult<[f32; 2]> {
    let mut out = [0.0_f32; 2];
    cb.lookup_vq(entry, &mut out)?;
    Ok(out)
}
```

## vorbiscodebook_decode_vq_add

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#vorbiscodebook_decode_vq_add)

```rust
use dotrs_audio::codec::{CodecResult, VorbisCodebook};

pub fn add_vq(cb: &VorbisCodebook, entry: u32, acc: &mut [f32]) -> CodecResult<()> {
    cb.decode_vq_add(entry, acc)
}
```

## enccodebook_lengths

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#enccodebook_lengths)

```rust
use dotrs_audio::codec::{CB_FLOOR1_DELTA, CodecResult, build_encoder_codebooks};

pub fn floor_book_len() -> CodecResult<usize> {
    let books = build_encoder_codebooks()?;
    Ok(books.get(CB_FLOOR1_DELTA).map(|b| b.lengths().len()).unwrap_or(0))
}
```

## enccodebook_lookup_type

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#enccodebook_lookup_type)

```rust
use dotrs_audio::codec::{CB_RESIDUE_COARSE, CodecResult, build_encoder_codebooks};

pub fn coarse_lookup_type() -> CodecResult<u8> {
    let books = build_encoder_codebooks()?;
    Ok(books.get(CB_RESIDUE_COARSE).map(|b| b.lookup_type()).unwrap_or(0))
}
```

## enccodebook_entries

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#enccodebook_entries)

```rust
use dotrs_audio::codec::{CB_RESIDUE_CLASS, CodecResult, build_encoder_codebooks};

pub fn class_entries() -> CodecResult<u32> {
    let books = build_encoder_codebooks()?;
    Ok(books.get(CB_RESIDUE_CLASS).map(|b| b.entries()).unwrap_or(0))
}
```

## enccodebook_encode_symbol

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#enccodebook_encode_symbol)

```rust
use dotrs_audio::codec::{
    CB_RESIDUE_CLASS, CodecResult, VorbisBitWriter, build_encoder_codebooks,
};

pub fn write_class_sym() -> CodecResult<usize> {
    let books = build_encoder_codebooks()?;
    let mut bw = VorbisBitWriter::new();
    if let Some(cb) = books.get(CB_RESIDUE_CLASS) {
        cb.encode_symbol(&mut bw, 1);
    }
    Ok(bw.bits_written())
}
```

## enccodebook_quantize_encode_2d

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#enccodebook_quantize_encode_2d)

```rust
use dotrs_audio::codec::{
    CB_RESIDUE_COARSE, CodecResult, VorbisBitWriter, build_encoder_codebooks,
};

pub fn quantize_pair() -> CodecResult<(f32, f32)> {
    let books = build_encoder_codebooks()?;
    let mut bw = VorbisBitWriter::new();
    match books.get(CB_RESIDUE_COARSE) {
        Some(cb) => Ok(cb.quantize_encode_2d(&mut bw, 0.75, -0.5)),
        None => Ok((0.0, 0.0)),
    }
}
```

## enccodebook_write_to_setup

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCodebook.md#enccodebook_write_to_setup)

```rust
use dotrs_audio::codec::{
    CB_FLOOR1_DELTA, CodecResult, VorbisBitWriter, build_encoder_codebooks,
};

pub fn emit_book() -> CodecResult<usize> {
    let books = build_encoder_codebooks()?;
    let mut bw = VorbisBitWriter::new();
    if let Some(cb) = books.get(CB_FLOOR1_DELTA) {
        cb.write_to_setup(&mut bw);
    }
    Ok(bw.bits_written())
}
```
