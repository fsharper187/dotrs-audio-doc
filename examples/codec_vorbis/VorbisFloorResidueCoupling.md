[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisFloorResidueCoupling ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md)

# VorbisFloorResidueCoupling コード例

## floor1encoder_create

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_create)

```rust
use dotrs_audio::codec::{CodecResult, Floor1Encoder};

pub fn build_floor_enc() -> CodecResult<usize> {
    let fl = Floor1Encoder::create(128, 48_000)?;
    Ok(fl.values())
}
```

## floor1encoder_values

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_values)

```rust
use dotrs_audio::codec::{CodecResult, Floor1Encoder};

pub fn post_count() -> CodecResult<usize> {
    let fl = Floor1Encoder::create(1_024, 48_000)?;
    Ok(fl.values())
}
```

## floor1encoder_decoder_model

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_decoder_model)

```rust
use dotrs_audio::codec::{CodecResult, Floor1Encoder};

pub fn model_values() -> CodecResult<usize> {
    let fl = Floor1Encoder::create(128, 48_000)?;
    Ok(fl.decoder_model().values())
}
```

## floor1encoder_write_to_setup

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_write_to_setup)

```rust
use dotrs_audio::codec::{CodecResult, Floor1Encoder, VorbisBitWriter};

pub fn emit_floor_setup() -> CodecResult<usize> {
    let fl = Floor1Encoder::create(128, 48_000)?;
    let mut bw = VorbisBitWriter::new();
    fl.write_to_setup(&mut bw);
    Ok(bw.bits_written())
}
```

## floor1encoder_fit_and_encode

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_fit_and_encode)

```rust
use alloc::vec;
use dotrs_audio::codec::{
    CB_FLOOR1_DELTA, CodecResult, Floor1Encoder, VorbisBitWriter, build_encoder_codebooks,
};

pub fn encode_floor(spectrum: &[f32]) -> CodecResult<bool> {
    let half_n = 128usize;
    let fl = Floor1Encoder::create(half_n, 48_000)?;
    let books = build_encoder_codebooks()?;
    let cb = match books.get(CB_FLOOR1_DELTA) {
        Some(c) => c,
        None => return Ok(false),
    };
    let mut bw = VorbisBitWriter::new();
    let mut out_floor = vec![0.0_f32; half_n];
    let mut scratch_db = vec![0_u8; half_n];
    fl.fit_and_encode(&mut bw, cb, spectrum, &mut out_floor, &mut scratch_db)
}
```

## residueencoder_new

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_new)

```rust
use dotrs_audio::codec::ResidueEncoder;

pub fn create_residue_cfg() -> (bool, bool) {
    let mono = ResidueEncoder::new(1, 128);
    let stereo = ResidueEncoder::new(2, 128);
    (mono.is_type2(), stereo.is_type2())
}
```

## residueencoder_is_type2

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_is_type2)

```rust
use dotrs_audio::codec::ResidueEncoder;

pub fn is_stereo_type2() -> bool {
    ResidueEncoder::new(2, 1_024).is_type2()
}
```

## residueencoder_write_to_setup

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_write_to_setup)

```rust
use dotrs_audio::codec::{ResidueEncoder, VorbisBitWriter};

pub fn emit_residue_setup() -> usize {
    let cfg = ResidueEncoder::new(2, 128);
    let mut bw = VorbisBitWriter::new();
    cfg.write_to_setup(&mut bw);
    bw.bits_written()
}
```

## floor1_inverse_db_table

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_inverse_db_table)

```rust
use dotrs_audio::codec::FLOOR1_INVERSE_DB_TABLE;

pub fn db_table_endpoints() -> (f32, f32) {
    let lo = FLOOR1_INVERSE_DB_TABLE.first().copied().unwrap_or(0.0_f32);
    let hi = FLOOR1_INVERSE_DB_TABLE.last().copied().unwrap_or(0.0_f32);
    (lo, hi)
}
```

## floor1_fold_delta

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_fold_delta)

```rust
use dotrs_audio::codec::floor1_fold_delta;

pub fn fold_example() -> i32 {
    floor1_fold_delta(256, 120, 125)
}
```

## floor1_quantize_amp_ceil

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_quantize_amp_ceil)

```rust
use dotrs_audio::codec::floor1_quantize_amp_ceil;

pub fn quantize_half_amp() -> i32 {
    floor1_quantize_amp_ceil(0.5_f32)
}
```

