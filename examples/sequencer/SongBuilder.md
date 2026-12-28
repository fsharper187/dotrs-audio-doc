[サンプル集トップ](../index.md) > [sequencer](./index.md) > SongBuilder ｜ [仕様リファレンスへ戻る](../../docs/sequencer/SongBuilder.md)

# SongBuilder / TrackBuilder コード例

## songbuilder_new

[仕様を見る](../../docs/sequencer/SongBuilder.md#songbuilder_new)

```rust
use dotrs_audio::SongBuilder;

pub fn start_song() -> SongBuilder {
    SongBuilder::new()
}
```

## with_ppqn

[仕様を見る](../../docs/sequencer/SongBuilder.md#with_ppqn)

```rust
use dotrs_audio::SongBuilder;

pub fn set_ppqn() -> SongBuilder {
    SongBuilder::new().with_ppqn(192)
}
```

## with_initial_bpm

[仕様を見る](../../docs/sequencer/SongBuilder.md#with_initial_bpm)

```rust
use dotrs_audio::SongBuilder;

pub fn set_bpm() -> SongBuilder {
    SongBuilder::new().with_initial_bpm(138)
}
```

## add_track

[仕様を見る](../../docs/sequencer/SongBuilder.md#add_track)

```rust
use dotrs_audio::{NotePitch, SongBuilder, TrackBuilder, TrackTarget};

pub fn push_lead() -> SongBuilder {
    let lead = TrackBuilder::new(TrackTarget::ChiptunePulse1)
        .step_note(NotePitch::Midi(60), 96, 80);
    SongBuilder::new().add_track(lead)
}
```

## add_compiled_track

[仕様を見る](../../docs/sequencer/SongBuilder.md#add_compiled_track)

```rust
use dotrs_audio::{
    MmlParseError, SequencerQuota, SongBuilder, TrackTarget, parse_mml_track,
};

pub fn add_parsed_track(mml: &str) -> Result<SongBuilder, MmlParseError> {
    let quota = SequencerQuota::new();
    let track = parse_mml_track(TrackTarget::ChiptunePulse2, mml, &quota)?;
    Ok(SongBuilder::new().add_compiled_track(track))
}
```

## compile

[仕様を見る](../../docs/sequencer/SongBuilder.md#compile)

```rust
use dotrs_audio::{
    MmlParseError, NotePitch, SequencerQuota, SongBuilder, SongScore, TrackBuilder, TrackTarget,
};

pub fn compile_score() -> Result<SongScore, MmlParseError> {
    let quota = SequencerQuota::new();
    let track = TrackBuilder::new(TrackTarget::ChiptunePulse1)
        .step_note(NotePitch::Midi(60), 96, 84)
        .step_note(NotePitch::Midi(64), 96, 84);
    SongBuilder::new()
        .with_initial_bpm(130)
        .add_track(track)
        .compile(&quota)
}
```

## trackbuilder_new

[仕様を見る](../../docs/sequencer/SongBuilder.md#trackbuilder_new)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn start_track() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1)
}
```

## tempo_bpm

[仕様を見る](../../docs/sequencer/SongBuilder.md#tempo_bpm)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn change_tempo() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).tempo_bpm(150)
}
```

## duty

[仕様を見る](../../docs/sequencer/SongBuilder.md#duty)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn set_duty() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).duty(1)
}
```

## volume

[仕様を見る](../../docs/sequencer/SongBuilder.md#volume)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn set_volume() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).volume(13)
}
```

## synth_waveform

[仕様を見る](../../docs/sequencer/SongBuilder.md#synth_waveform)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn set_saw() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::SynthSlot(0)).synth_waveform(4)
}
```

## chiptune_envelope

[仕様を見る](../../docs/sequencer/SongBuilder.md#chiptune_envelope)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn set_hw_env() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).chiptune_envelope(false, 6)
}
```

## synth_adsr

[仕様を見る](../../docs/sequencer/SongBuilder.md#synth_adsr)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn set_adsr() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::SynthSlot(0)).synth_adsr(8, 120, 70, 90)
}
```

## synth_filter

[仕様を見る](../../docs/sequencer/SongBuilder.md#synth_filter)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn set_lowpass() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::SynthSlot(0)).synth_filter(1, 1600, 120)
}
```

## pan

[仕様を見る](../../docs/sequencer/SongBuilder.md#pan)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn pan_left() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse2).pan(-40)
}
```

## arpeggio

[仕様を見る](../../docs/sequencer/SongBuilder.md#arpeggio)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn major_arp() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).arpeggio(4, 7, 8)
}
```

## vibrato

[仕様を見る](../../docs/sequencer/SongBuilder.md#vibrato)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn soft_vibrato() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).vibrato(24, 24, 25)
}
```

## detune_cents

[仕様を見る](../../docs/sequencer/SongBuilder.md#detune_cents)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn chorus_detune() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse2).detune_cents(7)
}
```

## pitch_slide

[仕様を見る](../../docs/sequencer/SongBuilder.md#pitch_slide)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn rising_slide() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptuneTriangle).pitch_slide(12)
}
```

## noise_short_mode

[仕様を見る](../../docs/sequencer/SongBuilder.md#noise_short_mode)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn metallic_noise() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptuneNoise).noise_short_mode(true)
}
```

## mark_loop_point

[仕様を見る](../../docs/sequencer/SongBuilder.md#mark_loop_point)

```rust
use dotrs_audio::{NotePitch, TrackBuilder, TrackTarget};

pub fn intro_and_loop() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1)
        .step_note(NotePitch::Midi(60), 96, 80)
        .mark_loop_point()
        .step_note(NotePitch::Midi(67), 96, 80)
}
```

## note_off

[仕様を見る](../../docs/sequencer/SongBuilder.md#note_off)

```rust
use dotrs_audio::{NotePitch, TrackBuilder, TrackTarget};

pub fn explicit_off() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1)
        .step_note(NotePitch::Midi(60), 48, 48)
        .note_off()
}
```

## step_note

[仕様を見る](../../docs/sequencer/SongBuilder.md#step_note)

```rust
use dotrs_audio::{NotePitch, TrackBuilder, TrackTarget};

pub fn add_quarter() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).step_note(NotePitch::Midi(69), 96, 84)
}
```

## step_note_vel

[仕様を見る](../../docs/sequencer/SongBuilder.md#step_note_vel)

```rust
use dotrs_audio::{NotePitch, TrackBuilder, TrackTarget};

pub fn add_accent() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).step_note_vel(NotePitch::Midi(72), 96, 84, 15)
}
```

## step_tied_note

[仕様を見る](../../docs/sequencer/SongBuilder.md#step_tied_note)

```rust
use dotrs_audio::{NotePitch, TrackBuilder, TrackTarget};

pub fn add_tie() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1)
        .step_tied_note(NotePitch::Midi(60), 96)
        .step_note(NotePitch::Midi(60), 96, 84)
}
```

## step_rest

[仕様を見る](../../docs/sequencer/SongBuilder.md#step_rest)

```rust
use dotrs_audio::{TrackBuilder, TrackTarget};

pub fn add_rest() -> TrackBuilder {
    TrackBuilder::new(TrackTarget::ChiptunePulse1).step_rest(96)
}
```

## build

[仕様を見る](../../docs/sequencer/SongBuilder.md#build)

```rust
use dotrs_audio::{CompiledTrack, NotePitch, TrackBuilder, TrackTarget};

pub fn build_track() -> CompiledTrack {
    TrackBuilder::new(TrackTarget::ChiptunePulse1)
        .step_note(NotePitch::Midi(60), 96, 80)
        .build()
}
```
