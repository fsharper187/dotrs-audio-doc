[サンプル集トップ](../index.md) > [synth](./index.md) > ChiptuneSynth ｜ [仕様リファレンスへ戻る](../../docs/synth/ChiptuneSynth.md)

# ChiptuneSynth コード例

## create

[仕様を見る](../../docs/synth/ChiptuneSynth.md#create)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::A4), GateLength::Seconds(0.25))?;
    let mut buf = [0.0f32; 256];
    synth.render_frames_f32(&mut buf)
}
```

## sample_rate

[仕様を見る](../../docs/synth/ChiptuneSynth.md#sample_rate)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<u32, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.sample_rate())
}
```

## channels

[仕様を見る](../../docs/synth/ChiptuneSynth.md#channels)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<u16, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.channels())
}
```

## pulse1

[仕様を見る](../../docs/synth/ChiptuneSynth.md#pulse1)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<bool, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 1)?;
    Ok(synth.pulse1().is_active())
}
```

## pulse1_mut

[仕様を見る](../../docs/synth/ChiptuneSynth.md#pulse1_mut)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, PulseDuty, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.pulse1_mut().set_duty(PulseDuty::Duty25);
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::C5), GateLength::Seconds(0.2))
}
```

## pulse2

[仕様を見る](../../docs/synth/ChiptuneSynth.md#pulse2)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 1)?;
    Ok(synth.pulse2().current_frequency_hz())
}
```

## pulse2_mut

[仕様を見る](../../docs/synth/ChiptuneSynth.md#pulse2_mut)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, PulseDuty, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.pulse2_mut().set_duty(PulseDuty::Duty12_5);
    synth
        .pulse2_mut()
        .note_on(Pitch::note(Note::E5), GateLength::Seconds(0.2))
}
```

## pulse_mut

[仕様を見る](../../docs/synth/ChiptuneSynth.md#pulse_mut)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse_mut(0)?
        .note_on(Pitch::note(Note::C4), GateLength::Seconds(0.1))?;
    synth
        .pulse_mut(1)?
        .note_on(Pitch::note(Note::G4), GateLength::Seconds(0.1))
}
```

## triangle

[仕様を見る](../../docs/synth/ChiptuneSynth.md#triangle)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<bool, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 1)?;
    Ok(synth.triangle().is_active())
}
```

## triangle_mut

[仕様を見る](../../docs/synth/ChiptuneSynth.md#triangle_mut)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .triangle_mut()
        .note_on(Pitch::note(Note::C3), GateLength::Seconds(0.5))
}
```

## noise

[仕様を見る](../../docs/synth/ChiptuneSynth.md#noise)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<u16, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 1)?;
    Ok(synth.noise().lfsr_state())
}
```

## noise_mut

[仕様を見る](../../docs/synth/ChiptuneSynth.md#noise_mut)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, NoiseMode, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.noise_mut().set_mode(NoiseMode::Long);
    synth.noise_mut().trigger_preset(4, GateLength::Seconds(0.15))
}
```

## dpcm

[仕様を見る](../../docs/synth/ChiptuneSynth.md#dpcm)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<u8, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 1)?;
    Ok(synth.dpcm().current_level())
}
```

## dpcm_mut

[仕様を見る](../../docs/synth/ChiptuneSynth.md#dpcm_mut)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    let bytes = [0xAAu8, 0x55u8, 0xAAu8, 0x55u8];
    synth.dpcm_mut().play_preset(&bytes, 15, 64, false)
}
```

## set_mix_mode

