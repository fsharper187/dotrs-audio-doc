[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisFloorTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md)

# VorbisFloorTypes コード例

## vorbisfloor0_parse

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_parse)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook, VorbisFloor, VorbisFloor0};

pub fn parse_floor0(bytes: &[u8], codebooks: &[VorbisCodebook]) -> CodecResult<VorbisFloor> {
    let mut br = VorbisBitReader::new(bytes);
    let f0 = VorbisFloor0::parse(&mut br, codebooks, 256, 2_048)?;
    Ok(VorbisFloor::Floor0(f0))
}
```

## vorbisfloor0_from_params_for_test

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_from_params_for_test)

```rust
use alloc::vec;
use dotrs_audio::codec::{CodecResult, VorbisFloor0};

pub fn make_test_floor0() -> CodecResult<VorbisFloor0> {
    VorbisFloor0::from_params_for_test(4, 48_000, 128, 6, 40, vec![0], 256, 2_048)
}
```

## vorbisfloor0_bark_map

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_bark_map)

```rust
use dotrs_audio::codec::VorbisFloor0;

pub fn short_bark_map_len(f0: &VorbisFloor0) -> usize {
    f0.bark_map(false).len()
}
```

## vorbisfloor0_order

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_order)

```rust
use dotrs_audio::codec::VorbisFloor0;

pub fn get_order(f0: &VorbisFloor0) -> u8 {
    f0.order()
}
```

## vorbisfloor0_rate

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_rate)

```rust
use dotrs_audio::codec::VorbisFloor0;

pub fn get_rate(f0: &VorbisFloor0) -> u16 {
    f0.rate()
}
```

## vorbisfloor0_synthesize_from_lsp

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_synthesize_from_lsp)

```rust
use alloc::vec;
use dotrs_audio::codec::VorbisFloor0;

pub fn synth_lsp(f0: &VorbisFloor0, lsp: &[f32]) -> f32 {
    let mut out = vec![0.0_f32; 128];
    f0.synthesize_from_lsp(10, lsp, false, &mut out);
    out.first().copied().unwrap_or(0.0_f32)
}
```

## vorbisfloor0_decode_packet

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor0_decode_packet)

```rust
use alloc::vec;
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook, VorbisFloor0};

pub fn decode_f0(
    f0: &VorbisFloor0,
    bytes: &[u8],
    codebooks: &[VorbisCodebook],
) -> CodecResult<bool> {
    let mut br = VorbisBitReader::new(bytes);
    let mut out = vec![0.0_f32; 128];
    f0.decode_packet(&mut br, codebooks, false, &mut out)
}
```

## vorbisfloor1_parse

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_parse)

```rust
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook, VorbisFloor, VorbisFloor1};

pub fn parse_floor1(bytes: &[u8], codebooks: &[VorbisCodebook]) -> CodecResult<VorbisFloor> {
    let mut br = VorbisBitReader::new(bytes);
    let f1 = VorbisFloor1::parse(&mut br, codebooks)?;
    Ok(VorbisFloor::Floor1(f1))
}
```

## vorbisfloor1_values

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_values)

```rust
use dotrs_audio::codec::VorbisFloor1;

pub fn get_values(f1: &VorbisFloor1) -> usize {
    f1.values()
}
```

## vorbisfloor1_multiplier

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_multiplier)

```rust
use dotrs_audio::codec::VorbisFloor1;

pub fn get_multiplier(f1: &VorbisFloor1) -> u8 {
    f1.multiplier()
}
```

## vorbisfloor1_rangebits

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_rangebits)

```rust
use dotrs_audio::codec::VorbisFloor1;

pub fn get_rangebits(f1: &VorbisFloor1) -> u8 {
    f1.rangebits()
}
```

## vorbisfloor1_synthesize_from_post_y

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_synthesize_from_post_y)

```rust
use alloc::vec;
use dotrs_audio::codec::{VORBIS_FLOOR1_MAX_POSTS, VorbisFloor1};

pub fn synth_floor1(f1: &VorbisFloor1) -> f32 {
    let post_y = [128_i32; VORBIS_FLOOR1_MAX_POSTS];
    let mut out_floor = vec![0.0_f32; 128];
    let mut out_db = vec![0_u8; 128];
    f1.synthesize_from_post_y(&post_y, &mut out_floor, &mut out_db);
    out_floor.first().copied().unwrap_or(0.0_f32)
}
```

## vorbisfloor1_decode_packet

[仕様を見る](../../../docs/codec_vorbis/types/VorbisFloorTypes.md#vorbisfloor1_decode_packet)

```rust
use alloc::vec;
use dotrs_audio::codec::{CodecResult, VorbisBitReader, VorbisCodebook, VorbisFloor1};

pub fn decode_f1(
    f1: &VorbisFloor1,
    bytes: &[u8],
    codebooks: &[VorbisCodebook],
) -> CodecResult<bool> {
    let mut br = VorbisBitReader::new(bytes);
    let mut out_floor = vec![0.0_f32; 128];
    let mut scratch_db = vec![0_u8; 128];
    f1.decode_packet(&mut br, codebooks, &mut out_floor, &mut scratch_db)
}
```
