[サンプル集トップ](../index.md) > [mixer](./index.md) > MixerCommandQueue ｜ [仕様リファレンスへ戻る](../../docs/mixer/MixerCommandQueue.md)

# MixerCommandQueue コード例

## create_pair

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#create_pair)

```rust
use dotrs_audio::{AudioError, AudioQuota, MixerCommandQueue, MixerCommandSender};

pub fn create_ring() -> Result<(MixerCommandQueue, MixerCommandSender), AudioError> {
    let quota = AudioQuota::new();
    MixerCommandQueue::create_pair(128, &quota)
}
```

## pop

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#pop)

```rust
use dotrs_audio::{MixerCommand, MixerCommandQueue};

pub fn drain_one(queue: &mut MixerCommandQueue) -> Option<MixerCommand> {
    queue.pop()
}
```

## mixercommandqueue_capacity

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandqueue_capacity)

```rust
use dotrs_audio::MixerCommandQueue;

pub fn queue_cap(queue: &MixerCommandQueue) -> usize {
    queue.capacity()
}
```

## mixercommandqueue_pending_commands

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandqueue_pending_commands)

```rust
use dotrs_audio::MixerCommandQueue;

pub fn queue_pending(queue: &MixerCommandQueue) -> usize {
    queue.pending_commands()
}
```

## mixercommandqueue_available_commands

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandqueue_available_commands)

```rust
use dotrs_audio::MixerCommandQueue;

pub fn queue_available(queue: &MixerCommandQueue) -> usize {
    queue.available_commands()
}
```

## mixercommandqueue_dropped_commands

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandqueue_dropped_commands)

```rust
use dotrs_audio::MixerCommandQueue;

pub fn queue_dropped(queue: &MixerCommandQueue) -> u64 {
    queue.dropped_commands()
}
```

## send

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send)

```rust
use dotrs_audio::{AudioError, MixerCommand, MixerCommandSender};

pub fn send_pause(sender: &mut MixerCommandSender, paused: bool) -> Result<(), AudioError> {
    sender.send(MixerCommand::SetPaused { paused })
}
```

## play_patch

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#play_patch)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, PatchId, VoicePlayParams};

pub fn trigger_patch(
    sender: &mut MixerCommandSender,
    patch_id: PatchId,
) -> Result<(), AudioError> {
    sender.play_patch(patch_id, VoicePlayParams::new())
}
```

## play_archetype_sfx

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#play_archetype_sfx)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, SfxArchetype, VoicePlayParams};

pub fn trigger_alert(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.play_archetype_sfx(SfxArchetype::Alert, 42, VoicePlayParams::new())
}
```

## play_clip

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#play_clip)

```rust
use dotrs_audio::{AudioError, ClipId, MixerCommandSender, VoicePlayParams};

pub fn trigger_clip(sender: &mut MixerCommandSender, clip_id: ClipId) -> Result<(), AudioError> {
    sender.play_clip(clip_id, VoicePlayParams::new())
}
```

## stop_voice

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#stop_voice)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, VoiceHandle};

pub fn fade_out_voice(
    sender: &mut MixerCommandSender,
    handle: VoiceHandle,
) -> Result<(), AudioError> {
    sender.stop_voice(handle, 256)
}
```

## set_voice_gain

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_voice_gain)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, VoiceHandle};

pub fn update_voice_gain(
    sender: &mut MixerCommandSender,
    handle: VoiceHandle,
) -> Result<(), AudioError> {
    sender.set_voice_gain(handle, 0.5f32)
}
```

## set_voice_pan

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_voice_pan)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, VoiceHandle};

pub fn update_voice_pan(
    sender: &mut MixerCommandSender,
    handle: VoiceHandle,
) -> Result<(), AudioError> {
    sender.set_voice_pan(handle, -0.4f32)
}
```

## set_voice_pitch

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_voice_pitch)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, VoiceHandle};

pub fn update_voice_pitch(
    sender: &mut MixerCommandSender,
    handle: VoiceHandle,
) -> Result<(), AudioError> {
    sender.set_voice_pitch(handle, 1.5f32)
}
```

## set_bus_gain

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_bus_gain)

