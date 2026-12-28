[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3HuffmanAndRequant ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3HuffmanAndRequant.md)

# Mp3HuffmanAndRequant

MP3 Layer III フレーム復号パイプラインの中核となるサイド情報解析、MPEG-1 / LSF スケールファクタ復号、Table B.7 ハフマン復号、0 ULP 逆量子化、Short / Mixed 並べ替え、Joint Stereo（MS / Intensity）、およびアンチエイリアス低減（Table B.9）の 11 関数を提供します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/{side_info,huffman,requant}.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`
- **関連補助型：** [`Mp3SideInfo` / `GranuleInfo` / `ScaleFactors`](./types/Mp3SideInfo.md)、[`MpegVersion`](./types/MpegVersion.md)、[`Mp3FrameHeader`](./Mp3FrameHeader.md)、[`Mp3BitReader`](./Mp3BitIo.md)

## 関数一覧（11 件）

| アンカー | 定義元 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse_side_info` | `side_info.rs` | `CodecResult<Mp3SideInfo>` | MPEG-1 / LSF サイド情報解析 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#parse_side_info) |
| `decode_scalefactors_mpeg1` | `side_info.rs` | `usize` | MPEG-1 スケールファクタ復号 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_scalefactors_mpeg1) |
| `decode_scalefactors_lsf` | `side_info.rs` | `usize` | LSF スケールファクタ・IS マーカー復号 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_scalefactors_lsf) |
| `decode_big_values_pair` | `huffman.rs` | `CodecResult<(i32, i32)>` | Table 0..31 Big-values 1 ペア復号 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_big_values_pair) |
| `decode_count1_quad` | `huffman.rs` | `Option<[i32; 4]>` | Count1 Table A / B 4 値組復号 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_count1_quad) |
| `compute_region_bounds` | `huffman.rs` | `(usize, usize)` | Big-values Region 境界 `(r1, r2)` 算出 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#compute_region_bounds) |
| `requantize_sample` | `requant.rs` | `f32` | 0 ULP 単一サンプル逆量子化 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#requantize_sample) |
| `requantize_channel` | `requant.rs` | `()` | 576 量子化値の一括逆量子化 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#requantize_channel) |
| `reorder_short_block` | `requant.rs` | `()` | Short / Mixed ブロックの 3 窓インターリーブ並べ替え | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#reorder_short_block) |
| `apply_joint_stereo` | `requant.rs` | `()` | MS Stereo および Intensity Stereo 適用 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#apply_joint_stereo) |
| `apply_alias_reduction` | `requant.rs` | `()` | Table B.9 アンチエイリアスバタフライ適用 | [例](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#apply_alias_reduction) |

## 関数詳細

### parse_side_info

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#parse_side_info)

```rust
pub fn parse_side_info(header: &Mp3FrameHeader, bytes: &[u8]) -> CodecResult<Mp3SideInfo>
```

MPEG-1（17 / 32 バイト）および LSF（9 / 17 バイト）サイド情報を解析します。`bytes.len() < header.side_info_bytes()` は `CodecErrorKind::UnexpectedEof`、`big_values > 288` や `window_switching_flag && block_type == 0` は `CodecErrorKind::CorruptData`、途中ビット不足は `CodecErrorKind::CorruptHeader` を返します。

### decode_scalefactors_mpeg1

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_scalefactors_mpeg1)

```rust
pub fn decode_scalefactors_mpeg1(
    br: &mut Mp3BitReader<'_>,
    gr: &GranuleInfo,
    scfsi: &[bool; 4],
    granule_idx: usize,
    end_bit: usize,
    sf: &mut ScaleFactors,
) -> usize
```

MPEG-1 スケールファクタ（Long `scfsi` 共有・Short・Mixed）を復号し、消費ビット数（`part2_length`）を返します。

### decode_scalefactors_lsf

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_scalefactors_lsf)

```rust
pub fn decode_scalefactors_lsf(
    br: &mut Mp3BitReader<'_>,
    gr: &GranuleInfo,
    is_intensity_right: bool,
    end_bit: usize,
    sf: &mut ScaleFactors,
) -> usize
```