[仕様を見る](../../docs/synth/ChiptuneSynth.md#set_mix_mode)

```rust
use dotrs_audio::synth::{ChiptuneSynth, MixMode, SynthError};

fn demo() -> Result<MixMode, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_mix_mode(MixMode::LinearClean);
    Ok(synth.mix_mode())
}
```

## mix_mode

[仕様を見る](../../docs/synth/ChiptuneSynth.md#mix_mode)

```rust
use dotrs_audio::synth::{ChiptuneSynth, MixMode, SynthError};

fn demo() -> Result<MixMode, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.mix_mode())
}
```

## set_master_volume

[仕様を見る](../../docs/synth/ChiptuneSynth.md#set_master_volume)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_master_volume(0.6);
    Ok(synth.master_volume())
}
```

## master_volume

[仕様を見る](../../docs/synth/ChiptuneSynth.md#master_volume)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.master_volume())
}
```

## set_channel_muted

[仕様を見る](../../docs/synth/ChiptuneSynth.md#set_channel_muted)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_channel_muted(SynthChannel::Noise, true);
    Ok(synth.is_channel_muted(SynthChannel::Noise))
}
```

## is_channel_muted

[仕様を見る](../../docs/synth/ChiptuneSynth.md#is_channel_muted)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<bool, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.is_channel_muted(SynthChannel::Pulse1))
}
```

## set_duck_mask

[仕様を見る](../../docs/synth/ChiptuneSynth.md#set_duck_mask)

```rust
use dotrs_audio::synth::{ChiptuneChannelMask, ChiptuneSynth, SynthError};

fn demo() -> Result<ChiptuneChannelMask, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    let mask = ChiptuneChannelMask::PULSE1 | ChiptuneChannelMask::PULSE2;
    synth.set_duck_mask(mask);
    Ok(synth.duck_mask())
}
```

## duck_mask

[仕様を見る](../../docs/synth/ChiptuneSynth.md#duck_mask)

```rust
use dotrs_audio::synth::{ChiptuneChannelMask, ChiptuneSynth, SynthError};

fn demo() -> Result<ChiptuneChannelMask, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.duck_mask())
}
```

## is_channel_ducked

[仕様を見る](../../docs/synth/ChiptuneSynth.md#is_channel_ducked)

```rust
use dotrs_audio::synth::{ChiptuneChannelMask, ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_duck_mask(ChiptuneChannelMask::NOISE);
    Ok(synth.is_channel_ducked(SynthChannel::Noise))
}
```

## set_channel_gain

[仕様を見る](../../docs/synth/ChiptuneSynth.md#set_channel_gain)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_channel_gain(SynthChannel::Triangle, 0.75);
    Ok(synth.channel_gain(SynthChannel::Triangle))
}
```

## channel_gain

[仕様を見る](../../docs/synth/ChiptuneSynth.md#channel_gain)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<f32, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.channel_gain(SynthChannel::Pulse1))
}
```

## set_channel_pan

[仕様を見る](../../docs/synth/ChiptuneSynth.md#set_channel_pan)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_channel_pan(SynthChannel::Pulse1, -0.35);
    synth.set_channel_pan(SynthChannel::Pulse2, 0.35);
    Ok(synth.channel_pan(SynthChannel::Pulse1))
}
```

## channel_pan

[仕様を見る](../../docs/synth/ChiptuneSynth.md#channel_pan)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthChannel, SynthError};

fn demo() -> Result<f32, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.channel_pan(SynthChannel::Dpcm))
}
```

## silence_all

[仕様を見る](../../docs/synth/ChiptuneSynth.md#silence_all)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::C4), GateLength::Infinite)?;
    synth.silence_all();
    Ok(synth.active_voice_count())
}
```

## reset

[仕様を見る](../../docs/synth/ChiptuneSynth.md#reset)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::A4), GateLength::Infinite)?;
    synth.reset();
    Ok(synth.is_any_voice_active())
}
```

## active_voice_count

[仕様を見る](../../docs/synth/ChiptuneSynth.md#active_voice_count)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::C4), GateLength::Seconds(0.2))?;
    synth
        .triangle_mut()
        .note_on(Pitch::note(Note::C3), GateLength::Seconds(0.2))?;
    Ok(synth.active_voice_count())
}
```

## is_any_voice_active

[仕様を見る](../../docs/synth/ChiptuneSynth.md#is_any_voice_active)

```rust
use dotrs_audio::synth::{ChiptuneSynth, SynthError};

fn demo() -> Result<bool, SynthError> {
    let synth = ChiptuneSynth::create(48_000, 2)?;
    Ok(synth.is_any_voice_active())
}
```

## render_frames_f32

[仕様を見る](../../docs/synth/ChiptuneSynth.md#render_frames_f32)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<(usize, f32), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::A4), GateLength::Seconds(0.25))?;
    let mut buf = [0.0f32; 512];
    let frames = synth.render_frames_f32(&mut buf)?;
    let first = buf.first().copied().unwrap_or(0.0);
    Ok((frames, first))
}
```

## render_frames_i16

[仕様を見る](../../docs/synth/ChiptuneSynth.md#render_frames_i16)

```rust
use dotrs_audio::synth::{ChiptuneSynth, GateLength, Note, Pitch, SynthError};

fn demo() -> Result<(usize, i16), SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::E4), GateLength::Seconds(0.25))?;
    let mut buf = [0i16; 512];
    let frames = synth.render_frames_i16(&mut buf)?;
    let first = buf.first().copied().unwrap_or(0);
    Ok((frames, first))
}
```
