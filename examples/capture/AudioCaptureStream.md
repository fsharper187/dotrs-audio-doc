[サンプル集トップ](../index.md) > [capture](./index.md) > AudioCaptureStream ｜ [仕様リファレンスへ戻る](../../docs/capture/AudioCaptureStream.md)

# `AudioCaptureStream` コード例

## create

[仕様を見る](../../docs/capture/AudioCaptureStream.md#create)

`CaptureTarget::Memory` で録音ストリームを構築し、波形注入・ポンプ・読み出し・クローズを行う最小例です。

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn capture_roundtrip() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_sample_rate(48_000)
        .with_channels(2)
        .with_buffer_frames(1_024)
        .with_target(CaptureTarget::Memory);

    let mut stream = AudioCaptureStream::create(&options)?;
    let input = [0.25_f32; 8];
    let _injected = stream.inject_memory_device_frames_f32(&input)?;
    let _pumped = stream.pump_device_frames(4)?;

    let mut out = [0.0_f32; 8];
    let read_frames = stream.read_frames_f32(&mut out)?;
    let _first_sample = out.first().copied().unwrap_or(0.0);
    stream.close();
    Ok(read_frames)
}
```

## try_reconnect_now

[仕様を見る](../../docs/capture/AudioCaptureStream.md#try_reconnect_now)

仮想デバイスバス上で抜去・再接続を模擬し、即時再接続を試みる例です。

```rust
use dotrs_audio::{
    AudioCaptureOptions, AudioCaptureStream, AudioError, ReconnectPolicy, VirtualDeviceBus,
};

fn reconnect_virtual_capture() -> Result<(bool, u64), AudioError> {
    let bus = VirtualDeviceBus::new();
    let mic_id = bus.register_capture_device("virt:mic", "Virtual Mic", 48_000, 2, true)?;
    let options = AudioCaptureOptions::new()
        .with_virtual_bus(bus.clone())
        .with_reconnect_policy(ReconnectPolicy::same_device().with_retry_interval_ms(0));

    let mut stream = AudioCaptureStream::create(&options)?;
    let _ = bus.unplug_device(&mic_id);
    stream.simulate_disconnect();
    let _ = bus.replug_device(&mic_id);

    let ok = stream.try_reconnect_now()?;
    Ok((ok, stream.reconnect_count()))
}
```

## inject_memory_device_frames_f32

[仕様を見る](../../docs/capture/AudioCaptureStream.md#inject_memory_device_frames_f32)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn inject_f32() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    stream.inject_memory_device_frames_f32(&[0.25_f32, -0.25_f32, 0.5_f32, -0.5_f32])
}
```

## inject_memory_device_frames_i16

[仕様を見る](../../docs/capture/AudioCaptureStream.md#inject_memory_device_frames_i16)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn inject_i16() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    stream.inject_memory_device_frames_i16(&[0_i16, 8_192_i16, -8_192_i16, 16_384_i16])
}
```

## pending_memory_device_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#pending_memory_device_frames)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn check_pending() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    let _ = stream.inject_memory_device_frames_f32(&[0.1_f32; 8])?;
    Ok(stream.pending_memory_device_frames())
}
```

## pump_device_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#pump_device_frames)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn pump_frames() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    let _ = stream.inject_memory_device_frames_f32(&[0.3_f32; 16])?;
    stream.pump_device_frames(8)
}
```

## read_frames_f32

[仕様を見る](../../docs/capture/AudioCaptureStream.md#read_frames_f32)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn read_f32() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    let _ = stream.inject_memory_device_frames_f32(&[0.5_f32; 8])?;
    let _ = stream.pump_device_frames(4)?;
    let mut out = [0.0_f32; 8];
    stream.read_frames_f32(&mut out)
}
```

## read_frames_i16

[仕様を見る](../../docs/capture/AudioCaptureStream.md#read_frames_i16)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn read_i16() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    let _ = stream.inject_memory_device_frames_i16(&[4_096_i16; 8])?;
    let _ = stream.pump_device_frames(4)?;
    let mut out = [0_i16; 8];
    stream.read_frames_i16(&mut out)
}
```

## clear_buffer

[仕様を見る](../../docs/capture/AudioCaptureStream.md#clear_buffer)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget};

fn clear_unread() -> Result<usize, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_channels(2)
        .with_target(CaptureTarget::Memory);
    let mut stream = AudioCaptureStream::create(&options)?;
    let _ = stream.inject_memory_device_frames_f32(&[0.2_f32; 8])?;
    let _ = stream.pump_device_frames(4)?;
    stream.clear_buffer();
    Ok(stream.available_read_frames())
}
```

## app_format

