[サンプル集トップ](../index.md) > [mixer](./index.md) > AudioMixerOptions ｜ [仕様リファレンスへ戻る](../../docs/mixer/AudioMixerOptions.md)

# AudioMixerOptions コード例

## new

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#new)

```rust
use dotrs_audio::AudioMixerOptions;

pub const DEFAULT_MIXER_OPTIONS: AudioMixerOptions = AudioMixerOptions::new();
```

## with_sample_rate

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_sample_rate)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn options_44100() -> AudioMixerOptions {
    AudioMixerOptions::new().with_sample_rate(44_100)
}
```

## with_channels

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_channels)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn mono_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_channels(1)
}
```

## with_max_synth_voices

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_max_synth_voices)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn synth_pool_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_max_synth_voices(24)
}
```

## with_max_clip_voices

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_max_clip_voices)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn clip_pool_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_max_clip_voices(32)
}
```

## with_command_queue_capacity

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_command_queue_capacity)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn large_queue_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_command_queue_capacity(512)
}
```

## with_steal_policy

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_steal_policy)

```rust
use dotrs_audio::{AudioMixerOptions, VoiceStealPolicy};

pub const fn quietest_steal_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_steal_policy(VoiceStealPolicy::StealQuietest)
}
```

## with_pan_law

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_pan_law)

```rust
use dotrs_audio::{AudioMixerOptions, PanLaw};

pub const fn linear_pan_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_pan_law(PanLaw::Linear)
}
```

## with_parameter_smoothing_frames

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_parameter_smoothing_frames)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn smooth_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_parameter_smoothing_frames(64)
}
```

## with_limiter

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_limiter)

```rust
use dotrs_audio::{AudioMixerOptions, MasterLimiterConfig};

pub const fn custom_limiter_options() -> AudioMixerOptions {
    let cfg = MasterLimiterConfig::new()
        .with_threshold(0.80f32)
        .with_ceiling(0.96f32);
    AudioMixerOptions::new().with_limiter(cfg)
}
```

## with_soft_clip_mode

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_soft_clip_mode)

```rust
use dotrs_audio::{AudioMixerOptions, SoftClipMode};

pub const fn tanh_clip_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_soft_clip_mode(SoftClipMode::Tanh)
}
```

## with_chiptune_enabled

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_chiptune_enabled)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn no_chiptune_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_chiptune_enabled(false)
}
```

## with_general_synth_enabled

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_general_synth_enabled)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn no_general_synth_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_general_synth_enabled(false)
}
```

## with_quota

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_quota)

```rust
use dotrs_audio::{AudioMixerOptions, AudioQuota};

pub const fn quota_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_quota(AudioQuota::new())
}
```

## with_device

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_device)

```rust
use dotrs_audio::{AudioMixerOptions, DeviceSelector};

pub fn default_device_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_device(DeviceSelector::SystemDefault)
}
```

## with_device_id

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_device_id)

```rust
use dotrs_audio::{AudioDeviceId, AudioError, AudioMixerOptions};

pub fn select_by_id(raw_id: &str) -> Result<AudioMixerOptions, AudioError> {
    let id = AudioDeviceId::create(raw_id)?;
    Ok(AudioMixerOptions::new().with_device_id(id))
}
```

## clear_device

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#clear_device)

```rust
use dotrs_audio::AudioMixerOptions;

pub fn reset_device_selection(options: AudioMixerOptions) -> AudioMixerOptions {
    options.clear_device()
}
```

## with_reconnect_policy

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#with_reconnect_policy)

```rust
use dotrs_audio::{AudioMixerOptions, ReconnectPolicy};

pub const fn resilient_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_reconnect_policy(ReconnectPolicy::same_or_default())
}
```

## sample_rate

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#sample_rate)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_sample_rate(options: &AudioMixerOptions) -> u32 {
    options.sample_rate()
}
```

## channels

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#channels)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_channels(options: &AudioMixerOptions) -> u16 {
    options.channels()
}
```

## max_synth_voices

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#max_synth_voices)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_max_synth_voices(options: &AudioMixerOptions) -> usize {
    options.max_synth_voices()
}
```

## max_clip_voices

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#max_clip_voices)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_max_clip_voices(options: &AudioMixerOptions) -> usize {
    options.max_clip_voices()
}
```

## command_queue_capacity

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#command_queue_capacity)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_queue_capacity(options: &AudioMixerOptions) -> usize {
    options.command_queue_capacity()
}
```

## steal_policy

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#steal_policy)

```rust
use dotrs_audio::{AudioMixerOptions, VoiceStealPolicy};

pub const fn read_steal_policy(options: &AudioMixerOptions) -> VoiceStealPolicy {
    options.steal_policy()
}
```

## pan_law

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#pan_law)

```rust
use dotrs_audio::{AudioMixerOptions, PanLaw};

pub const fn read_pan_law(options: &AudioMixerOptions) -> PanLaw {
    options.pan_law()
}
```

## parameter_smoothing_frames

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#parameter_smoothing_frames)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_smoothing_frames(options: &AudioMixerOptions) -> u32 {
    options.parameter_smoothing_frames()
}
```

## limiter

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#limiter)

```rust
use dotrs_audio::{AudioMixerOptions, MasterLimiterConfig};

pub const fn read_limiter(options: &AudioMixerOptions) -> MasterLimiterConfig {
    options.limiter()
}
```

## soft_clip_mode

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#soft_clip_mode)

```rust
use dotrs_audio::{AudioMixerOptions, SoftClipMode};

pub const fn read_soft_clip_mode(options: &AudioMixerOptions) -> SoftClipMode {
    options.soft_clip_mode()
}
```

## chiptune_enabled

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#chiptune_enabled)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_chiptune_enabled(options: &AudioMixerOptions) -> bool {
    options.chiptune_enabled()
}
```

## general_synth_enabled

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#general_synth_enabled)

```rust
use dotrs_audio::AudioMixerOptions;

pub const fn read_general_synth_enabled(options: &AudioMixerOptions) -> bool {
    options.general_synth_enabled()
}
```

## quota

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#quota)

```rust
use dotrs_audio::{AudioMixerOptions, AudioQuota};

pub const fn read_quota(options: &AudioMixerOptions) -> AudioQuota {
    options.quota()
}
```

## device

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#device)

```rust
use dotrs_audio::{AudioMixerOptions, DeviceSelector};

pub const fn read_device(options: &AudioMixerOptions) -> &DeviceSelector {
    options.device()
}
```

## reconnect_policy

[仕様を見る](../../docs/mixer/AudioMixerOptions.md#reconnect_policy)

```rust
use dotrs_audio::{AudioMixerOptions, ReconnectPolicy};

pub const fn read_reconnect_policy(options: &AudioMixerOptions) -> &ReconnectPolicy {
    options.reconnect_policy()
}
```
