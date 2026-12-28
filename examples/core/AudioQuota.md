[サンプル集トップ](../index.md) > [core](./index.md) > AudioQuota ｜ [仕様リファレンスへ戻る](../../docs/core/AudioQuota.md)

# AudioQuota コード例

## new

[仕様を見る](../../docs/core/AudioQuota.md#new)

```rust
use dotrs_audio::AudioQuota;

pub const DEFAULT_QUOTA: AudioQuota = AudioQuota::new();
```

## with_max_sample_rate

[仕様を見る](../../docs/core/AudioQuota.md#with_max_sample_rate)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_96K: AudioQuota = AudioQuota::new().with_max_sample_rate(96_000);
```

## with_max_channels

[仕様を見る](../../docs/core/AudioQuota.md#with_max_channels)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_STEREO: AudioQuota = AudioQuota::new().with_max_channels(2);
```

## with_max_ring_buffer_frames

[仕様を見る](../../docs/core/AudioQuota.md#with_max_ring_buffer_frames)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_RING: AudioQuota = AudioQuota::new().with_max_ring_buffer_frames(65_536);
```

## with_max_wav_bytes

[仕様を見る](../../docs/core/AudioQuota.md#with_max_wav_bytes)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_WAV: AudioQuota = AudioQuota::new().with_max_wav_bytes(16 * 1024 * 1024);
```

## with_max_mixer_voices

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mixer_voices)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_VOICES: AudioQuota = AudioQuota::new().with_max_mixer_voices(32);
```

## with_max_mixer_patches

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mixer_patches)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_PATCHES: AudioQuota = AudioQuota::new().with_max_mixer_patches(128);
```

## with_max_mixer_clips

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mixer_clips)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_CLIPS: AudioQuota = AudioQuota::new().with_max_mixer_clips(64);
```

## with_max_clip_samples

[仕様を見る](../../docs/core/AudioQuota.md#with_max_clip_samples)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_CLIP_SAMPLES: AudioQuota = AudioQuota::new().with_max_clip_samples(1_048_576);
```

## with_max_mixer_command_capacity

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mixer_command_capacity)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_CMD: AudioQuota = AudioQuota::new().with_max_mixer_command_capacity(4_096);
```

## with_max_mml_source_bytes

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mml_source_bytes)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_MML_BYTES: AudioQuota = AudioQuota::new().with_max_mml_source_bytes(65_536);
```

## with_max_sequencer_tracks

[仕様を見る](../../docs/core/AudioQuota.md#with_max_sequencer_tracks)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_TRACKS: AudioQuota = AudioQuota::new().with_max_sequencer_tracks(8);
```

## with_max_events_per_track

[仕様を見る](../../docs/core/AudioQuota.md#with_max_events_per_track)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_EVENTS: AudioQuota = AudioQuota::new().with_max_events_per_track(16_384);
```

## with_max_mml_loop_depth

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mml_loop_depth)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_LOOP_DEPTH: AudioQuota = AudioQuota::new().with_max_mml_loop_depth(4);
```

## with_max_mml_loop_iterations

[仕様を見る](../../docs/core/AudioQuota.md#with_max_mml_loop_iterations)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_LOOP_ITER: AudioQuota = AudioQuota::new().with_max_mml_loop_iterations(64);
```

## with_max_capture_memory_frames

