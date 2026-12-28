[サンプル集トップ](../index.md) > [codec_smf](./index.md) > SmfRenderHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/SmfRenderHelpers.md)

# `SmfRenderHelpers` コード例

## decode_smf_bytes_f32

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#decode_smf_bytes_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, decode_smf_bytes_f32};

pub fn render_default_f32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = CodecQuota::new();
    decode_smf_bytes_f32(data, &quota).ok()
}
```

## decode_smf_bytes_f32_with_options

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#decode_smf_bytes_f32_with_options)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AudioStreamInfo, SmfDecodeOptions, SmfTimbreProfile, decode_smf_bytes_f32_with_options,
};

pub fn render_chiptune_f32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let opts = SmfDecodeOptions::new().with_timbre_profile(SmfTimbreProfile::ChiptuneNes);
    decode_smf_bytes_f32_with_options(data, &opts).ok()
}
```

## decode_smf_bytes_i16

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#decode_smf_bytes_i16)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, SmfDecodeOptions, decode_smf_bytes_i16};

pub fn render_i16(data: &[u8]) -> Option<(AudioStreamInfo, Vec<i16>)> {
    let opts = SmfDecodeOptions::new().with_sample_rate(44_100);
    decode_smf_bytes_i16(data, &opts).ok()
}
```

## decode_smf_file_f32

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#decode_smf_file_f32)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn render_file_default(path: &str) -> Option<usize> {
    let quota = dotrs_audio::codec::CodecQuota::new();
    let (_info, pcm) = dotrs_audio::codec::decode_smf_file_f32(path, &quota).ok()?;
    Some(pcm.len())
}
```

## decode_smf_file_f32_with_options

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#decode_smf_file_f32_with_options)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn render_file_with_opts(path: &str) -> Option<usize> {
    let opts = dotrs_audio::codec::SmfDecodeOptions::new()
        .with_timbre_profile(dotrs_audio::codec::SmfTimbreProfile::ChiptuneNes);
    let (_info, pcm) = dotrs_audio::codec::decode_smf_file_f32_with_options(path, &opts).ok()?;
    Some(pcm.len())
}
```

## render_smf_bytes_to_f32

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#render_smf_bytes_to_f32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{AudioStreamInfo, render_smf_bytes_to_f32};

pub fn facade_render_f32(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let quota = AudioQuota::default();
    render_smf_bytes_to_f32(data, &quota).ok()
}
```

## render_smf_bytes_with_options

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#render_smf_bytes_with_options)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AudioStreamInfo, SmfDecodeOptions, SmfTimbreProfile, render_smf_bytes_with_options,
};

pub fn facade_render_with_opts(data: &[u8]) -> Option<(AudioStreamInfo, Vec<f32>)> {
    let opts = SmfDecodeOptions::new().with_timbre_profile(SmfTimbreProfile::ChiptuneNes);
    render_smf_bytes_with_options(data, &opts).ok()
}
```

## render_smf_file_to_f32

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#render_smf_file_to_f32)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn facade_render_file(path: &str) -> Option<usize> {
    let quota = dotrs_audio::AudioQuota::default();
    let (_info, pcm) = dotrs_audio::codec::render_smf_file_to_f32(path, &quota).ok()?;
    Some(pcm.len())
}
```

## render_smf_file_with_options

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#render_smf_file_with_options)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn facade_render_file_opts(path: &str) -> Option<usize> {
    let opts = dotrs_audio::codec::SmfDecodeOptions::new().with_sample_rate(48_000);
    let (_info, pcm) = dotrs_audio::codec::render_smf_file_with_options(path, &opts).ok()?;
    Some(pcm.len())
}
```

## pump_smf_to_stream

[仕様へ戻る](../../docs/codec_smf/SmfRenderHelpers.md#pump_smf_to_stream)

```rust
use dotrs_audio::AudioOutputStream;
use dotrs_audio::codec::{SmfDecodeOptions, pump_smf_to_stream};

pub fn stream_smf(smf_data: &[u8], stream: &mut AudioOutputStream) -> Option<usize> {
    let opts = SmfDecodeOptions::new();
    pump_smf_to_stream(smf_data, &opts, stream, 4_096).ok()
}
```
