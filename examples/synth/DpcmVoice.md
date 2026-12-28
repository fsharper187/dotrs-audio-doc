[サンプル集トップ](../index.md) > [synth](./index.md) > DpcmVoice ｜ [仕様リファレンスへ戻る](../../docs/synth/DpcmVoice.md)

# DpcmVoice コード例

## MAX_DPCM_BYTES

[仕様を見る](../../docs/synth/DpcmVoice.md#max_dpcm_bytes)

```rust
use dotrs_audio::synth::MAX_DPCM_BYTES;

fn demo() -> usize {
    MAX_DPCM_BYTES
}
```

## NTSC_DPCM_PERIOD_TABLE

[仕様を見る](../../docs/synth/DpcmVoice.md#ntsc_dpcm_period_table)

```rust
use dotrs_audio::synth::NTSC_DPCM_PERIOD_TABLE;

fn demo() -> u16 {
    NTSC_DPCM_PERIOD_TABLE.get(15).copied().unwrap_or(54)
}
```

## encode_dpcm_1bit

[仕様を見る](../../docs/synth/DpcmVoice.md#encode_dpcm_1bit)

```rust
use dotrs_audio::synth::{MAX_DPCM_BYTES, SynthError, encode_dpcm_1bit};

fn demo() -> Result<Vec<u8>, SynthError> {
    let pcm = [0.0f32, 0.2, 0.4, 0.6, 0.4, 0.2, 0.0, -0.2];
    encode_dpcm_1bit(&pcm, 64, MAX_DPCM_BYTES)
}
```

## create

[仕様を見る](../../docs/synth/DpcmVoice.md#create)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<DpcmVoice, SynthError> {
    DpcmVoice::create(48_000)
}
```

## preset_frequency_hz

[仕様を見る](../../docs/synth/DpcmVoice.md#preset_frequency_hz)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    DpcmVoice::preset_frequency_hz(15)
}
```

## load_sample

[仕様を見る](../../docs/synth/DpcmVoice.md#load_sample)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8, 0xCCu8, 0x33u8];
    voice.load_sample(&bytes)
}
```

## set_initial_level

[仕様を見る](../../docs/synth/DpcmVoice.md#set_initial_level)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<(), SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    voice.set_initial_level(64)
}
```

## set_direct_level

[仕様を見る](../../docs/synth/DpcmVoice.md#set_direct_level)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<u8, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    voice.set_direct_level(32)?;
    Ok(voice.current_level())
}
```

## current_level

[仕様を見る](../../docs/synth/DpcmVoice.md#current_level)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<u8, SynthError> {
    let voice = DpcmVoice::create(48_000)?;
    Ok(voice.current_level())
}
```

## set_loop

[仕様を見る](../../docs/synth/DpcmVoice.md#set_loop)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    voice.set_loop(true);
    Ok(voice.is_loop_enabled())
}
```

## is_loop_enabled

[仕様を見る](../../docs/synth/DpcmVoice.md#is_loop_enabled)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let voice = DpcmVoice::create(48_000)?;
    Ok(voice.is_loop_enabled())
}
```

## set_volume

[仕様を見る](../../docs/synth/DpcmVoice.md#set_volume)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    voice.set_volume(0.75);
    Ok(voice.volume())
}
```

## volume

[仕様を見る](../../docs/synth/DpcmVoice.md#volume)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let voice = DpcmVoice::create(48_000)?;
    Ok(voice.volume())
}
```

## trigger_preset

[仕様を見る](../../docs/synth/DpcmVoice.md#trigger_preset)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8];
    voice.load_sample(&bytes)?;
    voice.trigger_preset(15, false)?;
    Ok(voice.next_sample())
}
```

## trigger_hz

[仕様を見る](../../docs/synth/DpcmVoice.md#trigger_hz)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8];
    voice.load_sample(&bytes)?;
    voice.trigger_hz(16_000.0, false)?;
    Ok(voice.next_sample())
}
```

## play_preset

[仕様を見る](../../docs/synth/DpcmVoice.md#play_preset)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8, 0xAAu8, 0x55u8];
    voice.play_preset(&bytes, 14, 64, false)?;
    Ok(voice.next_sample())
}
```

## play_hz

[仕様を見る](../../docs/synth/DpcmVoice.md#play_hz)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xF0u8, 0x0Fu8];
    voice.play_hz(&bytes, 22_050.0, 64, false)?;
    Ok(voice.next_sample())
}
```

## current_bit_rate_hz

[仕様を見る](../../docs/synth/DpcmVoice.md#current_bit_rate_hz)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let voice = DpcmVoice::create(48_000)?;
    Ok(voice.current_bit_rate_hz())
}
```

## note_off

[仕様を見る](../../docs/synth/DpcmVoice.md#note_off)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8];
    voice.play_preset(&bytes, 15, 64, true)?;
    voice.note_off();
    Ok(voice.is_active())
}
```

## reset

[仕様を見る](../../docs/synth/DpcmVoice.md#reset)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8];
    voice.play_preset(&bytes, 15, 64, true)?;
    voice.reset();
    Ok(voice.is_active())
}
```

## is_active

[仕様を見る](../../docs/synth/DpcmVoice.md#is_active)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<bool, SynthError> {
    let voice = DpcmVoice::create(48_000)?;
    Ok(voice.is_active())
}
```

## next_sample

[仕様を見る](../../docs/synth/DpcmVoice.md#next_sample)

```rust
use dotrs_audio::synth::{DpcmVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut voice = DpcmVoice::create(48_000)?;
    let bytes = [0xAAu8, 0x55u8, 0xCCu8, 0x33u8];
    voice.play_preset(&bytes, 15, 64, false)?;
    let mut acc = 0.0f32;
    for _ in 0..64 {
        acc += voice.next_sample();
    }
    Ok(acc)
}
```
