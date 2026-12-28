[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisMdctAndWindow ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisMdctAndWindow.md)

# VorbisMdctAndWindow コード例

## vorbisimdct_create

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_create)

```rust
use dotrs_audio::codec::{CodecResult, VorbisImdct};

pub fn build_imdct() -> CodecResult<usize> {
    let imdct = VorbisImdct::create(256)?;
    Ok(imdct.block_size())
}
```

## vorbisimdct_block_size

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_block_size)

```rust
use dotrs_audio::codec::{CodecResult, VorbisImdct};

pub fn get_imdct_size() -> CodecResult<usize> {
    let imdct = VorbisImdct::create(1_024)?;
    Ok(imdct.block_size())
}
```

## vorbisimdct_transform

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisimdct_transform)

```rust
use alloc::vec;
use dotrs_audio::codec::{CodecResult, VorbisImdct};

pub fn run_imdct(spectrum: &[f32]) -> CodecResult<f32> {
    let n = 256usize;
    let imdct = VorbisImdct::create(n)?;
    let mut work_re = vec![0.0_f32; n / 4];
    let mut work_im = vec![0.0_f32; n / 4];
    let mut work_c = vec![0.0_f32; n / 2];
    let mut out_y = vec![0.0_f32; n];
    imdct.transform(spectrum, &mut work_re, &mut work_im, &mut work_c, &mut out_y);
    Ok(out_y.first().copied().unwrap_or(0.0_f32))
}
```

## vorbismdct_create

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_create)

```rust
use dotrs_audio::codec::{CodecResult, VorbisMdct};

pub fn build_mdct() -> CodecResult<usize> {
    let mdct = VorbisMdct::create(256)?;
    Ok(mdct.block_size())
}
```

## vorbismdct_block_size

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_block_size)

```rust
use dotrs_audio::codec::{CodecResult, VorbisMdct};

pub fn get_mdct_size() -> CodecResult<usize> {
    let mdct = VorbisMdct::create(2_048)?;
    Ok(mdct.block_size())
}
```

## vorbismdct_transform

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbismdct_transform)

```rust
use alloc::vec;
use dotrs_audio::codec::{CodecResult, VorbisMdct};

pub fn run_mdct(windowed_time: &[f32]) -> CodecResult<f32> {
    let n = 256usize;
    let mdct = VorbisMdct::create(n)?;
    let mut work_re = vec![0.0_f32; n / 4];
    let mut work_im = vec![0.0_f32; n / 4];
    let mut work_c = vec![0.0_f32; n / 2];
    let mut out_spec = vec![0.0_f32; n / 2];
    mdct.transform(windowed_time, &mut work_re, &mut work_im, &mut work_c, &mut out_spec);
    Ok(out_spec.first().copied().unwrap_or(0.0_f32))
}
```

## vorbiswindow_new

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_new)

```rust
use dotrs_audio::codec::VorbisWindow;

pub fn build_window() -> (usize, usize) {
    let win = VorbisWindow::new(256, 2_048);
    (win.blocksize_0(), win.blocksize_1())
}
```

## vorbiswindow_left_slope

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_left_slope)

```rust
use dotrs_audio::codec::VorbisWindow;

pub fn long_slope_len() -> usize {
    let win = VorbisWindow::new(256, 2_048);
    win.left_slope(true).len()
}
```

## vorbiswindow_blocksize_0

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_blocksize_0)

```rust
use dotrs_audio::codec::VorbisWindow;

pub fn short_size() -> usize {
    VorbisWindow::new(256, 2_048).blocksize_0()
}
```

## vorbiswindow_blocksize_1

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbiswindow_blocksize_1)

```rust
use dotrs_audio::codec::VorbisWindow;

pub fn long_size() -> usize {
    VorbisWindow::new(256, 2_048).blocksize_1()
}
```

## vorbisoverlapstate_new

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_new)

```rust
use dotrs_audio::codec::VorbisOverlapState;

pub fn init_overlap() -> bool {
    let state = VorbisOverlapState::new(2, 2_048);
    state.has_prev()
}
```

## vorbisoverlapstate_reset

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_reset)

```rust
use dotrs_audio::codec::VorbisOverlapState;

pub fn reset_overlap() -> bool {
    let mut state = VorbisOverlapState::new(2, 2_048);
    state.reset();
    state.has_prev()
}
```

## vorbisoverlapstate_has_prev

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_has_prev)

```rust
use dotrs_audio::codec::VorbisOverlapState;

pub fn check_prev(state: &VorbisOverlapState) -> bool {
    state.has_prev()
}
```

## vorbisoverlapstate_frames_for_block

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_frames_for_block)

```rust
use dotrs_audio::codec::VorbisOverlapState;

pub fn expected_frames(state: &VorbisOverlapState) -> usize {
    state.frames_for_block(256)
}
```

## vorbisoverlapstate_overlap_add

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#vorbisoverlapstate_overlap_add)

```rust
use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{VorbisOverlapState, VorbisWindow};

pub fn push_block() -> usize {
    let win = VorbisWindow::new(256, 2_048);
    let mut state = VorbisOverlapState::new(1, 2_048);
    let curr = vec![vec![0.0_f32; 256]];
    let mut out = Vec::new();
    let _first = state.overlap_add(&win, 256, &curr, &mut out);
    state.overlap_add(&win, 256, &curr, &mut out)
}
```

## apply_vorbis_hybrid_window

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#apply_vorbis_hybrid_window)

```rust
use alloc::vec;
use dotrs_audio::codec::{VorbisWindow, apply_vorbis_hybrid_window};

pub fn window_long_block(time_in: &[f32]) -> f32 {
    let win = VorbisWindow::new(256, 2_048);
    let mut out = vec![0.0_f32; 2_048];
    apply_vorbis_hybrid_window(&win, true, false, true, time_in, &mut out);
    out.first().copied().unwrap_or(0.0_f32)
}
```

## compute_vorbis_window_slope

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#compute_vorbis_window_slope)

```rust
use dotrs_audio::codec::compute_vorbis_window_slope;

pub fn slope_midpoint() -> f32 {
    let slope = compute_vorbis_window_slope(128);
    slope.get(64).copied().unwrap_or(0.0_f32)
}
```

## detect_transient_in_window

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#detect_transient_in_window)

```rust
use dotrs_audio::codec::detect_transient_in_window;

pub fn has_attack(ch0: &[f32], ch1: &[f32]) -> bool {
    let slices = [ch0, ch1];
    detect_transient_in_window(&slices, ch0.len().min(ch1.len()))
}
```

## forward_mdct_reference_f32

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#forward_mdct_reference_f32)

```rust
use alloc::vec;
use dotrs_audio::codec::forward_mdct_reference_f32;

pub fn ref_mdct(windowed: &[f32]) -> f32 {
    let mut spec = vec![0.0_f32; windowed.len() / 2];
    forward_mdct_reference_f32(windowed, &mut spec);
    spec.first().copied().unwrap_or(0.0_f32)
}
```

## imdct_reference_f32

[仕様を見る](../../docs/codec_vorbis/VorbisMdctAndWindow.md#imdct_reference_f32)

```rust
use alloc::vec;
use dotrs_audio::codec::imdct_reference_f32;

pub fn ref_imdct(spectrum: &[f32]) -> f32 {
    let mut out = vec![0.0_f32; spectrum.len().saturating_mul(2)];
    imdct_reference_f32(spectrum, &mut out);
    out.first().copied().unwrap_or(0.0_f32)
}
```
