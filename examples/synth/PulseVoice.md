[サンプル集トップ](../index.md) > [synth](./index.md) > PulseVoice ｜ [仕様リファレンスへ戻る](../../docs/synth/PulseVoice.md)

# PulseVoice コード例

## create

[仕様を見る](../../docs/synth/PulseVoice.md#create)

```rust
use dotrs_audio::synth::{PulseVoice, SynthError};

fn demo() -> Result<PulseVoice, SynthError> {
    PulseVoice::create(48_000)
}
```

## set_duty

[仕様を見る](../../docs/synth/PulseVoice.md#set_duty)

```rust
use dotrs_audio::synth::{PulseDuty, PulseVoice, SynthError};

fn demo() -> Result<PulseDuty, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.set_duty(PulseDuty::Duty25);
    Ok(voice.duty())
}
```

## duty

[仕様を見る](../../docs/synth/PulseVoice.md#duty)

```rust
use dotrs_audio::synth::{PulseDuty, PulseVoice, SynthError};

fn demo() -> Result<PulseDuty, SynthError> {
    let voice = PulseVoice::create(48_000)?;
    Ok(voice.duty())
}
```

## set_envelope

[仕様を見る](../../docs/synth/PulseVoice.md#set_envelope)

```rust
use dotrs_audio::synth::{ChipEnvelope, PulseVoice, SynthError};

fn demo() -> Result<ChipEnvelope, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.set_envelope(ChipEnvelope::decay(1.0, 0.25, false));
    Ok(voice.envelope())
}
```

## envelope

[仕様を見る](../../docs/synth/PulseVoice.md#envelope)

```rust
use dotrs_audio::synth::{ChipEnvelope, PulseVoice, SynthError};

fn demo() -> Result<ChipEnvelope, SynthError> {
    let voice = PulseVoice::create(48_000)?;
    Ok(voice.envelope())
}
```

## set_sweep

[仕様を見る](../../docs/synth/PulseVoice.md#set_sweep)

```rust
use dotrs_audio::synth::{PitchSweep, PulseVoice, SynthError};

fn demo() -> Result<Option<PitchSweep>, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.set_sweep(Some(PitchSweep::down(1.5).with_limits_hz(80.0, 4_000.0)));
    Ok(voice.sweep())
}
```

## sweep

[仕様を見る](../../docs/synth/PulseVoice.md#sweep)

```rust
use dotrs_audio::synth::{PitchSweep, PulseVoice, SynthError};

fn demo() -> Result<Option<PitchSweep>, SynthError> {
    let voice = PulseVoice::create(48_000)?;
    Ok(voice.sweep())
}
```

## set_quality

[仕様を見る](../../docs/synth/PulseVoice.md#set_quality)

```rust
use dotrs_audio::synth::{PulseVoice, SynthError, WaveformQuality};

fn demo() -> Result<WaveformQuality, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.set_quality(WaveformQuality::PolyBlep);
    Ok(voice.quality())
}
```

## quality

[仕様を見る](../../docs/synth/PulseVoice.md#quality)

```rust
use dotrs_audio::synth::{PulseVoice, SynthError, WaveformQuality};

fn demo() -> Result<WaveformQuality, SynthError> {
    let voice = PulseVoice::create(48_000)?;
    Ok(voice.quality())
}
```

## note_on

[仕様を見る](../../docs/synth/PulseVoice.md#note_on)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, PulseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::A4), GateLength::Seconds(0.2))?;
    Ok(voice.next_sample())
}
```

## set_pitch

[仕様を見る](../../docs/synth/PulseVoice.md#set_pitch)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, PulseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::C4), GateLength::Infinite)?;
    voice.set_pitch(Pitch::note(Note::D4))?;
    Ok(voice.current_frequency_hz())
}
```

## current_frequency_hz

[仕様を見る](../../docs/synth/PulseVoice.md#current_frequency_hz)

```rust
use dotrs_audio::synth::{PulseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let voice = PulseVoice::create(48_000)?;
    Ok(voice.current_frequency_hz())
}
```

## note_off

[仕様を見る](../../docs/synth/PulseVoice.md#note_off)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, PulseVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::E4), GateLength::Infinite)?;
    voice.note_off();
    Ok(voice.is_active())
}
```

## reset

[仕様を見る](../../docs/synth/PulseVoice.md#reset)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, PulseVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::G4), GateLength::Infinite)?;
    voice.reset();
    Ok(voice.is_active())
}
```

## is_active

[仕様を見る](../../docs/synth/PulseVoice.md#is_active)

```rust
use dotrs_audio::synth::{PulseVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let voice = PulseVoice::create(48_000)?;
    Ok(voice.is_active())
}
```

## next_sample

[仕様を見る](../../docs/synth/PulseVoice.md#next_sample)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, PulseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = PulseVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::C5), GateLength::Frames(128))?;
    let mut acc = 0.0f32;
    for _ in 0..128 {
        acc += voice.next_sample();
    }
    Ok(acc)
}
```
