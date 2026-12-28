[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisFloorResidueCoupling ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md)

# VorbisFloorResidueCoupling

Floor 1 包絡フィッティング・予測差分符号化・線形／線分補間、Square-Polar ステレオ結合／逆結合、Residue 多段 2D Lattice VQ 符号化、カノニカル符号語割当、および 3 種のヘッダパケット生成関数群（計 15 シンボル）を提供します。

- **収録公開シンボル（15 件）**: `Floor1Encoder`, `ResidueEncoder`, `FLOOR1_INVERSE_DB_TABLE`, `floor1_fold_delta`, `floor1_quantize_amp_ceil`, `floor1_render_line`, `floor1_render_point`, `encode_residue_packet`, `vorbis_stereo_couple`, `vorbis_stereo_decouple`, `assign_canonical_codes_msb`, `build_comment_packet`, `build_encoder_codebooks`, `build_ident_packet`, `build_setup_packet`
- **公開パス**: `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisFloor1`](./types/VorbisFloorTypes.md) / [`EncCodebook`](./types/VorbisCodebook.md) / [`VorbisEncodeOptions`](./types/VorbisEncodeOptions.md) / [`VorbisIdentHeader`](./types/VorbisIdentAndSetup.md) / [`VorbisComment`](./types/VorbisCommentAndLoop.md)

## 型定義・定数概要

```rust
#[derive(Clone, Debug)]
pub struct Floor1Encoder { /* 内部フィールド非公開 */ }

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct ResidueEncoder { /* 内部フィールド非公開 */ }

pub const FLOOR1_INVERSE_DB_TABLE: [f32; 256] = /* 定義元 floor1_table.rs を参照 */;
```

## 公開 API 一覧

