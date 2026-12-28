[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3SynthAndTables ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3SynthAndTables.md)

# Mp3SynthAndTables コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## mp3synthtables_build

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#mp3synthtables_build)

```rust
use alloc::boxed::Box;
use dotrs_audio_codec::Mp3SynthTables;

fn create_synth_tables() -> Box<Mp3SynthTables> {
    Mp3SynthTables::build()
}
```

## hybrid_synthesize_channel

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#hybrid_synthesize_channel)

```rust
use dotrs_audio_codec::{
    Mp3ChannelSynthState, Mp3SynthTables, hybrid_synthesize_channel,
};

fn run_hybrid_long(
    tables: &Mp3SynthTables,
    state: &mut Mp3ChannelSynthState,
    spectrum: &[f32; 576],
    out_subbands: &mut [[f32; 32]; 18],
) {
    hybrid_synthesize_channel(tables, state, spectrum, 0, false, 2, out_subbands);
}
```

## imdct_36_windowed

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#imdct_36_windowed)

```rust
use dotrs_audio_codec::{Mp3SynthTables, imdct_36_windowed};

fn run_imdct_long(tables: &Mp3SynthTables, input: &[f32; 18]) -> [f32; 36] {
    let mut out = [0.0f32; 36];
    imdct_36_windowed(tables, input, 0, &mut out);
    out
}
```

## imdct_short_windowed

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#imdct_short_windowed)

```rust
use dotrs_audio_codec::{Mp3SynthTables, imdct_short_windowed};

fn run_imdct_short(tables: &Mp3SynthTables, input: &[f32; 18]) -> [f32; 36] {
    let mut out = [0.0f32; 36];
    imdct_short_windowed(tables, input, &mut out);
    out
}
```

## polyphase_synth_step

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#polyphase_synth_step)

```rust
use dotrs_audio_codec::{Mp3SynthTables, polyphase_synth_step};

fn run_polyphase_one_step(
    tables: &Mp3SynthTables,
    v_fifo: &mut [f32; 1_024],
    subband_samples: &[f32; 32],
) -> [f32; 32] {
    let mut out_pcm = [0.0f32; 32];
    polyphase_synth_step(tables, v_fifo, subband_samples, &mut out_pcm);
    out_pcm
}
```

## synth_window_d

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#synth_window_d)

```rust
use dotrs_audio_codec::synth_window_d;

fn first_window_coeff() -> Option<f32> {
    let d = synth_window_d();
    d.first().copied()
}
```

## synthesize_granule_channel

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#synthesize_granule_channel)

```rust
use alloc::boxed::Box;
use dotrs_audio_codec::{
    Mp3ChannelSynthState, Mp3SynthTables, synthesize_granule_channel,
};

fn synthesize_one_granule(
    tables: &Mp3SynthTables,
    state: &mut Mp3ChannelSynthState,
    spectrum: &[f32; 576],
    out_pcm: &mut [f32; 576],
) {
    let mut scratch = Box::new([[0.0f32; 32]; 18]);
    synthesize_granule_channel(tables, state, spectrum, 0, false, 2, out_pcm, &mut scratch);
}
```

## alias_cs_ca

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#alias_cs_ca)

```rust
use dotrs_audio_codec::alias_cs_ca;

fn first_alias_pair() -> Option<(f32, f32)> {
    let pairs = alias_cs_ca();
    pairs.first().copied()
}
```

## mixed_long_lines

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#mixed_long_lines)

```rust
use dotrs_audio_codec::{MpegVersion, mixed_long_lines};

fn long_line_count() -> usize {
    mixed_long_lines(0, MpegVersion::Mpeg1)
}
```

## mixed_long_sfb_count

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#mixed_long_sfb_count)

```rust
use dotrs_audio_codec::{MpegVersion, mixed_long_sfb_count};

fn long_sfb_count() -> usize {
    mixed_long_sfb_count(MpegVersion::Mpeg1)
}
```

## mixed_long_subbands

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#mixed_long_subbands)

```rust
use dotrs_audio_codec::{MpegVersion, mixed_long_subbands};

fn long_subband_count() -> usize {
    mixed_long_subbands(0, MpegVersion::Mpeg1)
}
```

## mpeg1_is_ratios

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#mpeg1_is_ratios)

```rust
use dotrs_audio_codec::mpeg1_is_ratios;

fn first_is_ratio() -> Option<(f32, f32)> {
    let ratios = mpeg1_is_ratios();
    ratios.first().copied()
}
```

## sample_rate_table_index

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#sample_rate_table_index)

```rust
use dotrs_audio_codec::{MpegVersion, sample_rate_table_index};

fn lookup_44100_index() -> Option<usize> {
    sample_rate_table_index(MpegVersion::Mpeg1, 44_100)
}
```

## sfb_long_table

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#sfb_long_table)

```rust
use dotrs_audio_codec::sfb_long_table;

fn long_band_last_bound(sr_idx: usize) -> Option<u16> {
    sfb_long_table(sr_idx).and_then(|tbl| tbl.last().copied())
}
```

## sfb_short_table

[仕様を見る](../../docs/codec_mp3/Mp3SynthAndTables.md#sfb_short_table)

```rust
use dotrs_audio_codec::sfb_short_table;

fn short_band_last_bound(sr_idx: usize) -> Option<u16> {
    sfb_short_table(sr_idx).and_then(|tbl| tbl.last().copied())
}
```
