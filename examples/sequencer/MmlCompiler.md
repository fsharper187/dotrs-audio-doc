[サンプル集トップ](../index.md) > [sequencer](./index.md) > MmlCompiler ｜ [仕様リファレンスへ戻る](../../docs/sequencer/MmlCompiler.md)

# MmlCompiler コード例

## parse_mml_song

[仕様を見る](../../docs/sequencer/MmlCompiler.md#parse_mml_song)

```rust
use dotrs_audio::{MmlParseError, SequencerQuota, SongScore, parse_mml_song};

pub fn compile_song() -> Result<SongScore, MmlParseError> {
    let quota = SequencerQuota::new();
    let mml = "P1: t140 o4 l8 $ [cdefg4:r4]2 P2: o3 l4 c g";
    parse_mml_song(mml, &quota)
}
```

## parse_mml_track

[仕様を見る](../../docs/sequencer/MmlCompiler.md#parse_mml_track)

```rust
use dotrs_audio::{CompiledTrack, MmlParseError, SequencerQuota, TrackTarget, parse_mml_track};

pub fn compile_single_track() -> Result<CompiledTrack, MmlParseError> {
    let quota = SequencerQuota::new();
    parse_mml_track(TrackTarget::ChiptuneTriangle, "o3 l8 c r g r", &quota)
}
```

## parse_mml_song_with_quota

[仕様を見る](../../docs/sequencer/MmlCompiler.md#parse_mml_song_with_quota)

```rust
use dotrs_audio::{AudioError, AudioQuota, SongScore, parse_mml_song_with_quota};

pub fn compile_with_audio_quota(mml: &str) -> Result<SongScore, AudioError> {
    let quota = AudioQuota::new();
    parse_mml_song_with_quota(mml, &quota)
}
```

## parse_mml_song_detailed

[仕様を見る](../../docs/sequencer/MmlCompiler.md#parse_mml_song_detailed)

```rust
use dotrs_audio::{AudioQuota, MmlParseError, SongScore, parse_mml_song_detailed};

pub fn compile_with_location(mml: &str) -> Result<SongScore, MmlParseError> {
    let quota = AudioQuota::new();
    parse_mml_song_detailed(mml, &quota)
}
```
