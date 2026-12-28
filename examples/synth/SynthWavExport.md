[サンプル集トップ](../index.md) > [synth](./index.md) > SynthWavExport ｜ [仕様リファレンスへ戻る](../../docs/synth/SynthWavExport.md)

# SynthWavExport コード例

## encode_synth_wav_pcm16

[仕様を見る](../../docs/synth/SynthWavExport.md#encode_synth_wav_pcm16)

```rust
use dotrs_audio::synth::{
    ChiptuneSynth, GateLength, Note, Pitch, encode_synth_wav_pcm16, map_synth_error,
};
use dotrs_audio::{AudioError, AudioQuota};

fn demo() -> Result<Vec<u8>, AudioError> {
    let mut synth = ChiptuneSynth::create(48_000, 2).map_err(map_synth_error)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::A4), GateLength::Seconds(0.2))
        .map_err(map_synth_error)?;
    let quota = AudioQuota::new();
    encode_synth_wav_pcm16(&mut synth, 9_600, &quota)
}
```

## encode_synth_wav_f32

[仕様を見る](../../docs/synth/SynthWavExport.md#encode_synth_wav_f32)

```rust
use dotrs_audio::synth::{GeneralSynth, encode_synth_wav_f32, map_synth_error};
use dotrs_audio::{AudioError, AudioQuota};

fn demo() -> Result<Vec<u8>, AudioError> {
    let mut synth = GeneralSynth::create(48_000, 2).map_err(map_synth_error)?;
    let _ = synth.note_on_midi(60, 0.8);
    let quota = AudioQuota::new();
    encode_synth_wav_f32(&mut synth, 4_800, &quota)
}
```

## write_synth_wav_pcm16_file

[仕様を見る](../../docs/synth/SynthWavExport.md#write_synth_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
fn demo(out_path: &str) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::synth::{
        ChiptuneSynth, GateLength, Note, Pitch, map_synth_error, write_synth_wav_pcm16_file,
    };

    let mut synth = ChiptuneSynth::create(48_000, 2).map_err(map_synth_error)?;
    synth
        .pulse1_mut()
        .note_on(Pitch::note(Note::C5), GateLength::Seconds(0.2))
        .map_err(map_synth_error)?;
    let quota = AudioQuota::new();
    write_synth_wav_pcm16_file(out_path, &mut synth, 9_600, &quota)
}
```

## write_synth_wav_f32_file

[仕様を見る](../../docs/synth/SynthWavExport.md#write_synth_wav_f32_file)

```rust
#[cfg(feature = "fs")]
fn demo(out_path: &str) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::synth::{GeneralSynth, map_synth_error, write_synth_wav_f32_file};

    let mut synth = GeneralSynth::create(48_000, 2).map_err(map_synth_error)?;
    let _ = synth.note_on_midi(69, 0.8);
    let quota = AudioQuota::new();
    write_synth_wav_f32_file(out_path, &mut synth, 4_800, &quota)
}
```

## encode_sfx_wav_pcm16

[仕様を見る](../../docs/synth/SynthWavExport.md#encode_sfx_wav_pcm16)

```rust
use dotrs_audio::synth::{SfxPatchBuilder, encode_sfx_wav_pcm16};
use dotrs_audio::{AudioError, AudioQuota};

fn demo() -> Result<Vec<u8>, AudioError> {
    let patch = SfxPatchBuilder::blip(880.0, 0.12);
    let quota = AudioQuota::new();
    encode_sfx_wav_pcm16(&patch, 48_000, 2, 12_000, &quota)
}
```

## encode_sfx_wav_f32

[仕様を見る](../../docs/synth/SynthWavExport.md#encode_sfx_wav_f32)

```rust
use dotrs_audio::synth::{SfxPatchBuilder, encode_sfx_wav_f32};
use dotrs_audio::{AudioError, AudioQuota};

fn demo() -> Result<Vec<u8>, AudioError> {
    let patch = SfxPatchBuilder::laser(1_500.0, 180.0, 0.2);
    let quota = AudioQuota::new();
    encode_sfx_wav_f32(&patch, 48_000, 2, 16_000, &quota)
}
```

## write_sfx_wav_pcm16_file

[仕様を見る](../../docs/synth/SynthWavExport.md#write_sfx_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
fn demo(out_path: &str) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::synth::{SfxPatchBuilder, write_sfx_wav_pcm16_file};

    let patch = SfxPatchBuilder::chime(523.25, 7.0, 0.25);
    let quota = AudioQuota::new();
    write_sfx_wav_pcm16_file(out_path, &patch, 48_000, 2, 16_000, &quota)
}
```

## write_sfx_wav_f32_file

[仕様を見る](../../docs/synth/SynthWavExport.md#write_sfx_wav_f32_file)

```rust
#[cfg(feature = "fs")]
fn demo(out_path: &str) -> Result<(), dotrs_audio::AudioError> {
    use dotrs_audio::AudioQuota;
    use dotrs_audio::synth::{SfxPatchBuilder, write_sfx_wav_f32_file};

    let patch = SfxPatchBuilder::impact(120.0, 900.0, 0.25);
    let quota = AudioQuota::new();
    write_sfx_wav_f32_file(out_path, &patch, 48_000, 2, 16_000, &quota)
}
```
