[サンプル集トップ](../index.md) > [sequencer](./index.md) > SynthSequencer ｜ [仕様リファレンスへ戻る](../../docs/sequencer/SynthSequencer.md)

# SynthSequencer コード例

## create

[仕様を見る](../../docs/sequencer/SynthSequencer.md#create)

```rust
use dotrs_audio::{
    MAX_SYNTH_SEQ_SLOTS, SequencerLoopMode, SequencerQuota, SynthError, SynthSequencer,
    parse_mml_song,
};

pub fn create_synth_seq(mml: &str) -> Result<(SynthSequencer, usize), SynthError> {
    let quota = SequencerQuota::new();
    let score = parse_mml_song(mml, &quota).map_err(|e| e.to_synth_error())?;
    let seq = SynthSequencer::create(score, 48_000, SequencerLoopMode::Infinite)?;
    Ok((seq, MAX_SYNTH_SEQ_SLOTS))
}
```

## create_from_mml

[仕様を見る](../../docs/sequencer/SynthSequencer.md#create_from_mml)

```rust
use dotrs_audio::{SequencerLoopMode, SequencerQuota, SynthError, SynthSequencer};

pub fn build_synth_seq() -> Result<SynthSequencer, SynthError> {
    let quota = SequencerQuota::new();
    let mml = "S1: t128 @w4 @flt 1,1800,120 o4 l8 ceg>c< S2: @w0 o3 l2 c";
    SynthSequencer::create_from_mml(mml, 48_000, SequencerLoopMode::Infinite, &quota)
}
```

## render_mono

[仕様を見る](../../docs/sequencer/SynthSequencer.md#render_mono)

```rust
use dotrs_audio::SynthSequencer;

pub fn fill_mono(seq: &mut SynthSequencer) -> usize {
    let mut buf = [0.0f32; 128];
    seq.render_mono(&mut buf)
}
```

## render_stereo

[仕様を見る](../../docs/sequencer/SynthSequencer.md#render_stereo)

```rust
use dotrs_audio::SynthSequencer;

pub fn fill_stereo(seq: &mut SynthSequencer) -> usize {
    let mut interleaved = [0.0f32; 256];
    seq.render_stereo(&mut interleaved)
}
```

## set_tempo_scale

[仕様を見る](../../docs/sequencer/SynthSequencer.md#set_tempo_scale)

```rust
use dotrs_audio::SynthSequencer;

pub fn slow_down(seq: &mut SynthSequencer) {
    seq.set_tempo_scale(0.8f32);
}
```

## tempo_scale

[仕様を見る](../../docs/sequencer/SynthSequencer.md#tempo_scale)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_scale(seq: &SynthSequencer) -> f32 {
    seq.tempo_scale()
}
```

## base_bpm

[仕様を見る](../../docs/sequencer/SynthSequencer.md#base_bpm)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_base_bpm(seq: &SynthSequencer) -> u16 {
    seq.base_bpm()
}
```

## effective_bpm

[仕様を見る](../../docs/sequencer/SynthSequencer.md#effective_bpm)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_effective_bpm(seq: &SynthSequencer) -> f32 {
    seq.effective_bpm()
}
```

## set_loop_mode

[仕様を見る](../../docs/sequencer/SynthSequencer.md#set_loop_mode)

```rust
use dotrs_audio::{SequencerLoopMode, SynthSequencer};

pub fn set_oneshot(seq: &mut SynthSequencer) {
    seq.set_loop_mode(SequencerLoopMode::OneShot);
}
```

## loop_mode

[仕様を見る](../../docs/sequencer/SynthSequencer.md#loop_mode)

```rust
use dotrs_audio::{SequencerLoopMode, SynthSequencer};

pub fn read_loop_mode(seq: &SynthSequencer) -> SequencerLoopMode {
    seq.loop_mode()
}
```

## set_track_muted

[仕様を見る](../../docs/sequencer/SynthSequencer.md#set_track_muted)

```rust
use dotrs_audio::SynthSequencer;

pub fn mute_pad(seq: &mut SynthSequencer) {
    seq.set_track_muted(1, true);
}
```

## is_track_muted

[仕様を見る](../../docs/sequencer/SynthSequencer.md#is_track_muted)

```rust
use dotrs_audio::SynthSequencer;

pub fn check_pad_muted(seq: &SynthSequencer) -> bool {
    seq.is_track_muted(1)
}
```

## set_master_gain

[仕様を見る](../../docs/sequencer/SynthSequencer.md#set_master_gain)

```rust
use dotrs_audio::SynthSequencer;

pub fn set_gain(seq: &mut SynthSequencer) {
    seq.set_master_gain(0.9f32);
}
```

## master_gain

[仕様を見る](../../docs/sequencer/SynthSequencer.md#master_gain)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_gain(seq: &SynthSequencer) -> f32 {
    seq.master_gain()
}
```

## pause

[仕様を見る](../../docs/sequencer/SynthSequencer.md#pause)

```rust
use dotrs_audio::SynthSequencer;

pub fn pause_seq(seq: &mut SynthSequencer) {
    seq.pause();
}
```

## resume

[仕様を見る](../../docs/sequencer/SynthSequencer.md#resume)

```rust
use dotrs_audio::SynthSequencer;

pub fn resume_seq(seq: &mut SynthSequencer) {
    seq.resume();
}
```

## stop

[仕様を見る](../../docs/sequencer/SynthSequencer.md#stop)

```rust
use dotrs_audio::SynthSequencer;

pub fn stop_seq(seq: &mut SynthSequencer) {
    seq.stop();
}
```

## restart

[仕様を見る](../../docs/sequencer/SynthSequencer.md#restart)

```rust
use dotrs_audio::SynthSequencer;

pub fn restart_seq(seq: &mut SynthSequencer) {
    seq.restart();
}
```

## seek_to_tick

[仕様を見る](../../docs/sequencer/SynthSequencer.md#seek_to_tick)

```rust
use dotrs_audio::SynthSequencer;

pub fn seek_seq(seq: &mut SynthSequencer, tick: u64) {
    seq.seek_to_tick(tick);
}
```

## current_tick

[仕様を見る](../../docs/sequencer/SynthSequencer.md#current_tick)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_tick(seq: &SynthSequencer) -> u64 {
    seq.current_tick()
}
```

## total_ticks

[仕様を見る](../../docs/sequencer/SynthSequencer.md#total_ticks)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_total(seq: &SynthSequencer) -> u64 {
    seq.total_ticks()
}
```

## completed_loops

[仕様を見る](../../docs/sequencer/SynthSequencer.md#completed_loops)

```rust
use dotrs_audio::SynthSequencer;

pub fn read_loops(seq: &SynthSequencer) -> u32 {
    seq.completed_loops()
}
```

## state

[仕様を見る](../../docs/sequencer/SynthSequencer.md#state)

```rust
use dotrs_audio::{SequencerState, SynthSequencer};

pub fn read_state(seq: &SynthSequencer) -> SequencerState {
    seq.state()
}
```

## is_finished

[仕様を見る](../../docs/sequencer/SynthSequencer.md#is_finished)

```rust
use dotrs_audio::SynthSequencer;

pub fn check_finished(seq: &SynthSequencer) -> bool {
    seq.is_finished()
}
```

## voice

[仕様を見る](../../docs/sequencer/SynthSequencer.md#voice)

```rust
use dotrs_audio::{SynthSequencer, SynthVoice};

pub fn inspect_slot0(seq: &SynthSequencer) -> Option<&SynthVoice> {
    seq.voice(0)
}
```

## voice_mut

[仕様を見る](../../docs/sequencer/SynthSequencer.md#voice_mut)

```rust
use dotrs_audio::{SynthSequencer, SynthVoice};

pub fn access_slot0_mut(seq: &mut SynthSequencer) -> Option<&mut SynthVoice> {
    seq.voice_mut(0)
}
```

## score

[仕様を見る](../../docs/sequencer/SynthSequencer.md#score)

```rust
use dotrs_audio::{SongScore, SynthSequencer};

pub fn inspect_score(seq: &SynthSequencer) -> &SongScore {
    seq.score()
}
```

## sample_rate

[仕様を見る](../../docs/sequencer/SynthSequencer.md#sample_rate)

```rust
use dotrs_audio::{SynthSequencer, SynthSource};

pub fn read_rate(seq: &SynthSequencer) -> u32 {
    seq.sample_rate()
}
```

## channels

[仕様を見る](../../docs/sequencer/SynthSequencer.md#channels)

```rust
use dotrs_audio::{SynthSequencer, SynthSource};

pub fn read_channels(seq: &SynthSequencer) -> u16 {
    seq.channels()
}
```

## render_frames_f32

[仕様を見る](../../docs/sequencer/SynthSequencer.md#render_frames_f32)

```rust
use dotrs_audio::{SynthError, SynthSequencer, SynthSource};

pub fn render_f32(seq: &mut SynthSequencer) -> Result<usize, SynthError> {
    let mut buf = [0.0f32; 256];
    seq.render_frames_f32(&mut buf)
}
```

## render_frames_i16

[仕様を見る](../../docs/sequencer/SynthSequencer.md#render_frames_i16)

```rust
use dotrs_audio::{SynthError, SynthSequencer, SynthSource};

pub fn render_i16(seq: &mut SynthSequencer) -> Result<usize, SynthError> {
    let mut buf = [0i16; 256];
    seq.render_frames_i16(&mut buf)
}
```