[仕様を見る](../../docs/core/AudioQuota.md#with_max_capture_memory_frames)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_CAPTURE: AudioQuota = AudioQuota::new().with_max_capture_memory_frames(262_144);
```

## with_max_device_id_bytes

[仕様を見る](../../docs/core/AudioQuota.md#with_max_device_id_bytes)

```rust
use dotrs_audio::AudioQuota;

pub const QUOTA_DEV_ID: AudioQuota = AudioQuota::new().with_max_device_id_bytes(256);
```

## max_sample_rate

[仕様を見る](../../docs/core/AudioQuota.md#max_sample_rate)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_sample_rate() -> u32 {
    AudioQuota::new().max_sample_rate()
}
```

## max_channels

[仕様を見る](../../docs/core/AudioQuota.md#max_channels)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_channels() -> u16 {
    AudioQuota::new().max_channels()
}
```

## max_ring_buffer_frames

[仕様を見る](../../docs/core/AudioQuota.md#max_ring_buffer_frames)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_ring_frames() -> usize {
    AudioQuota::new().max_ring_buffer_frames()
}
```

## max_wav_bytes

[仕様を見る](../../docs/core/AudioQuota.md#max_wav_bytes)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_wav_bytes() -> usize {
    AudioQuota::new().max_wav_bytes()
}
```

## max_mixer_voices

[仕様を見る](../../docs/core/AudioQuota.md#max_mixer_voices)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mixer_voices() -> usize {
    AudioQuota::new().max_mixer_voices()
}
```

## max_mixer_patches

[仕様を見る](../../docs/core/AudioQuota.md#max_mixer_patches)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mixer_patches() -> usize {
    AudioQuota::new().max_mixer_patches()
}
```

## max_mixer_clips

[仕様を見る](../../docs/core/AudioQuota.md#max_mixer_clips)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mixer_clips() -> usize {
    AudioQuota::new().max_mixer_clips()
}
```

## max_clip_samples

[仕様を見る](../../docs/core/AudioQuota.md#max_clip_samples)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_clip_samples() -> usize {
    AudioQuota::new().max_clip_samples()
}
```

## max_mixer_command_capacity

[仕様を見る](../../docs/core/AudioQuota.md#max_mixer_command_capacity)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mixer_cmd_cap() -> usize {
    AudioQuota::new().max_mixer_command_capacity()
}
```

## max_mml_source_bytes

[仕様を見る](../../docs/core/AudioQuota.md#max_mml_source_bytes)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mml_source_bytes() -> usize {
    AudioQuota::new().max_mml_source_bytes()
}
```

## max_sequencer_tracks

[仕様を見る](../../docs/core/AudioQuota.md#max_sequencer_tracks)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_sequencer_tracks() -> usize {
    AudioQuota::new().max_sequencer_tracks()
}
```

## max_events_per_track

[仕様を見る](../../docs/core/AudioQuota.md#max_events_per_track)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_events_per_track() -> usize {
    AudioQuota::new().max_events_per_track()
}
```

## max_mml_loop_depth

[仕様を見る](../../docs/core/AudioQuota.md#max_mml_loop_depth)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mml_loop_depth() -> usize {
    AudioQuota::new().max_mml_loop_depth()
}
```

## max_mml_loop_iterations

[仕様を見る](../../docs/core/AudioQuota.md#max_mml_loop_iterations)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_mml_loop_iterations() -> u32 {
    AudioQuota::new().max_mml_loop_iterations()
}
```

## max_capture_memory_frames

[仕様を見る](../../docs/core/AudioQuota.md#max_capture_memory_frames)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_capture_memory_frames() -> usize {
    AudioQuota::new().max_capture_memory_frames()
}
```

## max_device_id_bytes

[仕様を見る](../../docs/core/AudioQuota.md#max_device_id_bytes)

```rust
use dotrs_audio::AudioQuota;

pub const fn read_max_device_id_bytes() -> usize {
    AudioQuota::new().max_device_id_bytes()
}
```

## validate_sample_rate

[仕様を見る](../../docs/core/AudioQuota.md#validate_sample_rate)

`0` は `InvalidSampleRate`、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioErrorKind, AudioQuota};

pub const fn check_sample_rate(rate: u32) -> Result<(), AudioErrorKind> {
    match AudioQuota::new().validate_sample_rate(rate) {
        Ok(()) => Ok(()),
        Err(err) => Err(err.kind()),
    }
}
```

## validate_channels

[仕様を見る](../../docs/core/AudioQuota.md#validate_channels)

`0` は `InvalidChannelCount`、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_channels(channels: u16) -> Result<(), AudioError> {
    AudioQuota::new().validate_channels(channels)
}
```

## validate_ring_frames

[仕様を見る](../../docs/core/AudioQuota.md#validate_ring_frames)

`0` は `InvalidBufferFrames`、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_ring_frames(frames: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_ring_frames(frames)
}
```

## validate_wav_bytes

[仕様を見る](../../docs/core/AudioQuota.md#validate_wav_bytes)

`0` バイトは許可され、上限超過のみ `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_wav_bytes() -> Result<(), AudioError> {
    let quota = AudioQuota::new();
    match quota.validate_wav_bytes(0) {
        Ok(()) => quota.validate_wav_bytes(44),
        Err(err) => Err(err),
    }
}
```

## validate_mixer_voices

[仕様を見る](../../docs/core/AudioQuota.md#validate_mixer_voices)

`0` は許可され、上限超過のみ `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_mixer_voices(voices: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_mixer_voices(voices)
}
```

## validate_mixer_patches

[仕様を見る](../../docs/core/AudioQuota.md#validate_mixer_patches)

`0` は許可され、上限超過のみ `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_mixer_patches(patches: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_mixer_patches(patches)
}
```

## validate_mixer_clips

[仕様を見る](../../docs/core/AudioQuota.md#validate_mixer_clips)

`0` は許可され、上限超過のみ `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_mixer_clips(clips: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_mixer_clips(clips)
}
```

## validate_clip_samples

[仕様を見る](../../docs/core/AudioQuota.md#validate_clip_samples)

`0` は `InvalidDataLength`、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_clip_samples(samples: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_clip_samples(samples)
}
```

## validate_mixer_command_capacity

[仕様を見る](../../docs/core/AudioQuota.md#validate_mixer_command_capacity)

`0` は `InvalidParameter`、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_mixer_cmd_cap(capacity: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_mixer_command_capacity(capacity)
}
```

## validate_mml_source_bytes

[仕様を見る](../../docs/core/AudioQuota.md#validate_mml_source_bytes)

`0` は許可され、上限超過は `SequencerLimitExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_mml_source_bytes(bytes: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_mml_source_bytes(bytes)
}
```

## validate_sequencer_tracks

[仕様を見る](../../docs/core/AudioQuota.md#validate_sequencer_tracks)

`0` は許可され、上限超過は `SequencerLimitExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_sequencer_tracks(tracks: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_sequencer_tracks(tracks)
}
```

## validate_events_per_track

[仕様を見る](../../docs/core/AudioQuota.md#validate_events_per_track)

`0` は許可され、上限超過は `SequencerLimitExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_events_per_track(events: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_events_per_track(events)
}
```

## validate_mml_loop_depth

[仕様を見る](../../docs/core/AudioQuota.md#validate_mml_loop_depth)

`0` は許可され、上限超過は `SequencerLimitExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_mml_loop_depth(depth: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_mml_loop_depth(depth)
}
```

## validate_mml_loop_iterations

[仕様を見る](../../docs/core/AudioQuota.md#validate_mml_loop_iterations)

`0` は `MmlSyntaxError`、上限超過は `SequencerLimitExceeded` になります。

```rust
use dotrs_audio::{AudioErrorKind, AudioQuota};

pub const fn check_mml_loop_iterations(iterations: u32) -> Result<(), AudioErrorKind> {
    match AudioQuota::new().validate_mml_loop_iterations(iterations) {
        Ok(()) => Ok(()),
        Err(err) => Err(err.kind()),
    }
}
```

## validate_capture_memory_frames

[仕様を見る](../../docs/core/AudioQuota.md#validate_capture_memory_frames)

`0` は許可され、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_capture_memory_frames(frames: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_capture_memory_frames(frames)
}
```

## validate_device_id_bytes

[仕様を見る](../../docs/core/AudioQuota.md#validate_device_id_bytes)

`0` は `InvalidParameter`、上限超過は `QuotaExceeded` になります。

```rust
use dotrs_audio::{AudioError, AudioQuota};

pub const fn check_device_id_bytes(bytes: usize) -> Result<(), AudioError> {
    AudioQuota::new().validate_device_id_bytes(bytes)
}
```
