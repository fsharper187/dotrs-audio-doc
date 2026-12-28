[サンプル集トップ](../index.md) > [synth](./index.md) > NoiseVoice ｜ [仕様リファレンスへ戻る](../../docs/synth/NoiseVoice.md)

# NoiseVoice コード例

## NTSC_NOISE_PERIOD_TABLE

[仕様を見る](../../docs/synth/NoiseVoice.md#ntsc_noise_period_table)

```rust
use dotrs_audio::synth::NTSC_NOISE_PERIOD_TABLE;

fn demo() -> u16 {
    NTSC_NOISE_PERIOD_TABLE.get(4).copied().unwrap_or(64)
}
```

## create

[仕様を見る](../../docs/synth/NoiseVoice.md#create)

```rust
use dotrs_audio::synth::{NoiseVoice, SynthError};

fn demo() -> Result<NoiseVoice, SynthError> {
    NoiseVoice::create(48_000)
}
```

## preset_frequency_hz

[仕様を見る](../../docs/synth/NoiseVoice.md#preset_frequency_hz)

```rust
use dotrs_audio::synth::{NoiseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    NoiseVoice::preset_frequency_hz(4)
}
```

## set_mode

[仕様を見る](../../docs/synth/NoiseVoice.md#set_mode)

```rust
use dotrs_audio::synth::{NoiseMode, NoiseVoice, SynthError};

fn demo() -> Result<NoiseMode, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.set_mode(NoiseMode::Short);
    Ok(voice.mode())
}
```

## mode

[仕様を見る](../../docs/synth/NoiseVoice.md#mode)

```rust
use dotrs_audio::synth::{NoiseMode, NoiseVoice, SynthError};

fn demo() -> Result<NoiseMode, SynthError> {
    let voice = NoiseVoice::create(48_000)?;
    Ok(voice.mode())
}
```

## set_envelope

[仕様を見る](../../docs/synth/NoiseVoice.md#set_envelope)

```rust
use dotrs_audio::synth::{ChipEnvelope, NoiseVoice, SynthError};

fn demo() -> Result<ChipEnvelope, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.set_envelope(ChipEnvelope::decay(1.0, 0.12, false));
    Ok(voice.envelope())
}
```

## envelope

[仕様を見る](../../docs/synth/NoiseVoice.md#envelope)

```rust
use dotrs_audio::synth::{ChipEnvelope, NoiseVoice, SynthError};

fn demo() -> Result<ChipEnvelope, SynthError> {
    let voice = NoiseVoice::create(48_000)?;
    Ok(voice.envelope())
}
```

## set_seed

[仕様を見る](../../docs/synth/NoiseVoice.md#set_seed)

```rust
use dotrs_audio::synth::{NoiseVoice, SynthError};

fn demo() -> Result<u16, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.set_seed(0x1234);
    Ok(voice.lfsr_state())
}
```

## lfsr_state

[仕様を見る](../../docs/synth/NoiseVoice.md#lfsr_state)

```rust
use dotrs_audio::synth::{NoiseVoice, SynthError};

fn demo() -> Result<u16, SynthError> {
    let voice = NoiseVoice::create(48_000)?;
    Ok(voice.lfsr_state())
}
```

## trigger_preset

[仕様を見る](../../docs/synth/NoiseVoice.md#trigger_preset)

```rust
use dotrs_audio::synth::{GateLength, NoiseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.trigger_preset(4, GateLength::Seconds(0.15))?;
    Ok(voice.next_sample())
}
```

## note_on

[仕様を見る](../../docs/synth/NoiseVoice.md#note_on)

```rust
use dotrs_audio::synth::{GateLength, NoiseVoice, Pitch, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.note_on(Pitch::hz(12_000.0), GateLength::Frames(128))?;
    Ok(voice.next_sample())
}
```

## current_frequency_hz

[仕様を見る](../../docs/synth/NoiseVoice.md#current_frequency_hz)

```rust
use dotrs_audio::synth::{NoiseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let voice = NoiseVoice::create(48_000)?;
    Ok(voice.current_frequency_hz())
}
```

## note_off

[仕様を見る](../../docs/synth/NoiseVoice.md#note_off)

```rust
use dotrs_audio::synth::{GateLength, NoiseVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.trigger_preset(2, GateLength::Infinite)?;
    voice.note_off();
    Ok(voice.is_active())
}
```

## reset

[仕様を見る](../../docs/synth/NoiseVoice.md#reset)

```rust
use dotrs_audio::synth::{GateLength, NoiseVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.trigger_preset(6, GateLength::Infinite)?;
    voice.reset();
    Ok(voice.is_active())
}
```

## is_active

[仕様を見る](../../docs/synth/NoiseVoice.md#is_active)

```rust
use dotrs_audio::synth::{NoiseVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let voice = NoiseVoice::create(48_000)?;
    Ok(voice.is_active())
}
```

## next_sample

[仕様を見る](../../docs/synth/NoiseVoice.md#next_sample)

```rust
use dotrs_audio::synth::{GateLength, NoiseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = NoiseVoice::create(48_000)?;
    voice.trigger_preset(4, GateLength::Frames(64))?;
    let mut acc = 0.0f32;
    for _ in 0..64 {
        acc += voice.next_sample();
    }
    Ok(acc)
}
```
