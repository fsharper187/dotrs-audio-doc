[サンプル集トップ](../index.md) > [device](./index.md) > VirtualDeviceBus ｜ [仕様リファレンスへ戻る](../../docs/device/VirtualDeviceBus.md)

# `VirtualDeviceBus` コード例

## new

[仕様を見る](../../docs/device/VirtualDeviceBus.md#new)

```rust
use dotrs_audio::VirtualDeviceBus;

fn create_bus() -> VirtualDeviceBus {
    VirtualDeviceBus::new()
}
```

## register_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#register_device)

```rust
use dotrs_audio::{
    ActiveBackend, AudioDeviceId, AudioDeviceInfo, AudioError, DeviceDirection, VirtualDeviceBus,
};

fn register_custom() -> Result<AudioDeviceId, AudioError> {
    let bus = VirtualDeviceBus::new();
    let info = AudioDeviceInfo::create(
        "virt:custom-mic",
        "Custom Mic",
        DeviceDirection::Capture,
        ActiveBackend::Memory,
    )?
    .with_default(true)
    .with_preferred_format(48_000, 1);
    bus.register_device(info)
}
```

## register_output_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#register_output_device)

```rust
use dotrs_audio::{AudioDeviceId, AudioError, VirtualDeviceBus};

fn register_spk() -> Result<AudioDeviceId, AudioError> {
    let bus = VirtualDeviceBus::new();
    bus.register_output_device("virt:spk", "Virtual Speaker", 48_000, 2, true)
}
```

## register_capture_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#register_capture_device)

```rust
use dotrs_audio::{AudioDeviceId, AudioError, VirtualDeviceBus};

fn register_mic() -> Result<AudioDeviceId, AudioError> {
    let bus = VirtualDeviceBus::new();
    bus.register_capture_device("virt:mic", "Virtual Mic", 48_000, 2, true)
}
```

## unplug_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#unplug_device)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn unplug_example() -> Result<bool, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Virtual Mic", 48_000, 2, true)?;
    Ok(bus.unplug_device(&id))
}
```

## replug_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#replug_device)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn replug_example() -> Result<bool, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Virtual Mic", 48_000, 2, true)?;
    let _ = bus.unplug_device(&id);
    Ok(bus.replug_device(&id))
}
```

## set_default_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#set_default_device)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn switch_default() -> Result<bool, AudioError> {
    let bus = VirtualDeviceBus::new();
    let _first = bus.register_output_device("virt:a", "Device A", 48_000, 2, true)?;
    let second = bus.register_output_device("virt:b", "Device B", 48_000, 2, false)?;
    Ok(bus.set_default_device(&second))
}
```

## is_device_online

[仕様を見る](../../docs/device/VirtualDeviceBus.md#is_device_online)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn check_online() -> Result<bool, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_output_device("virt:spk", "Speaker", 48_000, 2, true)?;
    Ok(bus.is_device_online(&id))
}
```

## is_session_alive

