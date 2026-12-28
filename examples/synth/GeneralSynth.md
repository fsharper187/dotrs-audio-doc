[サンプル集トップ](../index.md) > [synth](./index.md) > GeneralSynth ｜ [仕様リファレンスへ戻る](../../docs/synth/GeneralSynth.md)

# GeneralSynth コード例

## DEFAULT_GENERAL_SYNTH_VOICES

[仕様を見る](../../docs/synth/GeneralSynth.md#default_general_synth_voices)

```rust
use dotrs_audio::synth::DEFAULT_GENERAL_SYNTH_VOICES;

fn demo() -> usize {
    DEFAULT_GENERAL_SYNTH_VOICES
}
```

## MAX_GENERAL_SYNTH_VOICES

[仕様を見る](../../docs/synth/GeneralSynth.md#max_general_synth_voices)

```rust
use dotrs_audio::synth::MAX_GENERAL_SYNTH_VOICES;

fn demo() -> usize {
    MAX_GENERAL_SYNTH_VOICES
}
```

## new

[仕様を見る](../../docs/synth/GeneralSynth.md#new)

```rust
use dotrs_audio::synth::GeneralSynth;

fn demo() -> usize {
    let synth = GeneralSynth::new(48_000);
    synth.voice_count()
}
```

## create

[仕様を見る](../../docs/synth/GeneralSynth.md#create)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<GeneralSynth, SynthError> {
    GeneralSynth::create(48_000, 2)
}
```

## create_with_voices

[仕様を見る](../../docs/synth/GeneralSynth.md#create_with_voices)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<usize, SynthError> {
    let synth = GeneralSynth::create_with_voices(48_000, 2, 16)?;
    Ok(synth.voice_count())
}
```

## sample_rate

[仕様を見る](../../docs/synth/GeneralSynth.md#sample_rate)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<u32, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.sample_rate())
}
```

## channels

[仕様を見る](../../docs/synth/GeneralSynth.md#channels)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<u16, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.channels())
}
```

## voice_count

[仕様を見る](../../docs/synth/GeneralSynth.md#voice_count)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<usize, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.voice_count())
}
```

## active_voice_count

[仕様を見る](../../docs/synth/GeneralSynth.md#active_voice_count)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let _ = synth.note_on_midi(60, 0.8);
    let _ = synth.note_on_midi(64, 0.8);
    Ok(synth.active_voice_count())
}
```

## is_any_voice_active

[仕様を見る](../../docs/synth/GeneralSynth.md#is_any_voice_active)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<bool, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.is_any_voice_active())
}
```

## voice

[仕様を見る](../../docs/synth/GeneralSynth.md#voice)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<bool, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.voice(0).is_some())
}
```

## voice_mut

[仕様を見る](../../docs/synth/GeneralSynth.md#voice_mut)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    if let Some(v) = synth.voice_mut(0) {
        v.set_pitch_bend_semitones(2.0);
    }
    Ok(())
}
```

## set_master_gain

[仕様を見る](../../docs/synth/GeneralSynth.md#set_master_gain)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    synth.set_master_gain(0.6);
    Ok(synth.master_gain())
}
```

## master_gain

[仕様を見る](../../docs/synth/GeneralSynth.md#master_gain)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.master_gain())
}
```

## set_voice_pan

[仕様を見る](../../docs/synth/GeneralSynth.md#set_voice_pan)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    synth.set_voice_pan(0, -0.5);
    Ok(synth.voice_pan(0))
}
```

## voice_pan

[仕様を見る](../../docs/synth/GeneralSynth.md#voice_pan)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<f32, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.voice_pan(0))
}
```

## set_default_patch

[仕様を見る](../../docs/synth/GeneralSynth.md#set_default_patch)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError, SynthPatch, SynthWaveform};

fn demo() -> Result<SynthWaveform, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let patch = SynthPatch::new().with_waveform(SynthWaveform::Saw);
    synth.set_default_patch(&patch);
    Ok(synth.default_patch().waveform())
}
```

## default_patch

[仕様を見る](../../docs/synth/GeneralSynth.md#default_patch)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError, SynthWaveform};

fn demo() -> Result<SynthWaveform, SynthError> {
    let synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.default_patch().waveform())
}
```

## note_on_hz

[仕様を見る](../../docs/synth/GeneralSynth.md#note_on_hz)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<Option<usize>, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.note_on_hz(440.0, 0.8))
}
```

## note_on_midi

[仕様を見る](../../docs/synth/GeneralSynth.md#note_on_midi)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<Option<usize>, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    Ok(synth.note_on_midi(69, 0.8))
}
```

## note_on_patch_hz

[仕様を見る](../../docs/synth/GeneralSynth.md#note_on_patch_hz)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError, SynthPatch, SynthWaveform};

fn demo() -> Result<Option<usize>, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let patch = SynthPatch::new().with_waveform(SynthWaveform::Triangle);
    Ok(synth.note_on_patch_hz(&patch, 330.0, 0.9))
}
```

## note_on_patch_midi

[仕様を見る](../../docs/synth/GeneralSynth.md#note_on_patch_midi)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError, SynthPatch, SynthWaveform};

fn demo() -> Result<Option<usize>, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let patch = SynthPatch::new().with_waveform(SynthWaveform::VariablePulse);
    Ok(synth.note_on_patch_midi(&patch, 60, 0.7))
}
```

## trigger_patch_oneshot

[仕様を見る](../../docs/synth/GeneralSynth.md#trigger_patch_oneshot)

```rust
use dotrs_audio::synth::{GeneralSynth, SfxPatchBuilder, SynthError};

fn demo() -> Result<Option<usize>, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let patch = SfxPatchBuilder::blip(880.0, 0.12);
    Ok(synth.trigger_patch_oneshot(&patch))
}
```

## all_notes_off

[仕様を見る](../../docs/synth/GeneralSynth.md#all_notes_off)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let _ = synth.note_on_midi(60, 0.8);
    synth.all_notes_off();
    Ok(())
}
```

## reset

[仕様を見る](../../docs/synth/GeneralSynth.md#reset)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let _ = synth.note_on_midi(60, 0.8);
    synth.reset();
    Ok(synth.is_any_voice_active())
}
```

## render_mono

[仕様を見る](../../docs/synth/GeneralSynth.md#render_mono)

```rust
use dotrs_audio::synth::GeneralSynth;

fn demo() -> f32 {
    let mut synth = GeneralSynth::new(48_000);
    let _ = synth.note_on_hz(440.0, 0.8);
    let mut buf = [0.0f32; 128];
    synth.render_mono(&mut buf);
    buf.first().copied().unwrap_or(0.0)
}
```

## render_interleaved

[仕様を見る](../../docs/synth/GeneralSynth.md#render_interleaved)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let _ = synth.note_on_midi(69, 0.8);
    let mut buf = [0.0f32; 256];
    synth.render_interleaved(&mut buf)
}
```

## render_frames_f32

[仕様を見る](../../docs/synth/GeneralSynth.md#render_frames_f32)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let _ = synth.note_on_midi(60, 0.8);
    let mut buf = [0.0f32; 256];
    synth.render_frames_f32(&mut buf)
}
```

## render_frames_i16

[仕様を見る](../../docs/synth/GeneralSynth.md#render_frames_i16)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 2)?;
    let _ = synth.note_on_midi(64, 0.8);
    let mut buf = [0i16; 256];
    synth.render_frames_i16(&mut buf)
}
```
