[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisMdctAndWindow ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisMdctAndWindow.md)

# VorbisMdctAndWindow

全 3 環境（Windows / glibc / musl）で FMA 非依存・0 ULP 決定論動作を保証する高速 `O(N log N)` MDCT / IMDCT エンジン、長短スロープ窓、Overlap-Add 状態、過渡検出器および定義式参照実装（計 9 シンボル）を提供します。

- **収録公開シンボル（9 件）**: `VorbisImdct`, `VorbisMdct`, `VorbisWindow`, `VorbisOverlapState`, `apply_vorbis_hybrid_window`, `compute_vorbis_window_slope`, `detect_transient_in_window`, `forward_mdct_reference_f32`, `imdct_reference_f32`
- **公開パス**: `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`

## 型定義とトレイト実装

```rust
#[derive(Clone, Debug)]
pub struct VorbisImdct { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug)]
pub struct VorbisMdct { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug)]
pub struct VorbisWindow { /* 内部フィールド非公開 */ }

#[derive(Clone, Debug)]
pub struct VorbisOverlapState { /* 内部フィールド非公開 */ }
```

対応ブロック長 `N` は `64, 128, 256, 512, 1024, 2048, 4096, 8192`（2 のべき乗）です。

## 公開 API 一覧

| 名前 | 所属 | 戻り値型 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `VorbisImdct` | `CodecResult<Self>` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_create) |
| `block_size` | `VorbisImdct` | `usize` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_block_size) |
| `transform` | `VorbisImdct` | `()` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_transform) |
| `create` | `VorbisMdct` | `CodecResult<Self>` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_create) |
| `block_size` | `VorbisMdct` | `usize` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_block_size) |
| `transform` | `VorbisMdct` | `()` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_transform) |
| `new` | `VorbisWindow` | `Self` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_new) |
| `left_slope` | `VorbisWindow` | `&[f32]` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_left_slope) |
| `blocksize_0` | `VorbisWindow` | `usize` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_blocksize_0) |
| `blocksize_1` | `VorbisWindow` | `usize` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_blocksize_1) |
| `new` | `VorbisOverlapState` | `Self` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_new) |
| `reset` | `VorbisOverlapState` | `()` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_reset) |
| `has_prev` | `VorbisOverlapState` | `bool` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_has_prev) |
| `frames_for_block` | `VorbisOverlapState` | `usize` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_frames_for_block) |
| `overlap_add` | `VorbisOverlapState` | `usize` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_overlap_add) |
| `apply_vorbis_hybrid_window` | 自由関数 | `()` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#apply_vorbis_hybrid_window) |
| `compute_vorbis_window_slope` | 自由関数 | `Vec<f32>` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#compute_vorbis_window_slope) |
| `detect_transient_in_window` | 自由関数 | `bool` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#detect_transient_in_window) |
| `forward_mdct_reference_f32` | 自由関数 | `()` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#forward_mdct_reference_f32) |
| `imdct_reference_f32` | 自由関数 | `()` | [例](../../examples/codec_vorbis/VorbisMdctAndWindow.md#imdct_reference_f32) |

## API 詳細

### vorbisimdct_create

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_create)

```rust
pub fn create(block_size: usize) -> CodecResult<Self>
```

指定ブロック長 `N`（`64..=8192` の 2 のべき乗）向けに回転因子およびビット反転表を事前計算して `VorbisImdct` を構築します。範囲外または非 2 のべき乗は `InvalidParameter` を返します。

### vorbisimdct_block_size

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_block_size)

```rust
pub const fn block_size(&self) -> usize
```

対象ブロック長 `N` を返します。

### vorbisimdct_transform

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_transform)

```rust
pub fn transform(
    &self,
    spectrum: &[f32],
    work_re: &mut [f32],
    work_im: &mut [f32],
    work_c: &mut [f32],
    out_y: &mut [f32],
)
```

ヒープ確保ゼロで IMDCT を実行し、`out_y` の先頭 `N` 要素へ時間領域波形を出力します。必要バッファ長は `spectrum >= N/2`・`work_re >= N/4`・`work_im >= N/4`・`work_c >= N/2`・`out_y >= N` です。いずれかが不足している場合は無処理で戻ります。

### vorbismdct_create

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_create)

```rust
pub fn create(block_size: usize) -> CodecResult<Self>
```

`VorbisImdct` の厳密転置に `1 / (N / 4)` 正規化を乗じた高速順方向 MDCT エンジンを構築します。`N` は `64..=8192` の 2 のべき乗です。

### vorbismdct_block_size

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_block_size)

```rust
pub const fn block_size(&self) -> usize
```

対象ブロック長 `N` を返します。

### vorbismdct_transform

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_transform)