[仕様を見る](../../docs/device/VirtualDeviceBus.md#is_session_alive)

抜去・再接続の後に旧エポックが無効化されることを確認する例です。

```rust
use dotrs_audio::{AudioError, DeviceDirection, DeviceSelector, VirtualDeviceBus};

fn check_epoch() -> Result<(bool, bool), AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Mic", 48_000, 2, true)?;
    let (_info, epoch) = bus.resolve_device(DeviceDirection::Capture, &DeviceSelector::new())?;
    let alive_before = bus.is_session_alive(&id, epoch);
    let _ = bus.unplug_device(&id);
    let _ = bus.replug_device(&id);
    let alive_after = bus.is_session_alive(&id, epoch);
    Ok((alive_before, alive_after))
}
```

## enumerate_devices

[仕様を見る](../../docs/device/VirtualDeviceBus.md#enumerate_devices)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, DeviceDirection, VirtualDeviceBus};

fn list_online() -> Result<Vec<AudioDeviceInfo>, AudioError> {
    let bus = VirtualDeviceBus::new();
    let _ = bus.register_capture_device("virt:mic", "Mic", 48_000, 2, true)?;
    Ok(bus.enumerate_devices(DeviceDirection::Capture))
}
```

## default_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#default_device)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, DeviceDirection, VirtualDeviceBus};

fn get_default() -> Result<Option<AudioDeviceInfo>, AudioError> {
    let bus = VirtualDeviceBus::new();
    let _ = bus.register_output_device("virt:spk", "Speaker", 48_000, 2, true)?;
    Ok(bus.default_device(DeviceDirection::Output))
}
```

## resolve_device

[仕様を見る](../../docs/device/VirtualDeviceBus.md#resolve_device)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, DeviceDirection, DeviceSelector, VirtualDeviceBus};

fn resolve_example() -> Result<(AudioDeviceInfo, u64), AudioError> {
    let bus = VirtualDeviceBus::new();
    let _ = bus.register_capture_device("virt:mic", "USB Mic", 48_000, 2, true)?;
    let selector = DeviceSelector::create_by_name("usb")?;
    bus.resolve_device(DeviceDirection::Capture, &selector)
}
```

## append_output_samples

[仕様を見る](../../docs/device/VirtualDeviceBus.md#append_output_samples)

```rust
use dotrs_audio::{AudioError, DeviceDirection, DeviceSelector, VirtualDeviceBus};

fn append_output() -> Result<(), AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_output_device("virt:spk", "Speaker", 48_000, 2, true)?;
    let (_info, epoch) = bus.resolve_device(DeviceDirection::Output, &DeviceSelector::new())?;
    bus.append_output_samples(&id, epoch, &[0.25_f32, -0.25_f32])
}
```

## captured_output_samples

[仕様を見る](../../docs/device/VirtualDeviceBus.md#captured_output_samples)

```rust
use dotrs_audio::{AudioError, DeviceDirection, DeviceSelector, VirtualDeviceBus};

fn peek_captured() -> Result<Vec<f32>, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_output_device("virt:spk", "Speaker", 48_000, 2, true)?;
    let (_info, epoch) = bus.resolve_device(DeviceDirection::Output, &DeviceSelector::new())?;
    bus.append_output_samples(&id, epoch, &[0.5_f32, 0.5_f32])?;
    Ok(bus.captured_output_samples(&id))
}
```

## take_captured_output_samples

[仕様を見る](../../docs/device/VirtualDeviceBus.md#take_captured_output_samples)

```rust
use dotrs_audio::{AudioError, DeviceDirection, DeviceSelector, VirtualDeviceBus};

fn drain_captured() -> Result<Vec<f32>, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_output_device("virt:spk", "Speaker", 48_000, 2, true)?;
    let (_info, epoch) = bus.resolve_device(DeviceDirection::Output, &DeviceSelector::new())?;
    bus.append_output_samples(&id, epoch, &[0.5_f32, -0.5_f32])?;
    Ok(bus.take_captured_output_samples(&id))
}
```

## inject_capture_frames_f32

[仕様を見る](../../docs/device/VirtualDeviceBus.md#inject_capture_frames_f32)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn inject_f32() -> Result<usize, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Mic", 48_000, 2, true)?;
    bus.inject_capture_frames_f32(&id, &[0.1_f32, -0.1_f32, 0.2_f32, -0.2_f32])
}
```

## inject_capture_frames_i16

[仕様を見る](../../docs/device/VirtualDeviceBus.md#inject_capture_frames_i16)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn inject_i16() -> Result<usize, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Mic", 48_000, 2, true)?;
    bus.inject_capture_frames_i16(&id, &[1_024_i16, -1_024_i16, 2_048_i16, -2_048_i16])
}
```

## read_capture_samples

[仕様を見る](../../docs/device/VirtualDeviceBus.md#read_capture_samples)

```rust
use dotrs_audio::{AudioError, DeviceDirection, DeviceSelector, VirtualDeviceBus};

fn read_samples() -> Result<usize, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Mic", 48_000, 2, true)?;
    let (_info, epoch) = bus.resolve_device(DeviceDirection::Capture, &DeviceSelector::new())?;
    let _ = bus.inject_capture_frames_f32(&id, &[0.25_f32; 4])?;
    let mut out = [0.0_f32; 4];
    bus.read_capture_samples(&id, epoch, &mut out)
}
```

## pending_capture_frames

[仕様を見る](../../docs/device/VirtualDeviceBus.md#pending_capture_frames)

```rust
use dotrs_audio::{AudioError, VirtualDeviceBus};

fn check_pending() -> Result<usize, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_capture_device("virt:mic", "Mic", 48_000, 2, true)?;
    let _ = bus.inject_capture_frames_f32(&id, &[0.25_f32; 8])?;
    Ok(bus.pending_capture_frames(&id))
}
```
