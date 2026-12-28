[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3HuffmanAndRequant ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md)

# Mp3HuffmanAndRequant コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## compute_region_bounds

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#compute_region_bounds)

```rust
use dotrs_audio_codec::{GranuleInfo, MpegVersion, compute_region_bounds};

fn region_boundaries(gr: &GranuleInfo) -> (usize, usize) {
    compute_region_bounds(gr, 0, MpegVersion::Mpeg1)
}
```

## decode_big_values_pair

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#decode_big_values_pair)

```rust
use dotrs_audio_codec::{CodecResult, Mp3BitReader, decode_big_values_pair};

fn decode_one_pair(main_data: &[u8], table_num: usize) -> CodecResult<(i32, i32)> {
    let mut br = Mp3BitReader::new(main_data);
    let end_bit = br.total_bits();
    decode_big_values_pair(&mut br, table_num, end_bit)
}
```

## decode_count1_quad

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#decode_count1_quad)

```rust
use dotrs_audio_codec::{Mp3BitReader, decode_count1_quad};

fn decode_one_quad(main_data: &[u8], use_table_b: bool) -> Option<[i32; 4]> {
    let mut br = Mp3BitReader::new(main_data);
    let end_bit = br.total_bits();
    decode_count1_quad(&mut br, use_table_b, end_bit)
}
```

## decode_scalefactors_lsf

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#decode_scalefactors_lsf)

```rust
use dotrs_audio_codec::{GranuleInfo, Mp3BitReader, ScaleFactors, decode_scalefactors_lsf};

fn read_lsf_sf(main_data: &[u8], gr: &GranuleInfo) -> usize {
    let mut br = Mp3BitReader::new(main_data);
    let end_bit = br.total_bits();
    let mut sf = ScaleFactors::zeroed();
    decode_scalefactors_lsf(&mut br, gr, false, end_bit, &mut sf)
}
```

## decode_scalefactors_mpeg1

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#decode_scalefactors_mpeg1)

```rust
use dotrs_audio_codec::{GranuleInfo, Mp3BitReader, ScaleFactors, decode_scalefactors_mpeg1};

fn read_mpeg1_sf(main_data: &[u8], gr: &GranuleInfo) -> usize {
    let mut br = Mp3BitReader::new(main_data);
    let end_bit = br.total_bits();
    let scfsi = [false; 4];
    let mut sf = ScaleFactors::zeroed();
    decode_scalefactors_mpeg1(&mut br, gr, &scfsi, 0, end_bit, &mut sf)
}
```

## parse_side_info

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#parse_side_info)

```rust
use dotrs_audio_codec::{CodecResult, Mp3FrameHeader, Mp3SideInfo, parse_side_info};

fn read_side_info(header: &Mp3FrameHeader, side_bytes: &[u8]) -> CodecResult<Mp3SideInfo> {
    parse_side_info(header, side_bytes)
}
```

## apply_alias_reduction

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#apply_alias_reduction)

```rust
use dotrs_audio_codec::{MpegVersion, apply_alias_reduction};

fn reduce_aliasing_long(xr: &mut [f32; 576]) {
    apply_alias_reduction(xr, 0, false, 0, MpegVersion::Mpeg1);
}
```

## apply_joint_stereo

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#apply_joint_stereo)

```rust
use dotrs_audio_codec::{
    GranuleInfo, Mp3FrameHeader, ScaleFactors, apply_joint_stereo,
};

fn process_joint_stereo(
    header: &Mp3FrameHeader,
    gr_right: &GranuleInfo,
    sf_right: &ScaleFactors,
    left: &mut [f32; 576],
    right: &mut [f32; 576],
) {
    apply_joint_stereo(header, gr_right, sf_right, 576, 0, left, right);
}
```

## reorder_short_block

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#reorder_short_block)

```rust
use dotrs_audio_codec::{MpegVersion, reorder_short_block};

fn reorder_pure_short(xr: &mut [f32; 576]) {
    reorder_short_block(xr, false, 0, MpegVersion::Mpeg1);
}
```

## requantize_channel

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#requantize_channel)

```rust
use dotrs_audio_codec::{GranuleInfo, MpegVersion, ScaleFactors, requantize_channel};

fn requantize_all(
    gr: &GranuleInfo,
    sf: &ScaleFactors,
    is_spec: &[i32; 576],
    out_xr: &mut [f32; 576],
) {
    requantize_channel(gr, sf, is_spec, 0, MpegVersion::Mpeg1, out_xr);
}
```

## requantize_sample

[仕様を見る](../../docs/codec_mp3/Mp3HuffmanAndRequant.md#requantize_sample)

```rust
use dotrs_audio_codec::requantize_sample;

fn requantize_one(value: i32, exp_q: i32) -> f32 {
    requantize_sample(value, exp_q)
}
```