[仕様を見る](../../docs/capture/AudioCaptureStream.md#app_format)

```rust
use dotrs_audio::{AudioCaptureStream, PcmFormat};

fn get_app_format(stream: &AudioCaptureStream) -> PcmFormat {
    stream.app_format()
}
```

## device_format

[仕様を見る](../../docs/capture/AudioCaptureStream.md#device_format)

```rust
use dotrs_audio::{AudioCaptureStream, PcmFormat};

fn get_device_format(stream: &AudioCaptureStream) -> PcmFormat {
    stream.device_format()
}
```

## active_target

[仕様を見る](../../docs/capture/AudioCaptureStream.md#active_target)

```rust
use dotrs_audio::{AudioCaptureStream, CaptureTarget};

fn get_target(stream: &AudioCaptureStream) -> CaptureTarget {
    stream.active_target()
}
```

## active_backend

[仕様を見る](../../docs/capture/AudioCaptureStream.md#active_backend)

```rust
use dotrs_audio::{ActiveBackend, AudioCaptureStream};

fn get_backend(stream: &AudioCaptureStream) -> ActiveBackend {
    stream.active_backend()
}
```

## active_device_id

[仕様を見る](../../docs/capture/AudioCaptureStream.md#active_device_id)

```rust
use dotrs_audio::{AudioCaptureStream, AudioDeviceId};

fn get_device_id(stream: &AudioCaptureStream) -> Option<&AudioDeviceId> {
    stream.active_device_id()
}
```

## active_device_name

[仕様を見る](../../docs/capture/AudioCaptureStream.md#active_device_name)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_device_name(stream: &AudioCaptureStream) -> Option<&str> {
    stream.active_device_name()
}
```

## effective_share_mode

[仕様を見る](../../docs/capture/AudioCaptureStream.md#effective_share_mode)

```rust
use dotrs_audio::{AudioCaptureStream, ShareMode};

fn get_share_mode(stream: &AudioCaptureStream) -> ShareMode {
    stream.effective_share_mode()
}
```

## hardware_buffer_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#hardware_buffer_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_hw_buffer(stream: &AudioCaptureStream) -> Option<u32> {
    stream.hardware_buffer_frames()
}
```

## capture_mode

[仕様を見る](../../docs/capture/AudioCaptureStream.md#capture_mode)

```rust
use dotrs_audio::{AudioCaptureStream, CaptureMode};

fn get_mode(stream: &AudioCaptureStream) -> CaptureMode {
    stream.capture_mode()
}
```

## is_fallback_active

[仕様を見る](../../docs/capture/AudioCaptureStream.md#is_fallback_active)

```rust
use dotrs_audio::AudioCaptureStream;

fn check_fallback(stream: &AudioCaptureStream) -> bool {
    stream.is_fallback_active()
}
```

## is_reconnecting

[仕様を見る](../../docs/capture/AudioCaptureStream.md#is_reconnecting)

```rust
use dotrs_audio::AudioCaptureStream;

fn check_reconnecting(stream: &AudioCaptureStream) -> bool {
    stream.is_reconnecting()
}
```

## reconnect_count

[仕様を見る](../../docs/capture/AudioCaptureStream.md#reconnect_count)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_reconnect_count(stream: &AudioCaptureStream) -> u64 {
    stream.reconnect_count()
}
```

## reconnect_attempts

[仕様を見る](../../docs/capture/AudioCaptureStream.md#reconnect_attempts)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_reconnect_attempts(stream: &AudioCaptureStream) -> u32 {
    stream.reconnect_attempts()
}
```

## state

[仕様を見る](../../docs/capture/AudioCaptureStream.md#state)

```rust
use dotrs_audio::{AudioCaptureStream, StreamState};

fn get_state(stream: &AudioCaptureStream) -> StreamState {
    stream.state()
}
```

## pause

[仕様を見る](../../docs/capture/AudioCaptureStream.md#pause)

```rust
use dotrs_audio::{AudioCaptureStream, AudioError};

fn pause_stream(stream: &mut AudioCaptureStream) -> Result<(), AudioError> {
    stream.pause()
}
```

## resume

[仕様を見る](../../docs/capture/AudioCaptureStream.md#resume)

```rust
use dotrs_audio::{AudioCaptureStream, AudioError};

fn resume_stream(stream: &mut AudioCaptureStream) -> Result<(), AudioError> {
    stream.resume()
}
```

## close

[仕様を見る](../../docs/capture/AudioCaptureStream.md#close)

```rust
use dotrs_audio::AudioCaptureStream;

fn close_stream(stream: &mut AudioCaptureStream) {
    stream.close();
}
```

## simulate_disconnect

[仕様を見る](../../docs/capture/AudioCaptureStream.md#simulate_disconnect)

切断検知フローを決定論的に発火させ、Null フォールバックへの移行を確認する例です。

```rust
use dotrs_audio::{
    AudioCaptureOptions, AudioCaptureStream, AudioError, CaptureTarget, DeviceFallbackPolicy,
};

fn simulate_loss() -> Result<bool, AudioError> {
    let options = AudioCaptureOptions::new()
        .with_target(CaptureTarget::Memory)
        .with_fallback_policy(DeviceFallbackPolicy::FallbackToNull);
    let mut stream = AudioCaptureStream::create(&options)?;
    stream.simulate_disconnect();
    Ok(stream.is_fallback_active())
}
```

## available_read_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#available_read_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_available_read(stream: &AudioCaptureStream) -> usize {
    stream.available_read_frames()
}
```

## buffered_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#buffered_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_buffered(stream: &AudioCaptureStream) -> usize {
    stream.buffered_frames()
}
```

## available_write_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#available_write_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_available_write(stream: &AudioCaptureStream) -> usize {
    stream.available_write_frames()
}
```

## buffer_capacity_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#buffer_capacity_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_capacity(stream: &AudioCaptureStream) -> usize {
    stream.buffer_capacity_frames()
}
```

## buffer_fill_ratio

[仕様を見る](../../docs/capture/AudioCaptureStream.md#buffer_fill_ratio)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_fill_ratio(stream: &AudioCaptureStream) -> f32 {
    stream.buffer_fill_ratio()
}
```

## captured_device_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#captured_device_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_device_frames(stream: &AudioCaptureStream) -> u64 {
    stream.captured_device_frames()
}
```

## captured_app_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#captured_app_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_app_frames(stream: &AudioCaptureStream) -> u64 {
    stream.captured_app_frames()
}
```

## overrun_frames

[仕様を見る](../../docs/capture/AudioCaptureStream.md#overrun_frames)

```rust
use dotrs_audio::AudioCaptureStream;

fn get_overrun_frames(stream: &AudioCaptureStream) -> u64 {
    stream.overrun_frames()
}
```
