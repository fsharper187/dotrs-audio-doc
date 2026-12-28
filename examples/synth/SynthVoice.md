[サンプル集トップ](../index.md) > [synth](./index.md) > SynthVoice ｜ [仕様リファレンスへ戻る](../../docs/synth/SynthVoice.md)

# SynthVoice コード例

## new

[仕様を見る](../../docs/synth/SynthVoice.md#new)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> u32 {
    let voice = SynthVoice::new(48_000);
    voice.sample_rate()
}
```

## sample_rate

[仕様を見る](../../docs/synth/SynthVoice.md#sample_rate)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> u32 {
    let voice = SynthVoice::new(48_000);
    voice.sample_rate()
}
```

## set_sample_rate

[仕様を見る](../../docs/synth/SynthVoice.md#set_sample_rate)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> u32 {
    let mut voice = SynthVoice::new(48_000);
    voice.set_sample_rate(44_100);
    voice.sample_rate()
}
```

## patch

[仕様を見る](../../docs/synth/SynthVoice.md#patch)

```rust
use dotrs_audio::synth::{SynthVoice, SynthWaveform};

fn demo() -> SynthWaveform {
    let voice = SynthVoice::new(48_000);
    voice.patch().waveform()
}
```

## configure_patch

[仕様を見る](../../docs/synth/SynthVoice.md#configure_patch)

```rust
use dotrs_audio::synth::{SynthPatch, SynthVoice, SynthWaveform};

fn demo() -> SynthWaveform {
    let mut voice = SynthVoice::new(48_000);
    let patch = SynthPatch::new().with_waveform(SynthWaveform::Saw);
    voice.configure_patch(&patch);
    voice.patch().waveform()
}
```

## trigger_hz

[仕様を見る](../../docs/synth/SynthVoice.md#trigger_hz)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    voice.next_sample()
}
```

## trigger_midi_note

[仕様を見る](../../docs/synth/SynthVoice.md#trigger_midi_note)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_midi_note(69, 0.9);
    voice.next_sample()
}
```

## trigger_oneshot

[仕様を見る](../../docs/synth/SynthVoice.md#trigger_oneshot)

```rust
use dotrs_audio::synth::{SfxPatchBuilder, SynthVoice};

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    let patch = SfxPatchBuilder::laser(1_200.0, 220.0, 0.25);
    voice.trigger_oneshot(&patch);
    voice.next_sample()
}
```

## set_pitch_scale

[仕様を見る](../../docs/synth/SynthVoice.md#set_pitch_scale)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.set_pitch_scale(1.5);
    voice.pitch_scale()
}
```

## pitch_scale

[仕様を見る](../../docs/synth/SynthVoice.md#pitch_scale)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let voice = SynthVoice::new(48_000);
    voice.pitch_scale()
}
```

## set_pitch_bend_semitones

[仕様を見る](../../docs/synth/SynthVoice.md#set_pitch_bend_semitones)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.set_pitch_bend_semitones(2.0);
    voice.pitch_bend_semitones()
}
```

## pitch_bend_semitones

[仕様を見る](../../docs/synth/SynthVoice.md#pitch_bend_semitones)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let voice = SynthVoice::new(48_000);
    voice.pitch_bend_semitones()
}
```

## set_pitch_wheel

[仕様を見る](../../docs/synth/SynthVoice.md#set_pitch_wheel)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.set_pitch_wheel(0.5, 2.0);
    voice.pitch_bend_semitones()
}
```

## note_off

[仕様を見る](../../docs/synth/SynthVoice.md#note_off)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    voice.note_off();
    voice.next_sample()
}
```

## reset

[仕様を見る](../../docs/synth/SynthVoice.md#reset)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> bool {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    voice.reset();
    voice.is_active()
}
```

## is_active

[仕様を見る](../../docs/synth/SynthVoice.md#is_active)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> bool {
    let voice = SynthVoice::new(48_000);
    voice.is_active()
}
```

## current_envelope_level

[仕様を見る](../../docs/synth/SynthVoice.md#current_envelope_level)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    let _ = voice.next_sample();
    voice.current_envelope_level()
}
```

## elapsed_samples

[仕様を見る](../../docs/synth/SynthVoice.md#elapsed_samples)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> u64 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    let _ = voice.next_sample();
    voice.elapsed_samples()
}
```

## current_frequency_hz

[仕様を見る](../../docs/synth/SynthVoice.md#current_frequency_hz)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(523.25, 0.8);
    voice.current_frequency_hz()
}
```

## next_sample

[仕様を見る](../../docs/synth/SynthVoice.md#next_sample)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    voice.next_sample()
}
```

## render_mono

[仕様を見る](../../docs/synth/SynthVoice.md#render_mono)

```rust
use dotrs_audio::synth::SynthVoice;

fn demo() -> f32 {
    let mut voice = SynthVoice::new(48_000);
    voice.trigger_hz(440.0, 0.8);
    let mut buf = [0.0f32; 128];
    voice.render_mono(&mut buf);
    buf.first().copied().unwrap_or(0.0)
}
```
