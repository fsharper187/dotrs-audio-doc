[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3Decoder ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3Decoder.md)

# Mp3Decoder コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## open

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#open)

```rust
use dotrs_audio_codec::{CodecResult, Mp3Decoder, SliceReader};

fn open_default(mp3_bytes: &[u8]) -> CodecResult<u32> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.header().sample_rate)
}
```

## open_with_quota

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#open_with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, Mp3Decoder, SliceReader};

fn open_with_limit(mp3_bytes: &[u8]) -> CodecResult<u16> {
    let quota = CodecQuota::new().with_max_channels(2);
    let decoder = Mp3Decoder::open_with_quota(SliceReader::new(mp3_bytes), quota)?;
    Ok(decoder.header().channels())
}
```

## open_with_options

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#open_with_options)

```rust
use dotrs_audio_codec::{CodecResult, Mp3DecodeOptions, Mp3Decoder, SliceReader};

fn open_raw_without_trim(mp3_bytes: &[u8]) -> CodecResult<Option<u64>> {
    let options = Mp3DecodeOptions::new().with_gapless_trim(false);
    let decoder = Mp3Decoder::open_with_options(SliceReader::new(mp3_bytes), &options)?;
    Ok(decoder.total_frames())
}
```

## open_streaming_with_options

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#open_streaming_with_options)

```rust
use dotrs_audio_codec::{CodecResult, Mp3DecodeOptions, Mp3Decoder, SliceReader};

fn open_streaming(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let options = Mp3DecodeOptions::new();
    let decoder = Mp3Decoder::open_streaming_with_options(SliceReader::new(mp3_bytes), &options)?;
    Ok(decoder.indexed_frame_count())
}
```

## read_streaming_f32

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#read_streaming_f32)

```rust
use dotrs_audio_codec::{CodecResult, Mp3DecodeOptions, Mp3Decoder, SliceReader};

fn read_chunk_streaming(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let options = Mp3DecodeOptions::new();
    let mut decoder =
        Mp3Decoder::open_streaming_with_options(SliceReader::new(mp3_bytes), &options)?;
    let mut buf = [0.0f32; 512];
    decoder.read_streaming_f32(&mut buf)
}
```

## gapless_info

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#gapless_info)

```rust
use dotrs_audio_codec::{CodecResult, Mp3Decoder, SliceReader};

fn inspect_gapless(mp3_bytes: &[u8]) -> CodecResult<(u16, u16)> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let info = decoder.gapless_info();
    Ok((info.encoder_delay, info.encoder_padding))
}
```

## header

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#header)

```rust
use dotrs_audio_codec::{CodecResult, Mp3Decoder, SliceReader};

fn inspect_bitrate(mp3_bytes: &[u8]) -> CodecResult<u32> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.header().bitrate_kbps)
}
```

## total_frames

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#total_frames)

```rust
use dotrs_audio_codec::{CodecResult, Mp3Decoder, SliceReader};

fn query_total(mp3_bytes: &[u8]) -> CodecResult<Option<u64>> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.total_frames())
}
```

## indexed_frame_count

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#indexed_frame_count)

```rust
use dotrs_audio_codec::{CodecResult, Mp3Decoder, SliceReader};

fn query_indexed_count(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.indexed_frame_count())
}
```

## into_inner

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#into_inner)

```rust
use dotrs_audio_codec::{CodecResult, Mp3Decoder, SliceReader};

fn take_reader_back<'a>(mp3_bytes: &'a [u8]) -> CodecResult<SliceReader<'a>> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.into_inner())
}
```

## stream_info

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#stream_info)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn query_sample_rate(mp3_bytes: &[u8]) -> CodecResult<u32> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.stream_info().sample_rate)
}
```

## position_frames

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#position_frames)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn query_position(mp3_bytes: &[u8]) -> CodecResult<u64> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.position_frames())
}
```

## remaining_frames

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#remaining_frames)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn query_remaining(mp3_bytes: &[u8]) -> CodecResult<Option<u64>> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.remaining_frames())
}
```

## is_finished

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#is_finished)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn check_finished(mp3_bytes: &[u8]) -> CodecResult<bool> {
    let decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    Ok(decoder.is_finished())
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#decode_frames_f32)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn decode_one_block_f32(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let mut buf = [0.0f32; 512];
    decoder.decode_frames_f32(&mut buf)
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#decode_frames_i16)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn decode_one_block_i16(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let mut buf = [0i16; 512];
    decoder.decode_frames_i16(&mut buf)
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#decode_frames_i32)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn decode_one_block_i32(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let mut buf = [0i32; 512];
    decoder.decode_frames_i32(&mut buf)
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#decode_frames_f64)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn decode_one_block_f64(mp3_bytes: &[u8]) -> CodecResult<usize> {
    let mut decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let mut buf = [0.0f64; 512];
    decoder.decode_frames_f64(&mut buf)
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#seek_to_frame)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn seek_and_read(mp3_bytes: &[u8], target: u64) -> CodecResult<(u64, usize)> {
    let mut decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let actual = decoder.seek_to_frame(target)?;
    let mut buf = [0.0f32; 256];
    let n = decoder.decode_frames_f32(&mut buf)?;
    Ok((actual, n))
}
```

## reset

[仕様を見る](../../docs/codec_mp3/Mp3Decoder.md#reset)

```rust
use dotrs_audio_codec::{AudioDecoder, CodecResult, Mp3Decoder, SliceReader};

fn rewind_to_start(mp3_bytes: &[u8]) -> CodecResult<u64> {
    let mut decoder = Mp3Decoder::open(SliceReader::new(mp3_bytes))?;
    let _ = decoder.seek_to_frame(1_024)?;
    decoder.reset()?;
    Ok(decoder.position_frames())
}
```