## floor1_render_line

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_render_line)

```rust
use alloc::vec;
use dotrs_audio::codec::floor1_render_line;

pub fn render_slope_line() -> u8 {
    let mut db = vec![0_u8; 64];
    floor1_render_line(64, 0, 10, 63, 200, &mut db);
    db.get(32).copied().unwrap_or(0)
}
```

## floor1_render_point

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_render_point)

```rust
use dotrs_audio::codec::floor1_render_point;

pub fn interp_mid() -> i32 {
    floor1_render_point(0, 100, 100, 200, 50)
}
```

## encode_residue_packet

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#encode_residue_packet)

```rust
use alloc::vec;
use dotrs_audio::codec::{
    CodecResult, ResidueEncoder, VorbisBitWriter, build_encoder_codebooks, encode_residue_packet,
};

pub fn write_residue() -> CodecResult<usize> {
    let books = build_encoder_codebooks()?;
    let half_n = 128usize;
    let cfg = ResidueEncoder::new(2, half_n);
    let specs = vec![vec![0.0_f32; half_n], vec![0.0_f32; half_n]];
    let floors = vec![vec![1.0_f32; half_n], vec![1.0_f32; half_n]];
    let used = [true, true];
    let mut bw = VorbisBitWriter::new();
    encode_residue_packet(&mut bw, &books, &cfg, 2, half_n, 0.5, &specs, &floors, &used)?;
    Ok(bw.bits_written())
}
```

## vorbis_stereo_couple

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#vorbis_stereo_couple)

```rust
use dotrs_audio::codec::vorbis_stereo_couple;

pub fn couple_pair() -> (f32, f32) {
    vorbis_stereo_couple(0.8_f32, 0.3_f32)
}
```

## vorbis_stereo_decouple

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#vorbis_stereo_decouple)

```rust
use dotrs_audio::codec::{vorbis_stereo_couple, vorbis_stereo_decouple};

pub fn roundtrip_stereo() -> (f32, f32) {
    let (m, a) = vorbis_stereo_couple(0.8_f32, -0.2_f32);
    vorbis_stereo_decouple(m, a)
}
```

## assign_canonical_codes_msb

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#assign_canonical_codes_msb)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, assign_canonical_codes_msb};

pub fn build_simple_codes() -> CodecResult<Vec<u32>> {
    let lengths = [1_u8, 2_u8, 2_u8];
    assign_canonical_codes_msb(&lengths)
}
```

## build_comment_packet

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#build_comment_packet)

```rust
use dotrs_audio::codec::{CodecResult, VorbisEncodeOptions, build_comment_packet};

pub fn make_comment_pkt() -> CodecResult<usize> {
    let opts = VorbisEncodeOptions::new()
        .with_vendor("example-encoder")
        .with_loop_region(512, 2_048);
    let (pkt, _comment) = build_comment_packet(&opts)?;
    Ok(pkt.len())
}
```

## build_encoder_codebooks

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#build_encoder_codebooks)

```rust
use dotrs_audio::codec::{CodecResult, build_encoder_codebooks};

pub fn codebook_count() -> CodecResult<usize> {
    let books = build_encoder_codebooks()?;
    Ok(books.len())
}
```

## build_ident_packet

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#build_ident_packet)

```rust
use dotrs_audio::codec::build_ident_packet;

pub fn make_ident_pkt() -> usize {
    let (pkt, _ident) = build_ident_packet(2, 48_000, 256, 2_048, 160_000);
    pkt.len()
}
```

## build_setup_packet

[仕様を見る](../../docs/codec_vorbis/VorbisFloorResidueCoupling.md#build_setup_packet)

```rust
use dotrs_audio::codec::{
    CodecResult, Floor1Encoder, ResidueEncoder, build_encoder_codebooks, build_setup_packet,
};

pub fn make_setup_pkt() -> CodecResult<usize> {
    let books = build_encoder_codebooks()?;
    let fl_s = Floor1Encoder::create(128, 48_000)?;
    let fl_l = Floor1Encoder::create(1_024, 48_000)?;
    let rs_s = ResidueEncoder::new(2, 128);
    let rs_l = ResidueEncoder::new(2, 1_024);
    let pkt = build_setup_packet(2, true, &books, &fl_s, &fl_l, &rs_s, &rs_l);
    Ok(pkt.len())
}
```
