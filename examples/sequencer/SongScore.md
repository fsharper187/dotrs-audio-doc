[サンプル集トップ](../index.md) > [sequencer](./index.md) > SongScore ｜ [仕様リファレンスへ戻る](../../docs/sequencer/SongScore.md)

# SongScore コード例

## ppqn

[仕様を見る](../../docs/sequencer/SongScore.md#ppqn)

```rust
use dotrs_audio::{DEFAULT_PPQN, MAX_PPQN, MIN_PPQN, SongScore};

pub fn is_valid_ppqn(score: &SongScore) -> (bool, u32) {
    let ppqn = score.ppqn();
    let ok = ppqn >= MIN_PPQN && ppqn <= MAX_PPQN;
    (ok, DEFAULT_PPQN)
}
```

## initial_bpm

[仕様を見る](../../docs/sequencer/SongScore.md#initial_bpm)

```rust
use dotrs_audio::{DEFAULT_BPM, MAX_BPM, MIN_BPM, SongScore};

pub fn is_valid_bpm(score: &SongScore) -> (bool, u16) {
    let bpm = score.initial_bpm();
    let ok = bpm >= MIN_BPM && bpm <= MAX_BPM;
    (ok, DEFAULT_BPM)
}
```

## tracks

[仕様を見る](../../docs/sequencer/SongScore.md#tracks)

```rust
use dotrs_audio::{CompiledTrack, SongScore};

pub fn first_track(score: &SongScore) -> Option<&CompiledTrack> {
    score.tracks().first()
}
```

## track_count

[仕様を見る](../../docs/sequencer/SongScore.md#track_count)

```rust
use dotrs_audio::SongScore;

pub fn count_tracks(score: &SongScore) -> usize {
    score.track_count()
}
```

## total_ticks

[仕様を見る](../../docs/sequencer/SongScore.md#total_ticks)

```rust
use dotrs_audio::SongScore;

pub fn read_total_ticks(score: &SongScore) -> u64 {
    score.total_ticks()
}
```

## loop_start_tick

[仕様を見る](../../docs/sequencer/SongScore.md#loop_start_tick)

```rust
use dotrs_audio::SongScore;

pub fn read_loop_start(score: &SongScore) -> u64 {
    score.loop_start_tick()
}
```

## has_loop_point

[仕様を見る](../../docs/sequencer/SongScore.md#has_loop_point)

```rust
use dotrs_audio::SongScore;

pub fn check_loop_point(score: &SongScore) -> bool {
    score.has_loop_point()
}
```

## has_chiptune_tracks

[仕様を見る](../../docs/sequencer/SongScore.md#has_chiptune_tracks)

```rust
use dotrs_audio::SongScore;

pub fn uses_chiptune(score: &SongScore) -> bool {
    score.has_chiptune_tracks()
}
```

## has_synth_tracks

[仕様を見る](../../docs/sequencer/SongScore.md#has_synth_tracks)

```rust
use dotrs_audio::SongScore;

pub fn uses_synth(score: &SongScore) -> bool {
    score.has_synth_tracks()
}
```
