[サンプル集トップ](../index.md) > [codec_smf](./index.md) > SmfDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/SmfDecoder.md)

# `SmfDecoder` コード例

## open

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#open)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, SmfDecoder};

pub fn open_smf_default(mid_bytes: &[u8]) -> Option<SmfDecoder> {
    let quota = CodecQuota::new();
    SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()
}
```

## open_with_options

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#open_with_options)

```rust
use dotrs_audio::codec::{SliceReader, SmfDecodeOptions, SmfDecoder, SmfTimbreProfile};

pub fn open_smf_chiptune(mid_bytes: &[u8]) -> Option<SmfDecoder> {
    let opts = SmfDecodeOptions::new()
        .with_sample_rate(44_100)
        .with_timbre_profile(SmfTimbreProfile::ChiptuneNes)
        .with_max_voices(16);
    SmfDecoder::open_with_options(SliceReader::new(mid_bytes), &opts).ok()
}
```

## create_from_smf

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#create_from_smf)

```rust
use dotrs_audio::codec::{
    CodecQuota, SmfDecodeOptions, SmfDecoder, parse_smf_bytes,
};

pub fn create_decoder_from_bytes(mid_bytes: &[u8]) -> Option<SmfDecoder> {
    let quota = CodecQuota::new();
    let smf = parse_smf_bytes(mid_bytes, &quota).ok()?;
    let opts = SmfDecodeOptions::new().with_quota(quota);
    SmfDecoder::create_from_smf(smf, &opts).ok()
}
```

## loop_info

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#loop_info)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, SmfDecoder, SmfLoopInfo};

pub fn read_loop_info(mid_bytes: &[u8]) -> Option<SmfLoopInfo> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    Some(*dec.loop_info())
}
```

## smf_file

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#smf_file)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, SmfDecoder};

pub fn count_tracks(mid_bytes: &[u8]) -> Option<usize> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    Some(dec.smf_file().tracks.len())
}
```

## total_frames

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#total_frames)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, SmfDecoder};

pub fn get_total_frames(mid_bytes: &[u8]) -> Option<u64> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    Some(dec.total_frames())
}
```

## stream_info

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#stream_info)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn inspect_stream(mid_bytes: &[u8]) -> Option<(u32, u16)> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    let info = dec.stream_info();
    Some((info.sample_rate, info.channels))
}
```

## position_frames

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#position_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn get_position(mid_bytes: &[u8]) -> Option<u64> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    Some(dec.position_frames())
}
```

## remaining_frames

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn get_remaining(mid_bytes: &[u8]) -> Option<Option<u64>> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    Some(dec.remaining_frames())
}
```

## is_finished

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#is_finished)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn check_finished(mid_bytes: &[u8]) -> Option<bool> {
    let quota = CodecQuota::new();
    let dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    Some(dec.is_finished())
}
```

## decode_frames_f32

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#decode_frames_f32)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn render_f32_chunk(mid_bytes: &[u8], out: &mut [f32]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    dec.decode_frames_f32(out).ok()
}
```

## decode_frames_i16

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#decode_frames_i16)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn render_i16_chunk(mid_bytes: &[u8], out: &mut [i16]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    dec.decode_frames_i16(out).ok()
}
```

## decode_frames_i32

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#decode_frames_i32)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn render_i32_chunk(mid_bytes: &[u8], out: &mut [i32]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    dec.decode_frames_i32(out).ok()
}
```

## decode_frames_f64

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#decode_frames_f64)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn render_f64_chunk(mid_bytes: &[u8], out: &mut [f64]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    dec.decode_frames_f64(out).ok()
}
```

## seek_to_frame

[仕様へ戻る](../../docs/codec_smf/SmfDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, SmfDecoder};

pub fn seek_smf(mid_bytes: &[u8], target: u64) -> Option<u64> {
    let quota = CodecQuota::new();
    let mut dec = SmfDecoder::open(SliceReader::new(mid_bytes), &quota).ok()?;
    dec.seek_to_frame(target).ok()
}
```
