[サンプル集トップ](../../index.md) > [mixer](../index.md) > VoicePlayParams ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/VoicePlayParams.md)

# VoicePlayParams コード例

## new

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#new)

```rust
use dotrs_audio::VoicePlayParams;

pub const DEFAULT_PLAY_PARAMS: VoicePlayParams = VoicePlayParams::new();
```

## with_bus

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_bus)

```rust
use dotrs_audio::{MixerBus, VoicePlayParams};

pub const fn ui_params() -> VoicePlayParams {
    VoicePlayParams::new().with_bus(MixerBus::Ui)
}
```

## with_gain

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_gain)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn quiet_params() -> VoicePlayParams {
    VoicePlayParams::new().with_gain(0.4f32)
}
```

## with_pan

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_pan)

```rust
use dotrs_audio::VoicePlayParams;

pub fn right_panned_params() -> VoicePlayParams {
    VoicePlayParams::new().with_pan(0.6f32)
}
```

## with_pitch_scale

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_pitch_scale)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn pitched_params() -> VoicePlayParams {
    VoicePlayParams::new().with_pitch_scale(1.25f32)
}
```

## with_priority

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_priority)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn high_priority_params() -> VoicePlayParams {
    VoicePlayParams::new().with_priority(240)
}
```

## with_loop_mode

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_loop_mode)

```rust
use dotrs_audio::{LoopMode, VoicePlayParams};

pub const fn looped_params() -> VoicePlayParams {
    VoicePlayParams::new().with_loop_mode(LoopMode::LoopAll)
}
```

## with_chiptune_duck

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_chiptune_duck)

```rust
use dotrs_audio::{ChiptuneChannelMask, VoicePlayParams};

pub const fn ducking_sfx_params() -> VoicePlayParams {
    VoicePlayParams::new().with_chiptune_duck(ChiptuneChannelMask::PULSE1)
}
```

## with_fade_in_frames

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#with_fade_in_frames)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn soft_start_params() -> VoicePlayParams {
    VoicePlayParams::new().with_fade_in_frames(128)
}
```

## bus

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#bus)

```rust
use dotrs_audio::{MixerBus, VoicePlayParams};

pub const fn read_bus(params: VoicePlayParams) -> MixerBus {
    params.bus()
}
```

## gain

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#gain)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn read_gain(params: VoicePlayParams) -> f32 {
    params.gain()
}
```

## pan

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#pan)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn read_pan(params: VoicePlayParams) -> f32 {
    params.pan()
}
```

## pitch_scale

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#pitch_scale)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn read_pitch_scale(params: VoicePlayParams) -> f32 {
    params.pitch_scale()
}
```

## priority

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#priority)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn read_priority(params: VoicePlayParams) -> u8 {
    params.priority()
}
```

## loop_mode

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#loop_mode)

```rust
use dotrs_audio::{LoopMode, VoicePlayParams};

pub const fn read_loop_mode(params: VoicePlayParams) -> LoopMode {
    params.loop_mode()
}
```

## chiptune_duck_mask

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#chiptune_duck_mask)

```rust
use dotrs_audio::{ChiptuneChannelMask, VoicePlayParams};

pub const fn read_duck_mask(params: VoicePlayParams) -> ChiptuneChannelMask {
    params.chiptune_duck_mask()
}
```

## fade_in_frames

[仕様を見る](../../../docs/mixer/types/VoicePlayParams.md#fade_in_frames)

```rust
use dotrs_audio::VoicePlayParams;

pub const fn read_fade_in_frames(params: VoicePlayParams) -> u32 {
    params.fade_in_frames()
}
```
