[サンプル集トップ](../index.md) > [mixer](./index.md) > AudioMixer ｜ [仕様リファレンスへ戻る](../../docs/mixer/AudioMixer.md)

# AudioMixer コード例

## create

[仕様を見る](../../docs/mixer/AudioMixer.md#create)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioMixerOptions};

pub fn build_default_mixer() -> Result<AudioMixer, AudioError> {
    let options = AudioMixerOptions::new();
    AudioMixer::create(&options)
}
```

## create_with_sender

[仕様を見る](../../docs/mixer/AudioMixer.md#create_with_sender)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioMixerOptions, MixerCommandSender};

pub fn build_mixer_and_sender() -> Result<(AudioMixer, MixerCommandSender), AudioError> {
    let options = AudioMixerOptions::new();
    AudioMixer::create_with_sender(&options)
}
```

## take_command_sender

[仕様を見る](../../docs/mixer/AudioMixer.md#take_command_sender)

```rust
use dotrs_audio::{AudioMixer, MixerCommandSender};

pub fn acquire_sender(mixer: &mut AudioMixer) -> Option<MixerCommandSender> {
    mixer.take_command_sender()
}
```

## sample_rate

[仕様を見る](../../docs/mixer/AudioMixer.md#sample_rate)

```rust
use dotrs_audio::AudioMixer;

pub const fn read_mixer_rate(mixer: &AudioMixer) -> u32 {
    mixer.sample_rate()
}
```

## channels

[仕様を見る](../../docs/mixer/AudioMixer.md#channels)

```rust
use dotrs_audio::AudioMixer;

pub const fn read_mixer_channels(mixer: &AudioMixer) -> u16 {
    mixer.channels()
}
```

## rendered_frames

[仕様を見る](../../docs/mixer/AudioMixer.md#rendered_frames)

```rust
use dotrs_audio::AudioMixer;

pub const fn read_rendered_frames(mixer: &AudioMixer) -> u64 {
    mixer.rendered_frames()
}
```

## is_paused

[仕様を見る](../../docs/mixer/AudioMixer.md#is_paused)

```rust
use dotrs_audio::AudioMixer;

pub const fn check_paused(mixer: &AudioMixer) -> bool {
    mixer.is_paused()
}
```

## pause

[仕様を見る](../../docs/mixer/AudioMixer.md#pause)

```rust
use dotrs_audio::AudioMixer;

pub fn pause_mixer(mixer: &mut AudioMixer) {
    mixer.pause();
}
```

## resume

[仕様を見る](../../docs/mixer/AudioMixer.md#resume)

```rust
use dotrs_audio::AudioMixer;

pub fn resume_mixer(mixer: &mut AudioMixer) {
    mixer.resume();
}
```

## set_paused

[仕様を見る](../../docs/mixer/AudioMixer.md#set_paused)

```rust
use dotrs_audio::AudioMixer;

pub fn configure_paused(mixer: &mut AudioMixer, paused: bool) {
    mixer.set_paused(paused);
}
```

## limiter

[仕様を見る](../../docs/mixer/AudioMixer.md#limiter)

```rust
use dotrs_audio::{AudioMixer, MasterLimiter};

pub const fn inspect_limiter(mixer: &AudioMixer) -> &MasterLimiter {
    mixer.limiter()
}
```

## limiter_mut

[仕様を見る](../../docs/mixer/AudioMixer.md#limiter_mut)

```rust
use dotrs_audio::{AudioMixer, MasterLimiterConfig};

pub fn tighten_limiter(mixer: &mut AudioMixer) {
    let cfg = MasterLimiterConfig::new().with_ceiling(0.95f32);
    mixer.limiter_mut().set_config(cfg);
}
```

## set_limiter_enabled

[仕様を見る](../../docs/mixer/AudioMixer.md#set_limiter_enabled)

```rust
use dotrs_audio::AudioMixer;

pub fn toggle_limiter(mixer: &mut AudioMixer, enabled: bool) {
    mixer.set_limiter_enabled(enabled);
}
```

## soft_clip_mode

[仕様を見る](../../docs/mixer/AudioMixer.md#soft_clip_mode)

```rust
use dotrs_audio::{AudioMixer, SoftClipMode};

pub const fn read_soft_clip(mixer: &AudioMixer) -> SoftClipMode {
    mixer.soft_clip_mode()
}
```

## set_soft_clip_mode

[仕様を見る](../../docs/mixer/AudioMixer.md#set_soft_clip_mode)

```rust
use dotrs_audio::{AudioMixer, SoftClipMode};

pub fn use_tanh_soft_clip(mixer: &mut AudioMixer) {
    mixer.set_soft_clip_mode(SoftClipMode::Tanh);
}
```

## register_patch

[仕様を見る](../../docs/mixer/AudioMixer.md#register_patch)

```rust
use dotrs_audio::{AudioError, AudioMixer, PatchId, SfxPatchBuilder};

pub fn add_blip_patch(mixer: &mut AudioMixer) -> Result<PatchId, AudioError> {
    let patch = SfxPatchBuilder::blip(880.0f32, 0.08f32);
    mixer.register_patch(patch)
}
```

## replace_patch

[仕様を見る](../../docs/mixer/AudioMixer.md#replace_patch)

```rust
use dotrs_audio::{AudioError, AudioMixer, PatchId, SfxPatchBuilder};

pub fn swap_patch(mixer: &mut AudioMixer, id: PatchId) -> Result<(), AudioError> {
    let patch = SfxPatchBuilder::chime(660.0f32, 7.0f32, 0.18f32);
    mixer.replace_patch(id, patch)
}
```

## patch

[仕様を見る](../../docs/mixer/AudioMixer.md#patch)

```rust
use dotrs_audio::{AudioMixer, PatchId, SynthPatch};

pub fn get_patch(mixer: &AudioMixer, id: PatchId) -> Option<&SynthPatch> {
    mixer.patch(id)
}
```

## patch_count

[仕様を見る](../../docs/mixer/AudioMixer.md#patch_count)

```rust
use dotrs_audio::AudioMixer;

pub fn count_patches(mixer: &AudioMixer) -> usize {
    mixer.patch_count()
}
```

## register_clip

[仕様を見る](../../docs/mixer/AudioMixer.md#register_clip)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioQuota, ClipId, PcmClip};

pub fn add_pulse_clip(mixer: &mut AudioMixer) -> Result<ClipId, AudioError> {
    let samples = [0.0f32, 0.5, 0.5, 0.0, -0.5, -0.5];
    let clip = PcmClip::create_from_f32(&samples, mixer.sample_rate(), 1, &AudioQuota::new())?;
    mixer.register_clip(clip)
}
```

## replace_clip

[仕様を見る](../../docs/mixer/AudioMixer.md#replace_clip)

```rust
use dotrs_audio::{AudioError, AudioMixer, ClipId, PcmClip};

pub fn swap_clip(mixer: &mut AudioMixer, id: ClipId, clip: PcmClip) -> Result<(), AudioError> {
    mixer.replace_clip(id, clip)
}
```

## clip

[仕様を見る](../../docs/mixer/AudioMixer.md#clip)

```rust
use dotrs_audio::{AudioMixer, ClipId, PcmClip};

pub fn get_clip(mixer: &AudioMixer, id: ClipId) -> Option<&PcmClip> {
    mixer.clip(id)
}
```

## clip_count

[仕様を見る](../../docs/mixer/AudioMixer.md#clip_count)

```rust
use dotrs_audio::AudioMixer;

pub fn count_clips(mixer: &AudioMixer) -> usize {
    mixer.clip_count()
}
```

## chiptune_synth

[仕様を見る](../../docs/mixer/AudioMixer.md#chiptune_synth)

```rust
use dotrs_audio::{AudioMixer, ChiptuneSynth};

pub const fn inspect_chiptune(mixer: &AudioMixer) -> &ChiptuneSynth {
    mixer.chiptune_synth()
}
```

## chiptune_synth_mut

[仕様を見る](../../docs/mixer/AudioMixer.md#chiptune_synth_mut)

```rust
use dotrs_audio::{AudioMixer, ChiptuneSynth};

pub fn mutate_chiptune(mixer: &mut AudioMixer) -> &mut ChiptuneSynth {
    mixer.chiptune_synth_mut()
}
```

## set_chiptune_bus

[仕様を見る](../../docs/mixer/AudioMixer.md#set_chiptune_bus)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn route_chiptune(mixer: &mut AudioMixer) {
    mixer.set_chiptune_bus(MixerBus::Bgm);
}
```

## set_chiptune_gain

[仕様を見る](../../docs/mixer/AudioMixer.md#set_chiptune_gain)

```rust
use dotrs_audio::AudioMixer;

pub fn dim_chiptune(mixer: &mut AudioMixer) {
    mixer.set_chiptune_gain(0.75f32);
}
```

## set_chiptune_pan

[仕様を見る](../../docs/mixer/AudioMixer.md#set_chiptune_pan)

```rust
use dotrs_audio::AudioMixer;

pub fn pan_chiptune(mixer: &mut AudioMixer) {
    mixer.set_chiptune_pan(-0.15f32);
}
```

## set_chiptune_enabled

[仕様を見る](../../docs/mixer/AudioMixer.md#set_chiptune_enabled)

```rust
use dotrs_audio::AudioMixer;

pub fn toggle_chiptune(mixer: &mut AudioMixer, enabled: bool) {
    mixer.set_chiptune_enabled(enabled);
}
```

## set_chiptune_base_duck_mask

[仕様を見る](../../docs/mixer/AudioMixer.md#set_chiptune_base_duck_mask)

```rust
use dotrs_audio::{AudioMixer, ChiptuneChannelMask};

pub fn duck_pulse1(mixer: &mut AudioMixer) {
    mixer.set_chiptune_base_duck_mask(ChiptuneChannelMask::PULSE1);
}
```

## general_synth

[仕様を見る](../../docs/mixer/AudioMixer.md#general_synth)

```rust
use dotrs_audio::{AudioMixer, GeneralSynth};

pub const fn inspect_general_synth(mixer: &AudioMixer) -> &GeneralSynth {
    mixer.general_synth()
}
```

## general_synth_mut

[仕様を見る](../../docs/mixer/AudioMixer.md#general_synth_mut)

```rust
use dotrs_audio::{AudioMixer, GeneralSynth};

pub fn mutate_general_synth(mixer: &mut AudioMixer) -> &mut GeneralSynth {
    mixer.general_synth_mut()
}
```

## set_general_synth_bus

[仕様を見る](../../docs/mixer/AudioMixer.md#set_general_synth_bus)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn route_general_synth(mixer: &mut AudioMixer) {
    mixer.set_general_synth_bus(MixerBus::Bgm);
}
```

## set_general_synth_gain

[仕様を見る](../../docs/mixer/AudioMixer.md#set_general_synth_gain)

```rust
use dotrs_audio::AudioMixer;

pub fn dim_general_synth(mixer: &mut AudioMixer) {
    mixer.set_general_synth_gain(0.8f32);
}
```

## set_general_synth_pan

[仕様を見る](../../docs/mixer/AudioMixer.md#set_general_synth_pan)

```rust
use dotrs_audio::AudioMixer;

pub fn pan_general_synth(mixer: &mut AudioMixer) {
    mixer.set_general_synth_pan(0.15f32);
}
```

## set_general_synth_enabled

[仕様を見る](../../docs/mixer/AudioMixer.md#set_general_synth_enabled)

```rust
use dotrs_audio::AudioMixer;

pub fn toggle_general_synth(mixer: &mut AudioMixer, enabled: bool) {
    mixer.set_general_synth_enabled(enabled);
}
```

## set_bus_gain

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bus_gain)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn set_bgm_volume(mixer: &mut AudioMixer, gain: f32) {
    mixer.set_bus_gain(MixerBus::Bgm, gain);
}
```

## set_bus_pan

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bus_pan)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn pan_ui_bus(mixer: &mut AudioMixer) {
    mixer.set_bus_pan(MixerBus::Ui, 0.25f32);
}
```

## set_bus_mute

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bus_mute)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn mute_bgm(mixer: &mut AudioMixer, muted: bool) {
    mixer.set_bus_mute(MixerBus::Bgm, muted);
}
```

## set_bus_pitch

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bus_pitch)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn shift_sfx_pitch(mixer: &mut AudioMixer) {
    mixer.set_bus_pitch(MixerBus::Sfx, 1.2f32);
}
```

## bus_config

[仕様を見る](../../docs/mixer/AudioMixer.md#bus_config)

```rust
use dotrs_audio::{AudioMixer, BusConfig, MixerBus};

pub fn snapshot_sfx_bus(mixer: &AudioMixer) -> BusConfig {
    mixer.bus_config(MixerBus::Sfx)
}
```

## play_patch

[仕様を見る](../../docs/mixer/AudioMixer.md#play_patch)

```rust
use dotrs_audio::{AudioMixer, PatchId, VoiceHandle, VoicePlayParams};

pub fn trigger_registered_patch(mixer: &mut AudioMixer, id: PatchId) -> Option<VoiceHandle> {
    mixer.play_patch(id, VoicePlayParams::new())
}
```

## play_patch_direct

[仕様を見る](../../docs/mixer/AudioMixer.md#play_patch_direct)

```rust
use dotrs_audio::{AudioMixer, SfxPatchBuilder, VoiceHandle, VoicePlayParams};

pub fn trigger_inline_blip(mixer: &mut AudioMixer) -> Option<VoiceHandle> {
    let patch = SfxPatchBuilder::blip(1_046.5f32, 0.06f32);
    mixer.play_patch_direct(&patch, VoicePlayParams::new())
}
```

## play_archetype_sfx

[仕様を見る](../../docs/mixer/AudioMixer.md#play_archetype_sfx)

```rust
use dotrs_audio::{AudioMixer, SfxArchetype, VoiceHandle, VoicePlayParams};

pub fn trigger_laser(mixer: &mut AudioMixer, seed: u64) -> Option<VoiceHandle> {
    mixer.play_archetype_sfx(SfxArchetype::Laser, seed, VoicePlayParams::new())
}
```

## play_clip

[仕様を見る](../../docs/mixer/AudioMixer.md#play_clip)

```rust
use dotrs_audio::{AudioMixer, ClipId, LoopMode, VoiceHandle, VoicePlayParams};

pub fn start_looped_clip(mixer: &mut AudioMixer, id: ClipId) -> Option<VoiceHandle> {
    let params = VoicePlayParams::new().with_loop_mode(LoopMode::LoopAll);
    mixer.play_clip(id, params)
}
```

## is_voice_active

[仕様を見る](../../docs/mixer/AudioMixer.md#is_voice_active)

```rust
use dotrs_audio::{AudioMixer, VoiceHandle};

pub fn check_voice(mixer: &AudioMixer, handle: VoiceHandle) -> bool {
    mixer.is_voice_active(handle)
}
```

## active_synth_voices

[仕様を見る](../../docs/mixer/AudioMixer.md#active_synth_voices)

```rust
use dotrs_audio::AudioMixer;

pub fn count_active_synth(mixer: &AudioMixer) -> usize {
    mixer.active_synth_voices()
}
```

## active_clip_voices

[仕様を見る](../../docs/mixer/AudioMixer.md#active_clip_voices)

```rust
use dotrs_audio::AudioMixer;

pub fn count_active_clips(mixer: &AudioMixer) -> usize {
    mixer.active_clip_voices()
}
```

## active_total_voices

[仕様を見る](../../docs/mixer/AudioMixer.md#active_total_voices)

```rust
use dotrs_audio::AudioMixer;

pub fn count_all_active_voices(mixer: &AudioMixer) -> usize {
    mixer.active_total_voices()
}
```

## stop_voice

[仕様を見る](../../docs/mixer/AudioMixer.md#stop_voice)

```rust
use dotrs_audio::{AudioMixer, VoiceHandle};

pub fn fade_voice_out(mixer: &mut AudioMixer, handle: VoiceHandle) -> bool {
    mixer.stop_voice(handle, 256)
}
```

## set_voice_gain

[仕様を見る](../../docs/mixer/AudioMixer.md#set_voice_gain)

```rust
use dotrs_audio::{AudioMixer, VoiceHandle};

pub fn adjust_voice_gain(mixer: &mut AudioMixer, handle: VoiceHandle) -> bool {
    mixer.set_voice_gain(handle, 0.6f32)
}
```

## set_voice_pan

[仕様を見る](../../docs/mixer/AudioMixer.md#set_voice_pan)

```rust
use dotrs_audio::{AudioMixer, VoiceHandle};

pub fn adjust_voice_pan(mixer: &mut AudioMixer, handle: VoiceHandle) -> bool {
    mixer.set_voice_pan(handle, -0.5f32)
}
```

## set_voice_pitch

[仕様を見る](../../docs/mixer/AudioMixer.md#set_voice_pitch)

```rust
use dotrs_audio::{AudioMixer, VoiceHandle};

pub fn adjust_voice_pitch(mixer: &mut AudioMixer, handle: VoiceHandle) -> bool {
    mixer.set_voice_pitch(handle, 1.25f32)
}
```

## stop_bus

[仕様を見る](../../docs/mixer/AudioMixer.md#stop_bus)

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn stop_all_sfx(mixer: &mut AudioMixer) {
    mixer.stop_bus(MixerBus::Sfx, 128);
}
```

## stop_all

[仕様を見る](../../docs/mixer/AudioMixer.md#stop_all)

```rust
use dotrs_audio::AudioMixer;

pub fn stop_everything(mixer: &mut AudioMixer) {
    mixer.stop_all(256);
}
```

## play_bgm_mml

[仕様を見る](../../docs/mixer/AudioMixer.md#play_bgm_mml)

```rust
use dotrs_audio::{AudioError, AudioMixer, SequencerLoopMode};

pub fn start_chiptune_bgm(mixer: &mut AudioMixer) -> Result<(), AudioError> {
    mixer.play_bgm_mml("P1: T120 O4 L8 CDEFGAB>C", SequencerLoopMode::Infinite)
}
```

## play_bgm_synth_mml

[仕様を見る](../../docs/mixer/AudioMixer.md#play_bgm_synth_mml)

```rust
use dotrs_audio::{AudioError, AudioMixer, SequencerLoopMode};

pub fn start_synth_bgm(mixer: &mut AudioMixer) -> Result<(), AudioError> {
    mixer.play_bgm_synth_mml("S1: T120 O4 L4 CEG>C", SequencerLoopMode::Infinite)
}
```

## play_bgm_score

[仕様を見る](../../docs/mixer/AudioMixer.md#play_bgm_score)

```rust
use dotrs_audio::{AudioError, AudioMixer, SequencerLoopMode, SongScore};

pub fn start_score_bgm(mixer: &mut AudioMixer, score: SongScore) -> Result<(), AudioError> {
    mixer.play_bgm_score(score, SequencerLoopMode::OneShot)
}
```

## set_bgm_chiptune_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bgm_chiptune_sequencer)

```rust
use dotrs_audio::{AudioMixer, ChiptuneSequencer};

pub fn attach_chiptune_seq(mixer: &mut AudioMixer, seq: ChiptuneSequencer) {
    mixer.set_bgm_chiptune_sequencer(seq);
}
```

## set_bgm_synth_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bgm_synth_sequencer)

```rust
use dotrs_audio::{AudioMixer, SynthSequencer};

pub fn attach_synth_seq(mixer: &mut AudioMixer, seq: SynthSequencer) {
    mixer.set_bgm_synth_sequencer(seq);
}
```

## clear_bgm_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#clear_bgm_sequencer)

```rust
use dotrs_audio::AudioMixer;

pub fn detach_bgm_seq(mixer: &mut AudioMixer) {
    mixer.clear_bgm_sequencer();
}
```

## set_bgm_tempo_scale

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bgm_tempo_scale)

```rust
use dotrs_audio::AudioMixer;

pub fn accelerate_bgm(mixer: &mut AudioMixer) {
    mixer.set_bgm_tempo_scale(1.25f32);
}
```

## bgm_tempo_scale

[仕様を見る](../../docs/mixer/AudioMixer.md#bgm_tempo_scale)

```rust
use dotrs_audio::AudioMixer;

pub const fn read_bgm_tempo_scale(mixer: &AudioMixer) -> f32 {
    mixer.bgm_tempo_scale()
}
```

## pause_bgm_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#pause_bgm_sequencer)

```rust
use dotrs_audio::AudioMixer;

pub fn pause_bgm(mixer: &mut AudioMixer) {
    mixer.pause_bgm_sequencer();
}
```

## resume_bgm_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#resume_bgm_sequencer)

```rust
use dotrs_audio::AudioMixer;

pub fn resume_bgm(mixer: &mut AudioMixer) {
    mixer.resume_bgm_sequencer();
}
```

## restart_bgm_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#restart_bgm_sequencer)

```rust
use dotrs_audio::AudioMixer;

pub fn restart_bgm(mixer: &mut AudioMixer) {
    mixer.restart_bgm_sequencer();
}
```

## stop_bgm_sequencer

[仕様を見る](../../docs/mixer/AudioMixer.md#stop_bgm_sequencer)

```rust
use dotrs_audio::AudioMixer;

pub fn stop_bgm(mixer: &mut AudioMixer) {
    mixer.stop_bgm_sequencer();
}
```

## set_bgm_track_muted

[仕様を見る](../../docs/mixer/AudioMixer.md#set_bgm_track_muted)

```rust
use dotrs_audio::AudioMixer;

pub fn mute_first_bgm_track(mixer: &mut AudioMixer) {
    mixer.set_bgm_track_muted(0, true);
}
```

## bgm_sequencer_state

[仕様を見る](../../docs/mixer/AudioMixer.md#bgm_sequencer_state)

```rust
use dotrs_audio::{AudioMixer, SequencerState};

pub fn read_bgm_state(mixer: &AudioMixer) -> Option<SequencerState> {
    mixer.bgm_sequencer_state()
}
```

## bgm_sequencer_tick

[仕様を見る](../../docs/mixer/AudioMixer.md#bgm_sequencer_tick)

```rust
use dotrs_audio::AudioMixer;

pub fn read_bgm_tick(mixer: &AudioMixer) -> u64 {
    mixer.bgm_sequencer_tick()
}
```

## bgm_sequencer_completed_loops

[仕様を見る](../../docs/mixer/AudioMixer.md#bgm_sequencer_completed_loops)

```rust
use dotrs_audio::AudioMixer;

pub fn read_bgm_loops(mixer: &AudioMixer) -> u32 {
    mixer.bgm_sequencer_completed_loops()
}
```

## create_with_output

[仕様を見る](../../docs/mixer/AudioMixer.md#create_with_output)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioMixerOptions, AudioOutputOptions};

pub fn build_mixer_with_output() -> Result<AudioMixer, AudioError> {
    let mixer_opts = AudioMixerOptions::new();
    let out_opts = AudioOutputOptions::new();
    AudioMixer::create_with_output(&mixer_opts, &out_opts)
}
```

## open_output

[仕様を見る](../../docs/mixer/AudioMixer.md#open_output)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioOutputOptions};

pub fn connect_new_output(mixer: &mut AudioMixer) -> Result<(), AudioError> {
    let out_opts = AudioOutputOptions::new();
    mixer.open_output(&out_opts)
}
```

## attach_output_stream

[仕様を見る](../../docs/mixer/AudioMixer.md#attach_output_stream)

```rust
use dotrs_audio::{AudioMixer, AudioOutputStream};

pub fn attach_stream(mixer: &mut AudioMixer, stream: AudioOutputStream) {
    mixer.attach_output_stream(stream);
}
```

## detach_output_stream

[仕様を見る](../../docs/mixer/AudioMixer.md#detach_output_stream)

```rust
use dotrs_audio::{AudioMixer, AudioOutputStream};

pub fn detach_stream(mixer: &mut AudioMixer) -> Option<AudioOutputStream> {
    mixer.detach_output_stream()
}
```

## close_output

[仕様を見る](../../docs/mixer/AudioMixer.md#close_output)

```rust
use dotrs_audio::AudioMixer;

pub fn close_attached_output(mixer: &mut AudioMixer) {
    mixer.close_output();
}
```

## output_stream

[仕様を見る](../../docs/mixer/AudioMixer.md#output_stream)

```rust
use dotrs_audio::{AudioMixer, AudioOutputStream};

pub const fn inspect_output(mixer: &AudioMixer) -> Option<&AudioOutputStream> {
    mixer.output_stream()
}
```

## output_stream_mut

[仕様を見る](../../docs/mixer/AudioMixer.md#output_stream_mut)

```rust
use dotrs_audio::{AudioMixer, AudioOutputStream};

pub fn mutate_output(mixer: &mut AudioMixer) -> Option<&mut AudioOutputStream> {
    mixer.output_stream_mut()
}
```

## fill_output

[仕様を見る](../../docs/mixer/AudioMixer.md#fill_output)

```rust
use dotrs_audio::{AudioError, AudioMixer};

pub fn push_available_frames(mixer: &mut AudioMixer) -> Result<usize, AudioError> {
    mixer.fill_output()
}
```

## fill_output_up_to

[仕様を見る](../../docs/mixer/AudioMixer.md#fill_output_up_to)

```rust
use dotrs_audio::{AudioError, AudioMixer};

pub fn top_up_output(mixer: &mut AudioMixer) -> Result<usize, AudioError> {
    mixer.fill_output_up_to(2_048)
}
```

## pump_output_device_frames

[仕様を見る](../../docs/mixer/AudioMixer.md#pump_output_device_frames)

```rust
use dotrs_audio::{AudioError, AudioMixer};

pub fn pump_frames(mixer: &mut AudioMixer) -> Result<usize, AudioError> {
    mixer.pump_output_device_frames(480)
}
```

## active_device_id

[仕様を見る](../../docs/mixer/AudioMixer.md#active_device_id)

```rust
use dotrs_audio::{AudioDeviceId, AudioMixer};

pub fn read_device_id(mixer: &AudioMixer) -> Option<&AudioDeviceId> {
    mixer.active_device_id()
}
```

## active_device_name

[仕様を見る](../../docs/mixer/AudioMixer.md#active_device_name)

```rust
use dotrs_audio::AudioMixer;

pub fn read_device_name(mixer: &AudioMixer) -> Option<&str> {
    mixer.active_device_name()
}
```

## effective_share_mode

[仕様を見る](../../docs/mixer/AudioMixer.md#effective_share_mode)

```rust
use dotrs_audio::{AudioMixer, ShareMode};

pub fn read_share_mode(mixer: &AudioMixer) -> Option<ShareMode> {
    mixer.effective_share_mode()
}
```

## is_reconnecting

[仕様を見る](../../docs/mixer/AudioMixer.md#is_reconnecting)

```rust
use dotrs_audio::AudioMixer;

pub fn check_reconnecting(mixer: &AudioMixer) -> bool {
    mixer.is_reconnecting()
}
```

## reconnect_count

[仕様を見る](../../docs/mixer/AudioMixer.md#reconnect_count)

```rust
use dotrs_audio::AudioMixer;

pub fn read_reconnect_count(mixer: &AudioMixer) -> u64 {
    mixer.reconnect_count()
}
```

## reconnect_attempts

[仕様を見る](../../docs/mixer/AudioMixer.md#reconnect_attempts)

```rust
use dotrs_audio::AudioMixer;

pub fn read_reconnect_attempts(mixer: &AudioMixer) -> u32 {
    mixer.reconnect_attempts()
}
```

## try_reconnect_now

[仕様を見る](../../docs/mixer/AudioMixer.md#try_reconnect_now)

```rust
use dotrs_audio::{AudioError, AudioMixer};

pub fn reconnect_once(mixer: &mut AudioMixer) -> Result<bool, AudioError> {
    mixer.try_reconnect_now()
}
```

## drain_commands

[仕様を見る](../../docs/mixer/AudioMixer.md#drain_commands)

```rust
use dotrs_audio::AudioMixer;

pub fn apply_pending_commands(mixer: &mut AudioMixer) -> usize {
    mixer.drain_commands()
}
```

## render_interleaved

[仕様を見る](../../docs/mixer/AudioMixer.md#render_interleaved)

```rust
use dotrs_audio::{AudioError, AudioMixer};

pub fn render_stereo_block(mixer: &mut AudioMixer) -> Result<usize, AudioError> {
    let mut buffer = [0.0f32; 128];
    mixer.render_interleaved(&mut buffer)
}
```

## render_mono

[仕様を見る](../../docs/mixer/AudioMixer.md#render_mono)

```rust
use dotrs_audio::{AudioError, AudioMixer};

pub fn render_mono_block(mixer: &mut AudioMixer) -> Result<usize, AudioError> {
    let mut buffer = [0.0f32; 64];
    mixer.render_mono(&mut buffer)
}
```

## render_frames_to_stream

[仕様を見る](../../docs/mixer/AudioMixer.md#render_frames_to_stream)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioOutputStream};

pub fn render_to_stream(
    mixer: &mut AudioMixer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    mixer.render_frames_to_stream(stream, 512)
}
```

## fill_stream

[仕様を見る](../../docs/mixer/AudioMixer.md#fill_stream)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioOutputStream};

pub fn fill_external_stream(
    mixer: &mut AudioMixer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    mixer.fill_stream(stream)
}
```

## fill_stream_up_to

[仕様を見る](../../docs/mixer/AudioMixer.md#fill_stream_up_to)

```rust
use dotrs_audio::{AudioError, AudioMixer, AudioOutputStream};

pub fn top_up_external_stream(
    mixer: &mut AudioMixer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    mixer.fill_stream_up_to(stream, 1_024)
}
```

## synthsource_sample_rate

[仕様を見る](../../docs/mixer/AudioMixer.md#synthsource_sample_rate)

```rust
use dotrs_audio::{AudioMixer, SynthSource};

pub fn source_rate(mixer: &AudioMixer) -> u32 {
    SynthSource::sample_rate(mixer)
}
```

## synthsource_channels

[仕様を見る](../../docs/mixer/AudioMixer.md#synthsource_channels)

```rust
use dotrs_audio::{AudioMixer, SynthSource};

pub fn source_channels(mixer: &AudioMixer) -> u16 {
    SynthSource::channels(mixer)
}
```

## synthsource_render_frames_f32

[仕様を見る](../../docs/mixer/AudioMixer.md#synthsource_render_frames_f32)

```rust
use dotrs_audio::{AudioMixer, SynthError, SynthSource};

pub fn render_as_source_f32(mixer: &mut AudioMixer) -> Result<usize, SynthError> {
    let mut buffer = [0.0f32; 128];
    SynthSource::render_frames_f32(mixer, &mut buffer)
}
```

## synthsource_render_frames_i16

[仕様を見る](../../docs/mixer/AudioMixer.md#synthsource_render_frames_i16)

```rust
use dotrs_audio::{AudioMixer, SynthError, SynthSource};

pub fn render_as_source_i16(mixer: &mut AudioMixer) -> Result<usize, SynthError> {
    let mut buffer = [0i16; 128];
    SynthSource::render_frames_i16(mixer, &mut buffer)
}
```
