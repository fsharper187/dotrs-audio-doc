[サンプル集トップ](../index.md) > [synth](./index.md) > SfxGenerator ｜ [仕様リファレンスへ戻る](../../docs/synth/SfxGenerator.md)

# SfxGenerator コード例

## MAX_SFX_RENDER_FRAMES

[仕様を見る](../../docs/synth/SfxGenerator.md#max_sfx_render_frames)

```rust
use dotrs_audio::synth::MAX_SFX_RENDER_FRAMES;

fn demo() -> usize {
    MAX_SFX_RENDER_FRAMES
}
```

## sfxpatchbuilder_blip

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_blip)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::blip(880.0, 0.12).base_freq_hz()
}
```

## sfxpatchbuilder_chime

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_chime)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::chime(523.25, 7.0, 0.35).base_freq_hz()
}
```

## sfxpatchbuilder_sweep_up

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_sweep_up)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::sweep_up(220.0, 880.0, 0.25).base_freq_hz()
}
```

## sfxpatchbuilder_sweep_down

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_sweep_down)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::sweep_down(880.0, 180.0, 0.3).base_freq_hz()
}
```

## sfxpatchbuilder_laser

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_laser)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::laser(1_600.0, 180.0, 0.2).base_freq_hz()
}
```

## sfxpatchbuilder_impact

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_impact)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::impact(120.0, 900.0, 0.3).base_freq_hz()
}
```

## sfxpatchbuilder_noise_burst

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_noise_burst)

```rust
use dotrs_audio::synth::{BiquadMode, SfxPatchBuilder};

fn demo() -> BiquadMode {
    SfxPatchBuilder::noise_burst(true, BiquadMode::LowPass, 2_400.0, 300.0, 0.25)
        .filter()
        .mode()
}
```

## sfxpatchbuilder_alert

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxpatchbuilder_alert)

```rust
use dotrs_audio::synth::SfxPatchBuilder;

fn demo() -> f32 {
    SfxPatchBuilder::alert(740.0, 8.0, 0.4).base_freq_hz()
}
```

## sfxgenerator_generate

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxgenerator_generate)

```rust
use dotrs_audio::synth::{SfxArchetype, SfxGenerator};

fn demo() -> f32 {
    SfxGenerator::generate(SfxArchetype::Laser, 0x2026_0001).base_freq_hz()
}
```

## sfxgenerator_mutate

[仕様を見る](../../docs/synth/SfxGenerator.md#sfxgenerator_mutate)

```rust
use dotrs_audio::synth::{SfxArchetype, SfxGenerator};

fn demo() -> f32 {
    let base = SfxGenerator::generate(SfxArchetype::Blip, 1);
    SfxGenerator::mutate(&base, 2, 0.25).base_freq_hz()
}
```

## render_sfx_mono

[仕様を見る](../../docs/synth/SfxGenerator.md#render_sfx_mono)

```rust
use dotrs_audio::synth::{SfxPatchBuilder, SynthError, render_sfx_mono};

fn demo() -> Result<Vec<f32>, SynthError> {
    let patch = SfxPatchBuilder::blip(880.0, 0.1);
    render_sfx_mono(&patch, 48_000, 12_000)
}
```

## render_sfx_interleaved

[仕様を見る](../../docs/synth/SfxGenerator.md#render_sfx_interleaved)

```rust
use dotrs_audio::synth::{SfxPatchBuilder, SynthError, render_sfx_interleaved};

fn demo() -> Result<Vec<f32>, SynthError> {
    let patch = SfxPatchBuilder::chime(523.25, 7.0, 0.2);
    render_sfx_interleaved(&patch, 48_000, 2, 16_000)
}
```

## render_sfx_with_quota

[仕様を見る](../../docs/synth/SfxGenerator.md#render_sfx_with_quota)

```rust
use dotrs_audio::AudioError;
use dotrs_audio::AudioQuota;
use dotrs_audio::synth::{SfxPatchBuilder, render_sfx_with_quota};

fn demo() -> Result<Vec<f32>, AudioError> {
    let patch = SfxPatchBuilder::laser(1_400.0, 200.0, 0.2);
    let quota = AudioQuota::new();
    render_sfx_with_quota(&patch, 48_000, 2, 16_000, &quota)
}
```
