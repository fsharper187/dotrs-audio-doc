[サンプル集トップ](../../index.md) > [synth](../index.md) > PitchAndNote ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/PitchAndNote.md)

# PitchAndNote コード例

## notename_semitone_offset

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#notename_semitone_offset)

```rust
use dotrs_audio::synth::NoteName;

fn demo() -> (i32, i32) {
    (NoteName::C.semitone_offset(), NoteName::BF.semitone_offset())
}
```

## note_create

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#note_create)

```rust
use dotrs_audio::synth::{Note, NoteName, SynthError};

fn demo() -> Result<Note, SynthError> {
    Note::create(NoteName::A, 4)
}
```

## note_from_midi

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#note_from_midi)

```rust
use dotrs_audio::synth::{Note, SynthError};

fn demo() -> Result<Note, SynthError> {
    Note::from_midi(60)
}
```

## note_midi_number

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#note_midi_number)

```rust
use dotrs_audio::synth::Note;

fn demo() -> u8 {
    Note::A4.midi_number()
}
```

## note_octave

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#note_octave)

```rust
use dotrs_audio::synth::Note;

fn demo() -> i8 {
    Note::C4.octave()
}
```

## note_name

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#note_name)

```rust
use dotrs_audio::synth::{Note, NoteName};

fn demo() -> NoteName {
    Note::G5.name()
}
```

## note_to_hz

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#note_to_hz)

```rust
use dotrs_audio::synth::Note;

fn demo() -> f32 {
    Note::A4.to_hz()
}
```

## pitch_hz

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#pitch_hz)

```rust
use dotrs_audio::synth::{Pitch, SynthError};

fn demo() -> Result<f32, SynthError> {
    Pitch::hz(440.0).to_hz()
}
```

## pitch_midi

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#pitch_midi)

```rust
use dotrs_audio::synth::{Pitch, SynthError};

fn demo() -> Result<f32, SynthError> {
    Pitch::midi(69).to_hz()
}
```

## pitch_midi_cents

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#pitch_midi_cents)

```rust
use dotrs_audio::synth::{Pitch, SynthError};

fn demo() -> Result<f32, SynthError> {
    Pitch::midi_cents(69, 50).to_hz()
}
```

## pitch_note

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#pitch_note)

```rust
use dotrs_audio::synth::{Note, Pitch, SynthError};

fn demo() -> Result<f32, SynthError> {
    Pitch::note(Note::C4).to_hz()
}
```

## pitch_to_hz

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#pitch_to_hz)

```rust
use dotrs_audio::synth::{Note, Pitch, SynthError};

fn demo() -> Result<f32, SynthError> {
    let p = Pitch::note(Note::E4);
    p.to_hz()
}
```

## midi_to_hz

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#midi_to_hz)

```rust
use dotrs_audio::synth::{SynthError, midi_to_hz};

fn demo() -> Result<f32, SynthError> {
    midi_to_hz(69)
}
```

## midi_cents_to_hz

[仕様を見る](../../../docs/synth/types/PitchAndNote.md#midi_cents_to_hz)

```rust
use dotrs_audio::synth::{SynthError, midi_cents_to_hz};

fn demo() -> Result<f32, SynthError> {
    midi_cents_to_hz(69, -25)
}
```