```rust
pub fn transform(
    &self,
    windowed_time: &[f32],
    work_re: &mut [f32],
    work_im: &mut [f32],
    work_c: &mut [f32],
    out_spec: &mut [f32],
)
```

ヒープ確保ゼロで順方向 MDCT を実行し、`out_spec` の先頭 `N/2` 要素へ周波数スペクトルを出力します。必要バッファ長は `windowed_time >= N`・`work_re >= N/4`・`work_im >= N/4`・`work_c >= N/2`・`out_spec >= N/2` です。

### vorbiswindow_new

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_new)

```rust
pub fn new(blocksize_0: u16, blocksize_1: u16) -> Self
```

短・長 2 組のスロープ半窓テーブルを事前計算した `VorbisWindow` を構築します。

### vorbiswindow_left_slope

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_left_slope)

```rust
pub fn left_slope(&self, is_long: bool) -> &[f32]
```

`is_long` が `true` の場合は長ブロック、それ以外は短ブロックの左半窓スロープテーブル参照を返します。

### vorbiswindow_blocksize_0

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_blocksize_0)

```rust
pub const fn blocksize_0(&self) -> usize
```

短ブロックサイズを返します。

### vorbiswindow_blocksize_1

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_blocksize_1)

```rust
pub const fn blocksize_1(&self) -> usize
```

長ブロックサイズを返します。

### vorbisoverlapstate_new

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_new)

```rust
pub fn new(channels: usize, blocksize_1: u16) -> Self
```

短→短・長→長・短→長・長→短の 4 遷移に対応する Overlap-Add 状態を初期化します。

### vorbisoverlapstate_reset

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_reset)

```rust
pub fn reset(&mut self)
```

保持中の前ブロック波形と遷移フラグを破棄し、シーク後などの初期状態へ戻します。

### vorbisoverlapstate_has_prev

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_has_prev)

```rust
pub const fn has_prev(&self) -> bool
```

直前の IMDCT ブロックが保持されている場合に `true` を返します。

### vorbisoverlapstate_frames_for_block

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_frames_for_block)

```rust
pub const fn frames_for_block(&self, curr_blocksize: u16) -> usize
```

前ブロックが存在しない場合は `0`、存在する場合は `(prev_blocksize + curr_blocksize) / 4` を返します。

### vorbisoverlapstate_overlap_add

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_overlap_add)

```rust
pub fn overlap_add(
    &mut self,
    window: &VorbisWindow,
    curr_blocksize: u16,
    curr_imdct: &[Vec<f32>],
    out_interleaved: &mut Vec<f32>,
) -> usize
```

前ブロックの右半分と現在ブロックの左半分をスロープ窓で重ね合わせ、`out_interleaved` へ出力したフレーム数を返します。初回ブロックは右半分保存のみで `0` を返します。出力サンプルには `sanitize_f32` が適用されます。

### apply_vorbis_hybrid_window

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#apply_vorbis_hybrid_window)

```rust
pub fn apply_vorbis_hybrid_window(
    window: &VorbisWindow,
    curr_long: bool,
    prev_long: bool,
    next_long: bool,
    time_in: &[f32],
    windowed_out: &mut [f32],
)
```

前後ブロック長に応じた 4 形状ハイブリッド Vorbis スロープ窓を適用します。`time_in` または `windowed_out` が必要長に満たない場合は無処理で戻ります。

### compute_vorbis_window_slope

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#compute_vorbis_window_slope)

```rust
pub fn compute_vorbis_window_slope(half_n: usize) -> Vec<f32>
```

Vorbis I 仕様 §1.3.2.2 のスロープ半窓 `sin(pi/2 * sin^2(pi * (i + 0.5) / (2 * half_n)))` を長さ `half_n` で算出します。

### detect_transient_in_window

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#detect_transient_in_window)

```rust
pub fn detect_transient_in_window(ch_slices: &[&[f32]], len: usize) -> bool
```

64 サンプルサブブロック単位でエネルギー急増および高域インパルス過渡を検出します。`len < 128` または `ch_slices` が空の場合は `false` を返します。

### forward_mdct_reference_f32

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#forward_mdct_reference_f32)

```rust
pub fn forward_mdct_reference_f32(windowed_time: &[f32], out_spec: &mut [f32])
```

定義式直接計算による順方向 MDCT（`4 / N` スケール、単体数学検証用）です。高速実装 `VorbisMdct` との突合検証に使用します。

### imdct_reference_f32

[コード例を見る](../../examples/codec_vorbis/VorbisMdctAndWindow.md#imdct_reference_f32)

```rust
pub fn imdct_reference_f32(spectrum: &[f32], out_time: &mut [f32])
```

定義式直接計算による逆 MDCT（単体数学検証用）です。出力が `-0.0` の場合は `+0.0` へ正規化されます。
