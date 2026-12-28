[サンプル集トップ](../index.md) > [core](./index.md) > PcmRingBuffer ｜ [仕様リファレンスへ戻る](../../docs/core/PcmRingBuffer.md)

# PcmRingBuffer コード例

## create

[仕様を見る](../../docs/core/PcmRingBuffer.md#create)

既定クォータでステレオ・最小 1,000 フレームのリングバッファを作成する例です（実容量は 1,024 に切り上がります）。

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn make_stereo_ring() -> Result<PcmRingBuffer, AudioError> {
    PcmRingBuffer::create(2, 1_000)
}
```

## create_with_quota

[仕様を見る](../../docs/core/PcmRingBuffer.md#create_with_quota)

切り上げ後の容量が上限に収まるかを検証する例です。

```rust
use dotrs_audio::{AudioError, AudioQuota, PcmRingBuffer};

pub fn make_bounded_ring() -> Result<PcmRingBuffer, AudioError> {
    let quota = AudioQuota::new()
        .with_max_channels(2)
        .with_max_ring_buffer_frames(512);
    PcmRingBuffer::create_with_quota(2, 256, &quota)
}
```

## channels

[仕様を見る](../../docs/core/PcmRingBuffer.md#channels)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn inspect_channels() -> Result<u16, AudioError> {
    let ring = PcmRingBuffer::create(2, 64)?;
    Ok(ring.channels())
}
```

## capacity_frames

[仕様を見る](../../docs/core/PcmRingBuffer.md#capacity_frames)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn inspect_capacity() -> Result<usize, AudioError> {
    let ring = PcmRingBuffer::create(2, 100)?;
    Ok(ring.capacity_frames()) // 128
}
```

## available_read_frames

[仕様を見る](../../docs/core/PcmRingBuffer.md#available_read_frames)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn readable_count() -> Result<usize, AudioError> {
    let ring = PcmRingBuffer::create(2, 64)?;
    let frames = [0.25f32, -0.25, 0.5, -0.5];
    let _written = ring.write_frames_f32(&frames);
    Ok(ring.available_read_frames())
}
```

## available_write_frames

[仕様を見る](../../docs/core/PcmRingBuffer.md#available_write_frames)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn writable_count() -> Result<usize, AudioError> {
    let ring = PcmRingBuffer::create(2, 64)?;
    let frames = [0.0f32, 0.0, 0.5, 0.5];
    let _written = ring.write_frames_f32(&frames);
    Ok(ring.available_write_frames())
}
```

## fill_ratio

[仕様を見る](../../docs/core/PcmRingBuffer.md#fill_ratio)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn check_fill_ratio() -> Result<f32, AudioError> {
    let ring = PcmRingBuffer::create(1, 4)?;
    let samples = [0.5f32, -0.5];
    let _written = ring.write_frames_f32(&samples);
    Ok(ring.fill_ratio()) // 0.5
}
```

## write_frames_f32

[仕様を見る](../../docs/core/PcmRingBuffer.md#write_frames_f32)

サニタイズ済みの `f32` ステレオフレームを書き込む例です。

```rust
use dotrs_audio::{AudioError, PcmRingBuffer, sanitize_samples_f32};

pub fn push_safe_f32(ring: &PcmRingBuffer, buf: &mut [f32]) -> Result<usize, AudioError> {
    sanitize_samples_f32(buf);
    Ok(ring.write_frames_f32(buf))
}
```

## write_frames_i16

[仕様を見る](../../docs/core/PcmRingBuffer.md#write_frames_i16)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn push_i16_stereo() -> Result<usize, AudioError> {
    let ring = PcmRingBuffer::create(2, 8)?;
    let pcm = [16_384i16, -16_384, 0, 8_192];
    Ok(ring.write_frames_i16(&pcm))
}
```

## read_frames_f32

[仕様を見る](../../docs/core/PcmRingBuffer.md#read_frames_f32)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn roundtrip_f32() -> Result<(usize, [f32; 4]), AudioError> {
    let ring = PcmRingBuffer::create(2, 8)?;
    let input = [0.1f32, 0.2, 0.3, 0.4];
    let _written = ring.write_frames_f32(&input);
    let mut output = [0.0f32; 4];
    let read = ring.read_frames_f32(&mut output);
    Ok((read, output))
}
```

## read_frames_i16

[仕様を見る](../../docs/core/PcmRingBuffer.md#read_frames_i16)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn roundtrip_i16() -> Result<(usize, [i16; 4]), AudioError> {
    let ring = PcmRingBuffer::create(2, 8)?;
    let input = [0.5f32, -0.5, 1.0, -1.0];
    let _written = ring.write_frames_f32(&input);
    let mut output = [0i16; 4];
    let read = ring.read_frames_i16(&mut output);
    Ok((read, output))
}
```

## clear

[仕様を見る](../../docs/core/PcmRingBuffer.md#clear)

```rust
use dotrs_audio::{AudioError, PcmRingBuffer};

pub fn clear_buffer() -> Result<usize, AudioError> {
    let ring = PcmRingBuffer::create(2, 8)?;
    let input = [0.25f32, 0.25, 0.5, 0.5];
    let _written = ring.write_frames_f32(&input);
    ring.clear();
    Ok(ring.available_read_frames()) // 0
}
```