ISO/IEC 13818-3 §2.4.3.2 の LSF スケールファクタと Intensity Stereo 不正位置マーカー（`illegal_is_long` / `illegal_is_short`）・`implicit_preflag`・`is_scale` を復号し、消費ビット数を返します。

### decode_big_values_pair

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_big_values_pair)

```rust
pub fn decode_big_values_pair(
    br: &mut Mp3BitReader<'_>,
    table_num: usize,
    end_bit: usize,
) -> CodecResult<(i32, i32)>
```

Table 0..31 で Big-values の 1 ペア `(x, y)` を復号します（`linbits` と符号ビット処理を含む）。木深度 32 超過・テーブル参照範囲外・`end_bit` 超過は `CodecErrorKind::CorruptData` を返します。

### decode_count1_quad

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#decode_count1_quad)

```rust
pub fn decode_count1_quad(
    br: &mut Mp3BitReader<'_>,
    use_table_b: bool,
    end_bit: usize,
) -> Option<[i32; 4]>
```

Count1 領域の 4 値組 `(v, w, x, y)` を Table A（6-bit LUT）または Table B（4-bit 反転）で復号します。終端到達またはビット不足時は `None` を返します。

### compute_region_bounds

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#compute_region_bounds)

```rust
pub fn compute_region_bounds(
    gr: &GranuleInfo,
    sr_idx: usize,
    version: MpegVersion,
) -> (usize, usize)
```

全 9 サンプルレートで Big-values Region 境界 `(r1, r2)` を算出します。無効な `sr_idx` の場合は `(576, 576)` を返します。

### requantize_sample

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#requantize_sample)

```rust
pub fn requantize_sample(v: i32, exp_q: i32) -> f32
```

`dotrs::System::MathF::cbrt` と `MathF::exp2` のみを用い、`sign(v) * |v|^(4/3) * 2^(exp_q / 4)` を 0 ULP で逆量子化します。`v == 0` は `0.0` を返します。

### requantize_channel

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#requantize_channel)

```rust
pub fn requantize_channel(
    gr: &GranuleInfo,
    sf: &ScaleFactors,
    is_spec: &[i32; 576],
    sr_idx: usize,
    version: MpegVersion,
    out_xr: &mut [f32; 576],
)
```

1 グラニュール × 1 チャンネルの全 576 量子化値を逆量子化します。Long / Short / Mixed、`PRETAB`・`implicit_preflag`・`subblock_gain` を反映します。

### reorder_short_block

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#reorder_short_block)

```rust
pub fn reorder_short_block(
    xr: &mut [f32; 576],
    mixed_block_flag: bool,
    sr_idx: usize,
    version: MpegVersion,
)
```

Short / Mixed ブロックのスペクトルを `(sfb, win, i)` 順から 3 窓インターリーブ順 `(sfb, i, win)` へ並べ替えます。

### apply_joint_stereo

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#apply_joint_stereo)

```rust
pub fn apply_joint_stereo(
    header: &Mp3FrameHeader,
    gr_right: &GranuleInfo,
    sf_right: &ScaleFactors,
    rzero_right: usize,
    sr_idx: usize,
    left: &mut [f32; 576],
    right: &mut [f32; 576],
)
```

Reordering 前の左右スペクトルへ MS Stereo および Intensity Stereo（MPEG-1 比率表 / LSF `MathF::exp2` 減衰）を適用します。

### apply_alias_reduction

[コード例を見る](../../examples/codec_mp3/Mp3HuffmanAndRequant.md#apply_alias_reduction)

```rust
pub fn apply_alias_reduction(
    xr: &mut [f32; 576],
    block_type: u8,
    mixed_block_flag: bool,
    sr_idx: usize,
    version: MpegVersion,
)
```

ISO/IEC 11172-3 Annex B Table B.9 のアンチエイリアスバタフライを Long 領域の隣接サブバンド境界へ適用します。非 Mixed の Short ブロックでは何もしません。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3HuffmanAndRequant.md)
- [Mp3SideInfo](./types/Mp3SideInfo.md)
- [Mp3BitIo](./Mp3BitIo.md)
- [Mp3SynthAndTables](./Mp3SynthAndTables.md)
- [MpegVersion](./types/MpegVersion.md)
