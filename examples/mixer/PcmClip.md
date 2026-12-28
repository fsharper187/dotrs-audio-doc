[サンプル集トップ](../index.md) > [mixer](./index.md) > PcmClip ｜ [仕様リファレンスへ戻る](../../docs/mixer/PcmClip.md)

# PcmClip コード例

## create_from_f32

[仕様を見る](../../docs/mixer/PcmClip.md#create_from_f32)

```rust
use dotrs_audio::{AudioError, AudioQuota, PcmClip};

pub fn build_f32_clip() -> Result<PcmClip, AudioError> {
    let samples = [0.0f32, 0.25, 0.5, 0.25, 0.0, -0.25, -0.5, -0.25];
    let quota = AudioQuota::new();
    PcmClip::create_from_f32(&samples, 48_000, 1, &quota)
}
```

## create_from_i16

[仕様を見る](../../docs/mixer/PcmClip.md#create_from_i16)

```rust
use dotrs_audio::{AudioError, AudioQuota, PcmClip};

pub fn build_i16_stereo_clip() -> Result<PcmClip, AudioError> {
    let samples = [0i16, 0, 8_000, -8_000, 16_000, -16_000, 0, 0];
    let quota = AudioQuota::new();
    PcmClip::create_from_i16(&samples, 48_000, 2, &quota)
}
```

## create_from_sfx_patch

[仕様を見る](../../docs/mixer/PcmClip.md#create_from_sfx_patch)

```rust
use dotrs_audio::{AudioError, AudioQuota, PcmClip, SfxPatchBuilder};

pub fn prerender_blip_clip() -> Result<PcmClip, AudioError> {
    let patch = SfxPatchBuilder::blip(880.0f32, 0.08f32);
    let quota = AudioQuota::new();
    PcmClip::create_from_sfx_patch(&patch, 48_000, 4_800, &quota)
}
```

## sample_rate

[仕様を見る](../../docs/mixer/PcmClip.md#sample_rate)

```rust
use dotrs_audio::PcmClip;

pub const fn read_clip_rate(clip: &PcmClip) -> u32 {
    clip.sample_rate()
}
```

## channels

[仕様を見る](../../docs/mixer/PcmClip.md#channels)

```rust
use dotrs_audio::PcmClip;

pub const fn read_clip_channels(clip: &PcmClip) -> u16 {
    clip.channels()
}
```

## frames

[仕様を見る](../../docs/mixer/PcmClip.md#frames)

```rust
use dotrs_audio::PcmClip;

pub const fn read_clip_frames(clip: &PcmClip) -> usize {
    clip.frames()
}
```

## samples

[仕様を見る](../../docs/mixer/PcmClip.md#samples)

```rust
use dotrs_audio::PcmClip;

pub fn first_sample(clip: &PcmClip) -> Option<f32> {
    clip.samples().first().copied()
}
```
