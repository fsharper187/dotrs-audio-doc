[サンプル集トップ](../index.md) > [mixer](./index.md) > MixerWavExport ｜ [仕様リファレンスへ戻る](../../docs/mixer/MixerWavExport.md)

# MixerWavExport コード例

## encode_mixer_wav_pcm16

[仕様を見る](../../docs/mixer/MixerWavExport.md#encode_mixer_wav_pcm16)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioMixer, AudioQuota, encode_mixer_wav_pcm16};

pub fn export_pcm16_bytes(mixer: &mut AudioMixer, frames: usize) -> Result<Vec<u8>, AudioError> {
    let quota = AudioQuota::new();
    encode_mixer_wav_pcm16(mixer, frames, &quota)
}
```

## encode_mixer_wav_f32

[仕様を見る](../../docs/mixer/MixerWavExport.md#encode_mixer_wav_f32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioMixer, AudioQuota, encode_mixer_wav_f32};

pub fn export_f32_bytes(mixer: &mut AudioMixer, frames: usize) -> Result<Vec<u8>, AudioError> {
    let quota = AudioQuota::new();
    encode_mixer_wav_f32(mixer, frames, &quota)
}
```

## write_mixer_wav_pcm16_file

[仕様を見る](../../docs/mixer/MixerWavExport.md#write_mixer_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
use dotrs::System::IO::AsPath;
#[cfg(feature = "fs")]
use dotrs_audio::{AudioError, AudioMixer, AudioQuota, write_mixer_wav_pcm16_file};

#[cfg(feature = "fs")]
pub fn save_pcm16_wav(
    path: impl AsPath,
    mixer: &mut AudioMixer,
    frames: usize,
) -> Result<(), AudioError> {
    let quota = AudioQuota::new();
    write_mixer_wav_pcm16_file(path, mixer, frames, &quota)
}
```

## write_mixer_wav_f32_file

[仕様を見る](../../docs/mixer/MixerWavExport.md#write_mixer_wav_f32_file)

```rust
#[cfg(feature = "fs")]
use dotrs::System::IO::AsPath;
#[cfg(feature = "fs")]
use dotrs_audio::{AudioError, AudioMixer, AudioQuota, write_mixer_wav_f32_file};

#[cfg(feature = "fs")]
pub fn save_f32_wav(
    path: impl AsPath,
    mixer: &mut AudioMixer,
    frames: usize,
) -> Result<(), AudioError> {
    let quota = AudioQuota::new();
    write_mixer_wav_f32_file(path, mixer, frames, &quota)
}
```
