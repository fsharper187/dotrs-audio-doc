[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3SynthAndTables ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3SynthAndTables.md)

# Mp3SynthAndTables

IMDCT・32 帯域ポリフェーズ合成フィルタバンク、0 ULP 決定論テーブル構造体 `Mp3SynthTables`、Table B.7 ハフマン定数群、周波数バンド境界・LSF パーティション・アンチエイリアス係数定数群、およびテーブル参照ヘルパー関数群（計 28 シンボル）を提供します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/{synth,synth_tables,huffman_tables,tables}.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`
- **関連補助型：** [`Mp3ChannelSynthState`](./types/Mp3ChannelSynthState.md)、[`MpegVersion`](./types/MpegVersion.md)

## 構造体 `Mp3SynthTables`（1 件）

```rust
pub struct Mp3SynthTables {
    pub cos36: [[f32; 18]; 36],
    pub cos12: [[f32; 6]; 12],
    pub win_long: [[f32; 36]; 3],
    pub win_short: [f32; 12],
    pub poly_cos: [[f32; 32]; 64],
    pub synth_d: [f32; 512],
}
```

- トレイト派生：なし。

| フィールド | 型 | 用途 |
| :--- | :--- | :--- |
| `cos36` | `[[f32; 18]; 36]` | 36 点 IMDCT 余弦行列（行 `i = 0..36`・列 `k = 0..18`）。 |
| `cos12` | `[[f32; 6]; 12]` | 12 点 IMDCT 余弦行列（行 `i = 0..12`・列 `k = 0..6`）。 |
| `win_long` | `[[f32; 36]; 3]` | ブロックタイプ 0/1/3 用 36 サンプル窓（0: Normal Long, 1: Start, 2: Stop）。 |
| `win_short` | `[f32; 12]` | Short ブロック（Type 2）用 12 サンプル正弦窓。 |
| `poly_cos` | `[[f32; 32]; 64]` | 64×32 ポリフェーズ合成コサイン行列（行 `i = 0..64`・列 `k = 0..32`）。 |
| `synth_d` | `[f32; 512]` | ISO/IEC 11172-3 Annex B Table B.3 ポリフェーズ合成窓係数 `D`（512 要素）。 |

### mp3synthtables_build

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#mp3synthtables_build)

```rust
pub fn build() -> Box<Self>
```

`dotrs::System::MathF::sin` および `MathF::cos` のみを用いて全テーブルを 0 ULP で決定論的に構築し、`Box<Mp3SynthTables>` で返します。

## 合成関数詳細（6 件）

### synth_window_d

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#synth_window_d)

```rust
pub fn synth_window_d() -> [f32; 512]
```

ISO/IEC 11172-3 Annex B Table B.3 ポリフェーズ合成窓係数 `D`（512 要素）を、内部定数 `D_NUMERATORS_HALF` のミラー展開と `1.0 / 65_536.0` スケーリングで生成します。

### imdct_36_windowed

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#imdct_36_windowed)

```rust
pub fn imdct_36_windowed(
    tables: &Mp3SynthTables,
    input: &[f32; 18],
    win_kind: usize,
    out: &mut [f32; 36],
)
```

36 点 IMDCT と窓掛けを実行します。`win_kind` は `0`（Normal）、`1`（Start）、`2`（Stop）を指定します（範囲外指定時は先頭要素 Normal にフォールバック）。

### imdct_short_windowed

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#imdct_short_windowed)

```rust
pub fn imdct_short_windowed(
    tables: &Mp3SynthTables,
    input: &[f32; 18],
    out: &mut [f32; 36],
)
```

3×12 点 IMDCT（Short Block / Type 2）を 36 サンプル枠のオフセット `6 + 6 * w`（`w = 0, 1, 2`）へ加算合成します。

### hybrid_synthesize_channel

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#hybrid_synthesize_channel)

```rust
pub fn hybrid_synthesize_channel(
    tables: &Mp3SynthTables,
    state: &mut Mp3ChannelSynthState,
    spectrum: &[f32; 576],
    block_type: u8,
    mixed_block_flag: bool,
    mixed_long_subbands: usize,
    out_subbands: &mut [[f32; 32]; 18],
)
```

32 サブバンド分のハイブリッド IMDCT、Overlap-Add（`state.prev_blck` の更新）、および奇数サブバンド・奇数サンプルの周波数反転を実行します。

### polyphase_synth_step

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#polyphase_synth_step)

```rust
pub fn polyphase_synth_step(
    tables: &Mp3SynthTables,
    v_fifo: &mut [f32; 1_024],
    subband_samples: &[f32; 32],
    out_pcm: &mut [f32; 32],
)
```

ISO/IEC 11172-3 Figure A.2 32 帯域ポリフェーズ合成フィルタバンクの 1 ステップを実行し、サニタイズ済みの 32 PCM サンプルを `out_pcm` へ出力します。

### synthesize_granule_channel

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#synthesize_granule_channel)

```rust
pub fn synthesize_granule_channel(
    tables: &Mp3SynthTables,
    state: &mut Mp3ChannelSynthState,
    spectrum: &[f32; 576],
    block_type: u8,
    mixed_block_flag: bool,
    mixed_long_subbands: usize,
    out_pcm: &mut [f32; 576],
    scratch_subbands: &mut Box<[[f32; 32]; 18]>,
)
```

ハイブリッド合成（`hybrid_synthesize_channel`）と 18 ステップのポリフェーズ合成（`polyphase_synth_step`）を連続実行し、1 チャンネル × 1 グラニュール分の 576 PCM サンプルを `out_pcm` へ出力します。

## ハフマンテーブル定数（6 件・定義元 `huffman_tables.rs`）

巨大固定長配列は型・要素数・符号化規則・定義ファイル参照として記載します。

| 定数名 | 型・要素数 | 用途・構造 |
| :--- | :--- | :--- |
| `HUFF_TAB_INDEX` | `[u16; 32]` | Table 0..31 の `HUFF_TABS` 内開始インデックス（Table 4/14 は未使用で `0`、16..=23 は `1460` 共有、24..=31 は `1842` 共有）。要素定義は `crates/dotrs-audio-codec/src/mp3/huffman_tables.rs` の `HUFF_TAB_INDEX` を参照。 |
| `HUFF_LINBITS` | `[u8; 32]` | Table 0..31 の `linbits` 追加ビット幅（Table 0..=15 は `0`、16..=23 は `[1, 2, 3, 4, 6, 8, 10, 13]`、24..=31 は `[4, 5, 6, 7, 8, 9, 11, 13]`）。 |
| `COUNT1_A_HLEN` | `[u8; 16]` | Count1 Table A の各 4 値組（`0..16`）の符号長（`[1, 4, 4, 5, 4, 6, 5, 6, 4, 5, 5, 6, 5, 6, 6, 6]`）。 |
| `COUNT1_A_HCOD` | `[u8; 16]` | Count1 Table A の各 4 値組（`0..16`）の符号語（`[1, 5, 4, 5, 6, 5, 4, 4, 7, 3, 6, 0, 7, 2, 3, 1]`）。 |
| `COUNT1_A_LUT` | `[u8; 64]` | Count1 Table A の 6-bit O(1) 復号表。各要素の上位 4 bit が符号長、下位 4 bit が 4 値組シンボルを表す。要素定義は `crates/dotrs-audio-codec/src/mp3/huffman_tables.rs` の `COUNT1_A_LUT` を参照。 |
| `HUFF_TABS` | `[i16; 2164]` | Table 0..31 のパック済みハフマン復号木（全 2,164 要素）。負値は内部ノード（下位 3 bit が次の先読み幅 `w`、`-(e >> 3)` が表先頭からの相対オフセット）、非負値は葉ノード（上位バイトが消費ビット長、`e & 0x0F` が `x`、`(e >> 4) & 0x0F` が `y`）。要素定義は `crates/dotrs-audio-codec/src/mp3/huffman_tables.rs` の `HUFF_TABS` を参照。 |

## スケールファクタ・周波数バンド・係数テーブル定数（7 件・定義元 `tables.rs`）

| 定数名 | 型・要素数 | 用途・内容 |
| :--- | :--- | :--- |
| `SFB_LONG_BOUNDS` | `[[u16; 23]; 9]` | 全 9 サンプルレート（0:44100, 1:48000, 2:32000, 3:22050, 4:24000, 5:16000, 6:11025, 7:12000, 8:8000 Hz）の Long ブロック `sfb` 累積境界表（最終要素はすべて `576`）。要素定義は `crates/dotrs-audio-codec/src/mp3/tables.rs` の `SFB_LONG_BOUNDS` を参照。 |
| `SFB_SHORT_BOUNDS` | `[[u16; 14]; 9]` | 全 9 サンプルレートの Short ブロック単一窓 `sfb` 累積境界表（最終要素はすべて `192`）。要素定義は `crates/dotrs-audio-codec/src/mp3/tables.rs` の `SFB_SHORT_BOUNDS` を参照。 |
| `SLEN1_MPEG1` | `[u8; 16]` | MPEG-1 `scalefac_compress` から引く `slen1` ビット幅表（`[0, 0, 0, 0, 3, 1, 1, 1, 2, 2, 2, 3, 3, 3, 4, 4]`）。 |
| `SLEN2_MPEG1` | `[u8; 16]` | MPEG-1 `scalefac_compress` から引く `slen2` ビット幅表（`[0, 1, 2, 3, 0, 1, 2, 3, 1, 2, 3, 1, 2, 3, 2, 3]`）。 |
| `PRETAB` | `[u8; 22]` | ISO/IEC 11172-3 プリエンファシステーブル `pretab`（`[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 2, 2, 3, 3, 3, 2, 0]`）。 |
| `NR_OF_SFB_BLOCK` | `[[[u8; 4]; 3]; 6]` | ISO/IEC 13818-3 §2.4.3.2 の LSF スケールファクタパーティション表（1 次元目 `row`: 0..3 通常 / 3..6 Intensity Stereo 右 ch、2 次元目 `block_kind`: 0=Long 合計 21 / 1=Short 非 Mixed 合計 36 / 2=Mixed 合計 33）。要素定義は `crates/dotrs-audio-codec/src/mp3/tables.rs` の `NR_OF_SFB_BLOCK` を参照。 |
| `ALIAS_C` | `[f32; 8]` | ISO/IEC 11172-3 Annex B Table B.9 アンチエイリアス係数（`[-0.6, -0.535, -0.33, -0.185, -0.095, -0.041, -0.0142, -0.0037]`）。 |

## テーブル参照・算出関数詳細（8 件・定義元 `tables.rs`）

### sample_rate_table_index

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#sample_rate_table_index)

```rust
pub const fn sample_rate_table_index(version: MpegVersion, sample_rate: u32) -> Option<usize>
```

MPEG バージョンとサンプルレートの正当な 9 組み合わせをテーブルインデックス `0..=8` へ写像します。非対応の組み合わせは `None` を返します。

### sfb_long_table

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#sfb_long_table)

```rust
pub fn sfb_long_table(sr_idx: usize) -> Option<&'static [u16; 23]>
```

`SFB_LONG_BOUNDS.get(sr_idx)` を返します。

### sfb_short_table

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#sfb_short_table)

```rust
pub fn sfb_short_table(sr_idx: usize) -> Option<&'static [u16; 14]>
```

`SFB_SHORT_BOUNDS.get(sr_idx)` を返します。

### mixed_long_sfb_count

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#mixed_long_sfb_count)

```rust
pub const fn mixed_long_sfb_count(version: MpegVersion) -> usize
```

Mixed ブロックにおける Long 領域の `sfb` 個数（MPEG-1: `8`、MPEG-2 / 2.5: `6`）を返します。

### mixed_long_lines

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#mixed_long_lines)

```rust
pub fn mixed_long_lines(sr_idx: usize, version: MpegVersion) -> usize
```

Mixed ブロックにおける Long 領域の周波数線数（8000 Hz は `72`、その他は `36`）を返します。

### mixed_long_subbands

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#mixed_long_subbands)

```rust
pub fn mixed_long_subbands(sr_idx: usize, version: MpegVersion) -> usize
```

Mixed ブロックにおける Long 領域のサブバンド数（`mixed_long_lines / 18`、8000 Hz は `4`、その他は `2`）を返します。

### alias_cs_ca

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#alias_cs_ca)

```rust
pub fn alias_cs_ca() -> [(f32, f32); 8]
```

`ALIAS_C` と `dotrs::System::MathF::sqrt` からバタフライ係数 `(cs, ca) = (1 / sqrt(1 + c^2), c / sqrt(1 + c^2))` を 0 ULP で決定論生成します。

### mpeg1_is_ratios

[コード例を見る](../../examples/codec_mp3/Mp3SynthAndTables.md#mpeg1_is_ratios)

```rust
pub fn mpeg1_is_ratios() -> [(f32, f32); 7]
```

`dotrs::System::MathF::sin_cos` から MPEG-1 Intensity Stereo 比率ペア `(c_l, c_r)`（`is_pos = 0..=6`）を NaN なしで生成します。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3SynthAndTables.md)
- [Mp3ChannelSynthState](./types/Mp3ChannelSynthState.md)
- [Mp3HuffmanAndRequant](./Mp3HuffmanAndRequant.md)
- [MpegVersion](./types/MpegVersion.md)
