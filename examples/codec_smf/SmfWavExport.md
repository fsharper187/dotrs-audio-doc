[サンプル集トップ](../index.md) > [codec_smf](./index.md) > SmfWavExport ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/SmfWavExport.md)

# `SmfWavExport` コード例

## encode_smf_to_wav_pcm16

[仕様へ戻る](../../docs/codec_smf/SmfWavExport.md#encode_smf_to_wav_pcm16)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{SmfDecodeOptions, encode_smf_to_wav_pcm16};

pub fn export_pcm16_wav(smf_data: &[u8]) -> Option<Vec<u8>> {
    let opts = SmfDecodeOptions::new();
    let quota = AudioQuota::default();
    encode_smf_to_wav_pcm16(smf_data, &opts, &quota).ok()
}
```

## encode_smf_to_wav_f32

[仕様へ戻る](../../docs/codec_smf/SmfWavExport.md#encode_smf_to_wav_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{SmfDecodeOptions, SmfTimbreProfile, encode_smf_to_wav_f32};

pub fn export_f32_wav(smf_data: &[u8]) -> Option<Vec<u8>> {
    let opts = SmfDecodeOptions::new().with_timbre_profile(SmfTimbreProfile::ChiptuneNes);
    let quota = AudioQuota::default();
    encode_smf_to_wav_f32(smf_data, &opts, &quota).ok()
}
```

## convert_smf_bytes_to_wav_file

[仕様へ戻る](../../docs/codec_smf/SmfWavExport.md#convert_smf_bytes_to_wav_file)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn save_smf_bytes_as_wav(wav_path: &str, smf_data: &[u8]) -> bool {
    let opts = dotrs_audio::codec::SmfDecodeOptions::new();
    let quota = dotrs_audio::AudioQuota::default();
    dotrs_audio::codec::convert_smf_bytes_to_wav_file(wav_path, smf_data, &opts, &quota).is_ok()
}
```

## convert_smf_file_to_wav_file

[仕様へ戻る](../../docs/codec_smf/SmfWavExport.md#convert_smf_file_to_wav_file)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn convert_mid_to_wav(smf_path: &str, wav_path: &str) -> bool {
    let opts = dotrs_audio::codec::SmfDecodeOptions::new();
    let quota = dotrs_audio::AudioQuota::default();
    dotrs_audio::codec::convert_smf_file_to_wav_file(smf_path, wav_path, &opts, &quota).is_ok()
}
```
