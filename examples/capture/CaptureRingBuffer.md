[サンプル集トップ](../index.md) > [capture](./index.md) > CaptureRingBuffer ｜ [仕様リファレンスへ戻る](../../docs/capture/CaptureRingBuffer.md)

# `CaptureRingBuffer` コード例

## create

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#create)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn open_ring() -> Result<CaptureRingBuffer, AudioError> {
    CaptureRingBuffer::create(2, 1_024)
}
```

## create_with_quota

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#create_with_quota)

```rust
use dotrs_audio::{AudioError, AudioQuota, CaptureRingBuffer};

fn open_ring_with_quota() -> Result<CaptureRingBuffer, AudioError> {
    let quota = AudioQuota::new();
    CaptureRingBuffer::create_with_quota(2, 500, &quota)
}
```

## channels

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#channels)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn get_channels() -> Result<u16, AudioError> {
    let ring = CaptureRingBuffer::create(2, 256)?;
    Ok(ring.channels())
}
```

## capacity_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#capacity_frames)

要求フレーム数 `500` は 2 の冪乗（`512`）に切り上げられます。

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn get_capacity() -> Result<usize, AudioError> {
    let ring = CaptureRingBuffer::create(2, 500)?;
    Ok(ring.capacity_frames())
}
```

## available_read_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#available_read_frames)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn check_readable() -> Result<usize, AudioError> {
    let ring = CaptureRingBuffer::create(2, 256)?;
    let samples = [0.25_f32; 8];
    let _ = ring.push_frames_f32(&samples);
    Ok(ring.available_read_frames())
}
```

## available_write_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#available_write_frames)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn check_writable() -> Result<usize, AudioError> {
    let ring = CaptureRingBuffer::create(2, 256)?;
    Ok(ring.available_write_frames())
}
```

## fill_ratio

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#fill_ratio)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn check_fill_ratio() -> Result<f32, AudioError> {
    let ring = CaptureRingBuffer::create(2, 256)?;
    Ok(ring.fill_ratio())
}
```

## total_written_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#total_written_frames)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn check_total_written() -> Result<u64, AudioError> {
    let ring = CaptureRingBuffer::create(1, 64)?;
    let _ = ring.push_frames_f32(&[0.1_f32, 0.2_f32, 0.3_f32]);
    Ok(ring.total_written_frames())
}
```

## total_read_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#total_read_frames)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn check_total_read() -> Result<u64, AudioError> {
    let ring = CaptureRingBuffer::create(1, 64)?;
    let _ = ring.push_frames_f32(&[0.1_f32, 0.2_f32]);
    let mut out = [0.0_f32; 2];
    let _ = ring.read_frames_f32(&mut out);
    Ok(ring.total_read_frames())
}
```

## overrun_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#overrun_frames)

容量を超えて書き込んだ場合に、破棄されたフレーム数が計測される例です。

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn observe_overrun() -> Result<u64, AudioError> {
    let ring = CaptureRingBuffer::create(1, 4)?;
    let burst = [0.5_f32; 16];
    let _written = ring.push_frames_f32(&burst);
    Ok(ring.overrun_frames())
}
```

## record_overrun_frames

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#record_overrun_frames)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn add_external_overrun() -> Result<u64, AudioError> {
    let ring = CaptureRingBuffer::create(2, 128)?;
    ring.record_overrun_frames(12);
    Ok(ring.overrun_frames())
}
```

## push_frames_f32

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#push_frames_f32)

非有限値（`NaN`）や範囲外（`2.5`）を含む入力を安全にサニタイズして書き込む例です。

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn push_f32_sanitized() -> Result<usize, AudioError> {
    let ring = CaptureRingBuffer::create(2, 64)?;
    let input = [f32::NAN, 2.5_f32, -2.0_f32, -0.0_f32];
    Ok(ring.push_frames_f32(&input))
}
```

## push_frames_i16

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#push_frames_i16)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn push_i16_samples() -> Result<usize, AudioError> {
    let ring = CaptureRingBuffer::create(2, 64)?;
    let input = [0_i16, 8_192_i16, -8_192_i16, 16_384_i16];
    Ok(ring.push_frames_i16(&input))
}
```

## read_frames_f32

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#read_frames_f32)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn read_f32_samples() -> Result<(usize, f32), AudioError> {
    let ring = CaptureRingBuffer::create(2, 64)?;
    let _ = ring.push_frames_f32(&[0.25_f32, -0.25_f32]);
    let mut out = [0.0_f32; 2];
    let frames = ring.read_frames_f32(&mut out);
    let first = out.first().copied().unwrap_or(0.0);
    Ok((frames, first))
}
```

## read_frames_i16

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#read_frames_i16)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn read_i16_samples() -> Result<(usize, i16), AudioError> {
    let ring = CaptureRingBuffer::create(2, 64)?;
    let _ = ring.push_frames_f32(&[0.5_f32, -0.5_f32]);
    let mut out = [0_i16; 2];
    let frames = ring.read_frames_i16(&mut out);
    let first = out.first().copied().unwrap_or(0);
    Ok((frames, first))
}
```

## clear

[仕様を見る](../../docs/capture/CaptureRingBuffer.md#clear)

```rust
use dotrs_audio::{AudioError, CaptureRingBuffer};

fn clear_unread() -> Result<usize, AudioError> {
    let ring = CaptureRingBuffer::create(2, 64)?;
    let _ = ring.push_frames_f32(&[0.1_f32, 0.2_f32, 0.3_f32, 0.4_f32]);
    ring.clear();
    Ok(ring.available_read_frames())
}
```
