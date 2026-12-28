[サンプル集トップ](../index.md) > [codec_wavpack](./index.md) > WavPackDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_wavpack/WavPackDecoder.md)

# `WavPackDecoder` コード例

## open

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#open)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackDecoder};

pub fn open_wavpack(wv_bytes: &[u8]) -> Option<WavPackDecoder<SliceReader<'_>>> {
    let quota = CodecQuota::new();
    WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()
}
```

## open_with_correction

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#open_with_correction)

```rust
use dotrs_audio::codec::{
    CodecQuota, SliceReader, WavPackCorrectionDecoder, WavPackDecoder,
};

pub fn open_pair<'a>(
    wv_bytes: &'a [u8],
    wvc_bytes: &'a [u8],
) -> Option<WavPackCorrectionDecoder<SliceReader<'a>, SliceReader<'a>>> {
    let quota = CodecQuota::new();
    WavPackDecoder::open_with_correction(
        SliceReader::new(wv_bytes),
        SliceReader::new(wvc_bytes),
        &quota,
    )
    .ok()
}
```

## is_float

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#is_float)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackDecoder};

pub fn check_is_float(wv_bytes: &[u8]) -> Option<bool> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    Some(dec.is_float())
}
```

## is_hybrid

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#is_hybrid)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackDecoder};

pub fn check_is_hybrid(wv_bytes: &[u8]) -> Option<bool> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    Some(dec.is_hybrid())
}
```

## decode_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#decode_i32)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackDecoder};

pub fn read_raw_i32_chunk(wv_bytes: &[u8], out: &mut [i32]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.decode_i32(out).ok()
}
```

## decode_raw_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#decode_raw_f32)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackDecoder};

pub fn read_raw_f32_chunk(wv_bytes: &[u8], out: &mut [f32]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.decode_raw_f32(out).ok()
}
```

## into_inner

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#into_inner)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, WavPackDecoder};

pub fn release_reader(wv_bytes: &[u8]) -> Option<SliceReader<'_>> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    Some(dec.into_inner())
}
```

## stream_info

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#stream_info)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn inspect_rate_and_channels(wv_bytes: &[u8]) -> Option<(u32, u16)> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    let info = dec.stream_info();
    Some((info.sample_rate, info.channels))
}
```

## position_frames

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#position_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn current_position(wv_bytes: &[u8]) -> Option<u64> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    Some(dec.position_frames())
}
```

## remaining_frames

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn check_remaining(wv_bytes: &[u8]) -> Option<Option<u64>> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    Some(dec.remaining_frames())
}
```

## is_finished

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#is_finished)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn check_finished(wv_bytes: &[u8]) -> Option<bool> {
    let quota = CodecQuota::new();
    let dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    Some(dec.is_finished())
}
```

## decode_frames_f32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#decode_frames_f32)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn read_f32_frames(wv_bytes: &[u8], out: &mut [f32]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.decode_frames_f32(out).ok()
}
```

## decode_frames_i16

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#decode_frames_i16)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn read_i16_frames(wv_bytes: &[u8], out: &mut [i16]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.decode_frames_i16(out).ok()
}
```

## decode_frames_i32

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#decode_frames_i32)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn read_i32_frames(wv_bytes: &[u8], out: &mut [i32]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.decode_frames_i32(out).ok()
}
```

## decode_frames_f64

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#decode_frames_f64)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn read_f64_frames(wv_bytes: &[u8], out: &mut [f64]) -> Option<usize> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.decode_frames_f64(out).ok()
}
```

## seek_to_frame

[仕様へ戻る](../../docs/codec_wavpack/WavPackDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecQuota, SliceReader, WavPackDecoder};

pub fn seek_and_report(wv_bytes: &[u8], target: u64) -> Option<u64> {
    let quota = CodecQuota::new();
    let mut dec = WavPackDecoder::open(SliceReader::new(wv_bytes), &quota).ok()?;
    dec.seek_to_frame(target).ok()
}
```
