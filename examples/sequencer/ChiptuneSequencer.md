[サンプル集トップ](../index.md) > [sequencer](./index.md) > ChiptuneSequencer ｜ [仕様リファレンスへ戻る](../../docs/sequencer/ChiptuneSequencer.md)

# ChiptuneSequencer コード例

## create

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#create)

```rust
use dotrs_audio::{
    ChiptuneSequencer, SequencerLoopMode, SequencerQuota, SynthError, parse_mml_song,
};

pub fn create_from_score(mml: &str) -> Result<ChiptuneSequencer, SynthError> {
    let quota = SequencerQuota::new();
    let score = parse_mml_song(mml, &quota).map_err(|e| e.to_synth_error())?;
    ChiptuneSequencer::create(score, 48_000, SequencerLoopMode::Infinite)
}
```

## create_from_mml

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#create_from_mml)

```rust
use dotrs_audio::{ChiptuneSequencer, SequencerLoopMode, SequencerQuota, SynthError};

pub fn build_chiptune_seq() -> Result<ChiptuneSequencer, SynthError> {
    let quota = SequencerQuota::new();
    let mml = "P1: t140 o4 l8 cdefg4 r4 P2: o3 l4 c g";
    ChiptuneSequencer::create_from_mml(mml, 48_000, SequencerLoopMode::Infinite, &quota)
}
```

## render_mono

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#render_mono)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn fill_mono(seq: &mut ChiptuneSequencer) -> usize {
    let mut buf = [0.0f32; 128];
    seq.render_mono(&mut buf)
}
```

## render_stereo

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#render_stereo)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn fill_stereo(seq: &mut ChiptuneSequencer) -> usize {
    let mut interleaved = [0.0f32; 256];
    seq.render_stereo(&mut interleaved)
}
```

## set_tempo_scale

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#set_tempo_scale)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn speed_up(seq: &mut ChiptuneSequencer) {
    seq.set_tempo_scale(1.25f32);
}
```

## tempo_scale

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#tempo_scale)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn current_scale(seq: &ChiptuneSequencer) -> f32 {
    seq.tempo_scale()
}
```

## base_bpm

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#base_bpm)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn current_base_bpm(seq: &ChiptuneSequencer) -> u16 {
    seq.base_bpm()
}
```

## effective_bpm

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#effective_bpm)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn current_effective_bpm(seq: &ChiptuneSequencer) -> f32 {
    seq.effective_bpm()
}
```

## set_loop_mode

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#set_loop_mode)

```rust
use dotrs_audio::{ChiptuneSequencer, SequencerLoopMode};

pub fn play_twice(seq: &mut ChiptuneSequencer) {
    seq.set_loop_mode(SequencerLoopMode::LoopCount(2));
}
```

## loop_mode

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#loop_mode)

```rust
use dotrs_audio::{ChiptuneSequencer, SequencerLoopMode};

pub fn read_loop_mode(seq: &ChiptuneSequencer) -> SequencerLoopMode {
    seq.loop_mode()
}
```

## set_track_muted

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#set_track_muted)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn mute_first_track(seq: &mut ChiptuneSequencer) {
    seq.set_track_muted(0, true);
}
```

## is_track_muted

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#is_track_muted)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn check_muted(seq: &ChiptuneSequencer) -> bool {
    seq.is_track_muted(0)
}
```

## set_master_gain

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#set_master_gain)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn lower_volume(seq: &mut ChiptuneSequencer) {
    seq.set_master_gain(0.75f32);
}
```

## master_gain

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#master_gain)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn read_gain(seq: &ChiptuneSequencer) -> f32 {
    seq.master_gain()
}
```

## set_ducking_mask

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#set_ducking_mask)

```rust
use dotrs_audio::{ChiptuneChannelMask, ChiptuneSequencer};

pub fn duck_pulse2(seq: &mut ChiptuneSequencer) {
    seq.set_ducking_mask(ChiptuneChannelMask::PULSE2);
}
```

## ducking_mask

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#ducking_mask)

```rust
use dotrs_audio::{ChiptuneChannelMask, ChiptuneSequencer};

pub fn read_ducking_mask(seq: &ChiptuneSequencer) -> ChiptuneChannelMask {
    seq.ducking_mask()
}
```

## pause

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#pause)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn pause_bgm(seq: &mut ChiptuneSequencer) {
    seq.pause();
}
```

## resume

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#resume)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn resume_bgm(seq: &mut ChiptuneSequencer) {
    seq.resume();
}
```

## stop

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#stop)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn stop_bgm(seq: &mut ChiptuneSequencer) {
    seq.stop();
}
```

## restart

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#restart)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn restart_bgm(seq: &mut ChiptuneSequencer) {
    seq.restart();
}
```

## seek_to_tick

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#seek_to_tick)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn jump_to_bar(seq: &mut ChiptuneSequencer, tick: u64) {
    seq.seek_to_tick(tick);
}
```

## current_tick

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#current_tick)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn read_position(seq: &ChiptuneSequencer) -> u64 {
    seq.current_tick()
}
```

## total_ticks

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#total_ticks)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn read_length(seq: &ChiptuneSequencer) -> u64 {
    seq.total_ticks()
}
```

## completed_loops

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#completed_loops)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn read_loops(seq: &ChiptuneSequencer) -> u32 {
    seq.completed_loops()
}
```

## state

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#state)

```rust
use dotrs_audio::{ChiptuneSequencer, SequencerState};

pub fn read_state(seq: &ChiptuneSequencer) -> SequencerState {
    seq.state()
}
```

## is_finished

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#is_finished)

```rust
use dotrs_audio::ChiptuneSequencer;

pub fn check_done(seq: &ChiptuneSequencer) -> bool {
    seq.is_finished()
}
```

## synth

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#synth)

```rust
use dotrs_audio::{ChiptuneSequencer, ChiptuneSynth};

pub fn inspect_synth(seq: &ChiptuneSequencer) -> &ChiptuneSynth {
    seq.synth()
}
```

## synth_mut

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#synth_mut)

```rust
use dotrs_audio::{ChiptuneSequencer, ChiptuneSynth};

pub fn access_synth_mut(seq: &mut ChiptuneSequencer) -> &mut ChiptuneSynth {
    seq.synth_mut()
}
```

## score

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#score)

```rust
use dotrs_audio::{ChiptuneSequencer, SongScore};

pub fn inspect_score(seq: &ChiptuneSequencer) -> &SongScore {
    seq.score()
}
```

## sample_rate

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#sample_rate)

```rust
use dotrs_audio::{ChiptuneSequencer, SynthSource};

pub fn read_rate(seq: &ChiptuneSequencer) -> u32 {
    seq.sample_rate()
}
```

## channels

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#channels)

```rust
use dotrs_audio::{ChiptuneSequencer, SynthSource};

pub fn read_channels(seq: &ChiptuneSequencer) -> u16 {
    seq.channels()
}
```

## render_frames_f32

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#render_frames_f32)

```rust
use dotrs_audio::{ChiptuneSequencer, SynthError, SynthSource};

pub fn render_f32(seq: &mut ChiptuneSequencer) -> Result<usize, SynthError> {
    let mut buf = [0.0f32; 256];
    seq.render_frames_f32(&mut buf)
}
```

## render_frames_i16

[仕様を見る](../../docs/sequencer/ChiptuneSequencer.md#render_frames_i16)

```rust
use dotrs_audio::{ChiptuneSequencer, SynthError, SynthSource};

pub fn render_i16(seq: &mut ChiptuneSequencer) -> Result<usize, SynthError> {
    let mut buf = [0i16; 256];
    seq.render_frames_i16(&mut buf)
}
```