```rust
use dotrs_audio::{AudioError, MixerBus, MixerCommandSender};

pub fn lower_bgm(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.set_bus_gain(MixerBus::Bgm, 0.45f32)
}
```

## set_bus_pan

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_bus_pan)

```rust
use dotrs_audio::{AudioError, MixerBus, MixerCommandSender};

pub fn pan_sfx_left(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.set_bus_pan(MixerBus::Sfx, -0.3f32)
}
```

## set_bus_mute

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_bus_mute)

```rust
use dotrs_audio::{AudioError, MixerBus, MixerCommandSender};

pub fn mute_ui(sender: &mut MixerCommandSender, muted: bool) -> Result<(), AudioError> {
    sender.set_bus_mute(MixerBus::Ui, muted)
}
```

## set_bus_pitch

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_bus_pitch)

```rust
use dotrs_audio::{AudioError, MixerBus, MixerCommandSender};

pub fn pitch_sfx_bus(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.set_bus_pitch(MixerBus::Sfx, 1.15f32)
}
```

## stop_bus

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#stop_bus)

```rust
use dotrs_audio::{AudioError, MixerBus, MixerCommandSender};

pub fn stop_sfx_bus(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.stop_bus(MixerBus::Sfx, 128)
}
```

## stop_all

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#stop_all)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn silence_all(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.stop_all(256)
}
```

## set_paused

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_paused)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn pause_mixer(sender: &mut MixerCommandSender, paused: bool) -> Result<(), AudioError> {
    sender.set_paused(paused)
}
```

## set_limiter_enabled

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_limiter_enabled)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn toggle_limiter(sender: &mut MixerCommandSender, enabled: bool) -> Result<(), AudioError> {
    sender.set_limiter_enabled(enabled)
}
```

## set_soft_clip_mode

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#set_soft_clip_mode)

```rust
use dotrs_audio::{AudioError, MixerCommandSender, SoftClipMode};

pub fn use_tanh_clip(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.set_soft_clip_mode(SoftClipMode::Tanh)
}
```

## send_set_bgm_tempo_scale

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send_set_bgm_tempo_scale)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn speed_up_bgm(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.send_set_bgm_tempo_scale(1.25f32)
}
```

## send_pause_bgm_sequencer

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send_pause_bgm_sequencer)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn pause_bgm(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.send_pause_bgm_sequencer()
}
```

## send_resume_bgm_sequencer

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send_resume_bgm_sequencer)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn resume_bgm(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.send_resume_bgm_sequencer()
}
```

## send_restart_bgm_sequencer

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send_restart_bgm_sequencer)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn restart_bgm(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.send_restart_bgm_sequencer()
}
```

## send_stop_bgm_sequencer

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send_stop_bgm_sequencer)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn stop_bgm(sender: &mut MixerCommandSender) -> Result<(), AudioError> {
    sender.send_stop_bgm_sequencer()
}
```

## send_set_bgm_track_muted

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#send_set_bgm_track_muted)

```rust
use dotrs_audio::{AudioError, MixerCommandSender};

pub fn mute_bgm_track(
    sender: &mut MixerCommandSender,
    track_index: u8,
) -> Result<(), AudioError> {
    sender.send_set_bgm_track_muted(track_index, true)
}
```

## mixercommandsender_capacity

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandsender_capacity)

```rust
use dotrs_audio::MixerCommandSender;

pub fn sender_cap(sender: &MixerCommandSender) -> usize {
    sender.capacity()
}
```

## mixercommandsender_pending_commands

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandsender_pending_commands)

```rust
use dotrs_audio::MixerCommandSender;

pub fn sender_pending(sender: &MixerCommandSender) -> usize {
    sender.pending_commands()
}
```

## mixercommandsender_available_commands

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandsender_available_commands)

```rust
use dotrs_audio::MixerCommandSender;

pub fn sender_available(sender: &MixerCommandSender) -> usize {
    sender.available_commands()
}
```

## mixercommandsender_dropped_commands

[仕様を見る](../../docs/mixer/MixerCommandQueue.md#mixercommandsender_dropped_commands)

```rust
use dotrs_audio::MixerCommandSender;

pub fn sender_dropped(sender: &MixerCommandSender) -> u64 {
    sender.dropped_commands()
}
```