| 名前 | 所属 | 戻り値型 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Floor1Encoder` | `CodecResult<Self>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_create) |
| `values` | `Floor1Encoder` | `usize` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_values) |
| `decoder_model` | `Floor1Encoder` | `&VorbisFloor1` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_decoder_model) |
| `write_to_setup` | `Floor1Encoder` | `()` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_write_to_setup) |
| `fit_and_encode` | `Floor1Encoder` | `CodecResult<bool>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_fit_and_encode) |
| `new` | `ResidueEncoder` | `Self` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_new) |
| `is_type2` | `ResidueEncoder` | `bool` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_is_type2) |
| `write_to_setup` | `ResidueEncoder` | `()` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_write_to_setup) |
| `FLOOR1_INVERSE_DB_TABLE` | 定数 | `[f32; 256]` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_inverse_db_table) |
| `floor1_fold_delta` | 自由関数 | `i32` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_fold_delta) |
| `floor1_quantize_amp_ceil` | 自由関数 | `i32` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_quantize_amp_ceil) |
| `floor1_render_line` | 自由関数 | `()` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_render_line) |
| `floor1_render_point` | 自由関数 | `i32` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_render_point) |
| `encode_residue_packet` | 自由関数 | `CodecResult<()>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#encode_residue_packet) |
| `vorbis_stereo_couple` | 自由関数 | `(f32, f32)` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#vorbis_stereo_couple) |
| `vorbis_stereo_decouple` | 自由関数 | `(f32, f32)` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#vorbis_stereo_decouple) |
| `assign_canonical_codes_msb` | 自由関数 | `CodecResult<Vec<u32>>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#assign_canonical_codes_msb) |
| `build_comment_packet` | 自由関数 | `CodecResult<(Vec<u8>, VorbisComment)>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_comment_packet) |
| `build_encoder_codebooks` | 自由関数 | `CodecResult<[EncCodebook; VORBIS_ENC_CODEBOOK_COUNT]>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_encoder_codebooks) |
| `build_ident_packet` | 自由関数 | `(Vec<u8>, VorbisIdentHeader)` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_ident_packet) |
| `build_setup_packet` | 自由関数 | `Vec<u8>` | [例](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_setup_packet) |

## API 詳細

### floor1encoder_create

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_create)

```rust
pub fn create(half_n: usize, sample_rate: u32) -> CodecResult<Self>
```

半ブロック長 `half_n`（`32..=4096` の 2 のべき乗）とサンプルレートに基づき、Bark 尺度で配置した Floor 1 エンコーダを構築します。

### floor1encoder_values

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_values)

```rust
pub fn values(&self) -> usize
```

配置された X 座標ポスト総数を返します。

### floor1encoder_decoder_model

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_decoder_model)

```rust
pub const fn decoder_model(&self) -> &VorbisFloor1
```

エンコーダが内部で共有するデコーダ再現用 [`VorbisFloor1`](./types/VorbisFloorTypes.md) モデル参照を返します。

### floor1encoder_write_to_setup

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_write_to_setup)

```rust
pub fn write_to_setup(&self, bw: &mut VorbisBitWriter)
```

Setup パケット（Packet 3）へこの Floor 1 定義を書き出します。

### floor1encoder_fit_and_encode

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1encoder_fit_and_encode)

```rust
pub fn fit_and_encode(
    &self,
    bw: &mut VorbisBitWriter,
    cb_delta: &EncCodebook,
    spectrum: &[f32],
    out_floor: &mut [f32],
    scratch_db: &mut [u8],
) -> CodecResult<bool>
```

スペクトル包絡をフィッティングして予測差分符号化し、デコーダ再現曲線を `out_floor` に確定します。完全無音時は `nonzero = 0` を書き出して `Ok(false)` を返します。非無音時は最大 4 反復の近傍ポスト引き上げを行って残差飽和を抑制します。

### residueencoder_new

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_new)

```rust
pub const fn new(channels: usize, half_n: usize) -> Self
```

チャンネル数と半ブロック長 `half_n` から Residue 設定を構築します。`channels == 2` のときは `Type 2`（`end = half_n * 2`）、それ以外は `Type 1`（`end = half_n`）を選択します。

### residueencoder_is_type2

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_is_type2)

```rust
pub const fn is_type2(&self) -> bool
```

`Type 2`（インターリーブ結合）設定である場合に `true` を返します。

### residueencoder_write_to_setup

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#residueencoder_write_to_setup)

```rust
pub fn write_to_setup(&self, bw: &mut VorbisBitWriter)
```

Setup ヘッダ（Vorbis I §8.6.1）へ 4 クラス cascade `[0b000, 0b001, 0b011, 0b111]`、パーティションサイズ `RESIDUE_ENC_PARTITION_SIZE = 16` の Residue 定義を書き出します。

### floor1_inverse_db_table

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_inverse_db_table)

```rust
pub const FLOOR1_INVERSE_DB_TABLE: [f32; 256]
```

Xiph.Org Vorbis I 仕様 §10.1 の 256 段階逆 dB 線形変換テーブルです。

- **要素型・要素数**: `f32` 型 256 要素の単調増加テーブル
- **先頭値（インデックス 0）**: `1.0649863e-07_f32`
- **末尾値（インデックス 255）**: `1.0_f32`
- **実定義ファイル**: `crates/dotrs-audio-codec/src/vorbis/floor1_table.rs`（`floor1.rs` から再公開）

### floor1_fold_delta

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_fold_delta)

```rust
pub const fn floor1_fold_delta(range: i32, predicted: i32, target_y: i32) -> i32
```

`VorbisFloor1::synthesize_from_post_y` のアンフォールド処理に対する厳密逆写像として、予測差分 `delta` を全単射フォールドします。

### floor1_quantize_amp_ceil

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_quantize_amp_ceil)

```rust
pub fn floor1_quantize_amp_ceil(amp: f32) -> i32
```

`FLOOR1_INVERSE_DB_TABLE` 上で `val >= amp` を満たす最小インデックス（`0..=255`）を二分探索で返します。非有限値または `<= 0.0` は `0` を返します。

### floor1_render_line

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_render_line)

```rust
pub fn floor1_render_line(n: usize, x0: i32, y0: i32, x1: i32, y1: i32, out_db: &mut [u8])
```

Vorbis I 仕様 §9.2.5 の Bresenham 整数線分補間です。`0 <= x < n` の区間のみ `out_db` へ `[0, 255]` クランプ済み dB インデックスを書き込みます。

### floor1_render_point

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#floor1_render_point)

```rust
pub const fn floor1_render_point(x0: i32, y0: i32, x1: i32, y1: i32, x: i32) -> i32
```

Vorbis I 仕様 §9.2.4 の厳密整数線形補間です。`x1 == x0` のときは `y0` を返します。

### encode_residue_packet

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#encode_residue_packet)

```rust
pub fn encode_residue_packet(
    bw: &mut VorbisBitWriter,
    books: &[EncCodebook; VORBIS_ENC_CODEBOOK_COUNT],
    res_cfg: &ResidueEncoder,
    channels: usize,
    half_n: usize,
    quality: f32,
    specs: &[Vec<f32>],
    floors: &[Vec<f32>],
    floor_used: &[bool],
) -> CodecResult<()>
```

Floor 除算（`[-4.0, 4.0]` クランプ）、Square-Polar ステレオ結合（Type 2 時）、および品質に応じた多段 2D Lattice VQ 符号化をビットライターへ書き出します。

### vorbis_stereo_couple

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#vorbis_stereo_couple)

```rust
pub fn vorbis_stereo_couple(l: f32, r: f32) -> (f32, f32)
```

Vorbis I 仕様 §4.3.4 / §4.3.5 に基づく Square-Polar ステレオ順結合 `(L, R) -> (M, A)` です。`vorbis_stereo_decouple` の 4 象限・軸上を含む厳密逆写像です。

### vorbis_stereo_decouple

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#vorbis_stereo_decouple)

```rust
pub fn vorbis_stereo_decouple(m: f32, a: f32) -> (f32, f32)
```

Vorbis I 仕様 §4.3.5 に基づく Square-Polar ステレオ逆結合 `(M, A) -> (L, R)` です。

### assign_canonical_codes_msb

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#assign_canonical_codes_msb)

```rust
pub fn assign_canonical_codes_msb(lengths: &[u8]) -> CodecResult<Vec<u32>>
```

Vorbis I 仕様 §3.2.1 の空きプレフィックス割当規則で MSB-first カノニカル符号語を生成します。符号長が 32 を超える場合、単一エントリの符号長が 1 でない場合、または Kraft 不一致（過剰割当／未完）の場合は `Err(CodecError)` を返します。

### build_comment_packet

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_comment_packet)

```rust
pub fn build_comment_packet(
    options: &VorbisEncodeOptions,
) -> CodecResult<(Vec<u8>, VorbisComment)>
```

Packet 2（Vorbis Comment）を生成します。ベンダ文字列・ユーザーコメント・`LOOPSTART` / `LOOPLENGTH` / `LOOPEND` 自動付与とクォータ検証を行います。

### build_encoder_codebooks

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_encoder_codebooks)

```rust
pub fn build_encoder_codebooks() -> CodecResult<[EncCodebook; VORBIS_ENC_CODEBOOK_COUNT]>
```

Book 0（Floor 1 予測差分）から Book 4（Fine Lattice VQ）までの全 5 個の完全ハフマン木コードブックを生成します。

### build_ident_packet

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_ident_packet)

```rust
pub fn build_ident_packet(
    channels: u8,
    sample_rate: u32,
    blocksize_0: u16,
    blocksize_1: u16,
    nominal_bitrate: i32,
) -> (Vec<u8>, VorbisIdentHeader)
```

Packet 1（固定 30 バイトの Identification ヘッダ）と対応する [`VorbisIdentHeader`](./types/VorbisIdentAndSetup.md) を生成します。

### build_setup_packet

[コード例を見る](../../examples/codec_vorbis/VorbisFloorResidueCoupling.md#build_setup_packet)

```rust
pub fn build_setup_packet(
    channels: u8,
    is_hybrid: bool,
    codebooks: &[EncCodebook; VORBIS_ENC_CODEBOOK_COUNT],
    floor_short: &Floor1Encoder,
    floor_long: &Floor1Encoder,
    res_short: &ResidueEncoder,
    res_long: &ResidueEncoder,
) -> Vec<u8>
```

Packet 3（Setup ヘッダ）を生成します。ハイブリッド時は短長 2 モード、固定長時は 1 モードを構成し、2 チャンネル時は Square-Polar 結合ステップを含めます。
