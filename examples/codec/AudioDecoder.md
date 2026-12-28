[サンプル集トップ](../index.md) > [codec](./index.md) > AudioDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec/AudioDecoder.md)

# AudioDecoder コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## stream_info

[仕様を見る](../../docs/codec/AudioDecoder.md#stream_info)

```rust
use dotrs_audio::codec::AudioDecoder;

fn inspect_sample_rate(decoder: &dyn AudioDecoder) -> u32 {
    decoder.stream_info().sample_rate
}
```

## position_frames

[仕様を見る](../../docs/codec/AudioDecoder.md#position_frames)

```rust
use dotrs_audio::codec::AudioDecoder;

fn current_position(decoder: &dyn AudioDecoder) -> u64 {
    decoder.position_frames()
}
```

## remaining_frames

[仕様を見る](../../docs/codec/AudioDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::AudioDecoder;

fn remaining_or_zero(decoder: &dyn AudioDecoder) -> u64 {
    decoder.remaining_frames().unwrap_or(0)
}
```

## is_finished

[仕様を見る](../../docs/codec/AudioDecoder.md#is_finished)

```rust
use dotrs_audio::codec::AudioDecoder;

fn finished(decoder: &dyn AudioDecoder) -> bool {
    decoder.is_finished()
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_frames_f32)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult};

fn read_chunk_f32(decoder: &mut dyn AudioDecoder, buf: &mut [f32]) -> CodecResult<usize> {
    decoder.decode_frames_f32(buf)
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_frames_i16)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult};

fn read_chunk_i16(decoder: &mut dyn AudioDecoder, buf: &mut [i16]) -> CodecResult<usize> {
    decoder.decode_frames_i16(buf)
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_frames_i32)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult};

fn read_chunk_i32(decoder: &mut dyn AudioDecoder, buf: &mut [i32]) -> CodecResult<usize> {
    decoder.decode_frames_i32(buf)
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_frames_f64)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult};

fn read_chunk_f64(decoder: &mut dyn AudioDecoder, buf: &mut [f64]) -> CodecResult<usize> {
    decoder.decode_frames_f64(buf)
}
```

## seek_to_frame

[仕様を見る](../../docs/codec/AudioDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult};

fn jump_to_second(decoder: &mut dyn AudioDecoder) -> CodecResult<u64> {
    let target = decoder.stream_info().sample_rate as u64;
    decoder.seek_to_frame(target)
}
```

## reset

[仕様を見る](../../docs/codec/AudioDecoder.md#reset)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecResult};

fn rewind(decoder: &mut dyn AudioDecoder) -> CodecResult<()> {
    decoder.reset()
}
```

## decode_all_f32

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_all_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecResult, decode_all_f32};

fn collect_f32(decoder: &mut dyn AudioDecoder) -> CodecResult<Vec<f32>> {
    let quota = CodecQuota::new().with_max_decode_alloc_bytes(16 * 1024 * 1024);
    decode_all_f32(decoder, &quota)
}
```

## decode_all_f64

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_all_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecResult, decode_all_f64};

fn collect_f64(decoder: &mut dyn AudioDecoder) -> CodecResult<Vec<f64>> {
    let quota = CodecQuota::new().with_max_decode_alloc_bytes(32 * 1024 * 1024);
    decode_all_f64(decoder, &quota)
}
```

## decode_all_i16

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_all_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecResult, decode_all_i16};

fn collect_i16(decoder: &mut dyn AudioDecoder) -> CodecResult<Vec<i16>> {
    let quota = CodecQuota::new().with_max_decode_alloc_bytes(8 * 1024 * 1024);
    decode_all_i16(decoder, &quota)
}
```

## decode_all_i32

[仕様を見る](../../docs/codec/AudioDecoder.md#decode_all_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecResult, decode_all_i32};

fn collect_i32(decoder: &mut dyn AudioDecoder) -> CodecResult<Vec<i32>> {
    let quota = CodecQuota::new().with_max_decode_alloc_bytes(16 * 1024 * 1024);
    decode_all_i32(decoder, &quota)
}
```
