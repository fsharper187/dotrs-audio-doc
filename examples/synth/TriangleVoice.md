[サンプル集トップ](../index.md) > [synth](./index.md) > TriangleVoice ｜ [仕様リファレンスへ戻る](../../docs/synth/TriangleVoice.md)

# TriangleVoice コード例

## create

[仕様を見る](../../docs/synth/TriangleVoice.md#create)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice};

fn demo() -> Result<TriangleVoice, SynthError> {
    TriangleVoice::create(48_000)
}
```

## set_quality

[仕様を見る](../../docs/synth/TriangleVoice.md#set_quality)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice, WaveformQuality};

fn demo() -> Result<WaveformQuality, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.set_quality(WaveformQuality::PolyBlep);
    Ok(voice.quality())
}
```

## quality

[仕様を見る](../../docs/synth/TriangleVoice.md#quality)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice, WaveformQuality};

fn demo() -> Result<WaveformQuality, SynthError> {
    let voice = TriangleVoice::create(48_000)?;
    Ok(voice.quality())
}
```

## set_envelope

[仕様を見る](../../docs/synth/TriangleVoice.md#set_envelope)

```rust
use dotrs_audio::synth::{ChipEnvelope, SynthError, TriangleVoice};

fn demo() -> Result<ChipEnvelope, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.set_envelope(ChipEnvelope::constant(0.8));
    Ok(voice.envelope())
}
```

## envelope

[仕様を見る](../../docs/synth/TriangleVoice.md#envelope)

```rust
use dotrs_audio::synth::{ChipEnvelope, SynthError, TriangleVoice};

fn demo() -> Result<ChipEnvelope, SynthError> {
    let voice = TriangleVoice::create(48_000)?;
    Ok(voice.envelope())
}
```

## set_volume

[仕様を見る](../../docs/synth/TriangleVoice.md#set_volume)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice};

fn demo() -> Result<f32, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.set_volume(0.75);
    Ok(voice.volume())
}
```

## volume

[仕様を見る](../../docs/synth/TriangleVoice.md#volume)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice};

fn demo() -> Result<f32, SynthError> {
    let voice = TriangleVoice::create(48_000)?;
    Ok(voice.volume())
}
```

## note_on

[仕様を見る](../../docs/synth/TriangleVoice.md#note_on)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, SynthError, TriangleVoice};

fn demo() -> Result<f32, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::C3), GateLength::Seconds(0.4))?;
    Ok(voice.next_sample())
}
```

## set_pitch

[仕様を見る](../../docs/synth/TriangleVoice.md#set_pitch)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, SynthError, TriangleVoice};

fn demo() -> Result<f32, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::C3), GateLength::Infinite)?;
    voice.set_pitch(Pitch::note(Note::G3))?;
    Ok(voice.current_frequency_hz())
}
```

## current_frequency_hz

[仕様を見る](../../docs/synth/TriangleVoice.md#current_frequency_hz)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice};

fn demo() -> Result<f32, SynthError> {
    let voice = TriangleVoice::create(48_000)?;
    Ok(voice.current_frequency_hz())
}
```

## note_off

[仕様を見る](../../docs/synth/TriangleVoice.md#note_off)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, SynthError, TriangleVoice};

fn demo() -> Result<bool, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::A3), GateLength::Infinite)?;
    let _ = voice.next_sample();
    voice.note_off();
    Ok(voice.is_active())
}
```

## reset

[仕様を見る](../../docs/synth/TriangleVoice.md#reset)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, SynthError, TriangleVoice};

fn demo() -> Result<bool, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::E3), GateLength::Infinite)?;
    voice.reset();
    Ok(voice.is_active())
}
```

## is_active

[仕様を見る](../../docs/synth/TriangleVoice.md#is_active)

```rust
use dotrs_audio::synth::{SynthError, TriangleVoice};

fn demo() -> Result<bool, SynthError> {
    let voice = TriangleVoice::create(48_000)?;
    Ok(voice.is_active())
}
```

## next_sample

[仕様を見る](../../docs/synth/TriangleVoice.md#next_sample)

```rust
use dotrs_audio::synth::{GateLength, Note, Pitch, SynthError, TriangleVoice};

fn demo() -> Result<f32, SynthError> {
    let mut voice = TriangleVoice::create(48_000)?;
    voice.note_on(Pitch::note(Note::C3), GateLength::Frames(96))?;
    let mut acc = 0.0f32;
    for _ in 0..96 {
        acc += voice.next_sample();
    }
    Ok(acc)
}
```
