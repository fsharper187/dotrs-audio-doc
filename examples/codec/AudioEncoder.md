[サンプル集トップ](../index.md) > [codec](./index.md) > AudioEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec/AudioEncoder.md)

# AudioEncoder コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## stream_info

[仕様を見る](../../docs/codec/AudioEncoder.md#stream_info)

```rust
use dotrs_audio::codec::AudioEncoder;

fn output_channels(encoder: &dyn AudioEncoder) -> u16 {
    encoder.stream_info().channels
}
```

## written_frames

[仕様を見る](../../docs/codec/AudioEncoder.md#written_frames)

```rust
use dotrs_audio::codec::AudioEncoder;

fn total_written(encoder: &dyn AudioEncoder) -> u64 {
    encoder.written_frames()
}
```

## is_finalized

[仕様を見る](../../docs/codec/AudioEncoder.md#is_finalized)

```rust
use dotrs_audio::codec::AudioEncoder;

fn done(encoder: &dyn AudioEncoder) -> bool {
    encoder.is_finalized()
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec/AudioEncoder.md#encode_frames_f32)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult};

fn write_f32(encoder: &mut dyn AudioEncoder, samples: &[f32]) -> CodecResult<usize> {
    encoder.encode_frames_f32(samples)
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec/AudioEncoder.md#encode_frames_i16)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult};

fn write_i16(encoder: &mut dyn AudioEncoder, samples: &[i16]) -> CodecResult<usize> {
    encoder.encode_frames_i16(samples)
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec/AudioEncoder.md#encode_frames_i32)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult};

fn write_i32(encoder: &mut dyn AudioEncoder, samples: &[i32]) -> CodecResult<usize> {
    encoder.encode_frames_i32(samples)
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec/AudioEncoder.md#encode_frames_f64)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult};

fn write_f64(encoder: &mut dyn AudioEncoder, samples: &[f64]) -> CodecResult<usize> {
    encoder.encode_frames_f64(samples)
}
```

## encode_silence_frames

[仕様を見る](../../docs/codec/AudioEncoder.md#encode_silence_frames)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult};

fn append_half_second_silence(encoder: &mut dyn AudioEncoder) -> CodecResult<u64> {
    let frames = (encoder.stream_info().sample_rate / 2) as u64;
    encoder.encode_silence_frames(frames)
}
```

## finalize

[仕様を見る](../../docs/codec/AudioEncoder.md#finalize)

```rust
use dotrs_audio::codec::{AudioEncoder, AudioStreamInfo, CodecResult};

fn finish(encoder: &mut dyn AudioEncoder) -> CodecResult<AudioStreamInfo> {
    encoder.finalize()
}
```
