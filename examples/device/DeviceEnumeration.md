[サンプル集トップ](../index.md) > [device](./index.md) > DeviceEnumeration ｜ [仕様リファレンスへ戻る](../../docs/device/DeviceEnumeration.md)

# `DeviceEnumeration` コード例

## enumerate_devices

[仕様を見る](../../docs/device/DeviceEnumeration.md#enumerate_devices)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, DeviceDirection, enumerate_devices};

fn list_by_direction(direction: DeviceDirection) -> Result<Vec<AudioDeviceInfo>, AudioError> {
    enumerate_devices(direction)
}
```

## enumerate_output_devices

[仕様を見る](../../docs/device/DeviceEnumeration.md#enumerate_output_devices)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, enumerate_output_devices};

fn list_outputs() -> Result<Vec<AudioDeviceInfo>, AudioError> {
    enumerate_output_devices()
}
```

## enumerate_capture_devices

[仕様を見る](../../docs/device/DeviceEnumeration.md#enumerate_capture_devices)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, enumerate_capture_devices};

fn list_captures() -> Result<Vec<AudioDeviceInfo>, AudioError> {
    enumerate_capture_devices()
}
```

## default_output_device

[仕様を見る](../../docs/device/DeviceEnumeration.md#default_output_device)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, default_output_device};

fn get_default_output() -> Result<Option<AudioDeviceInfo>, AudioError> {
    default_output_device()
}
```

## default_capture_device

[仕様を見る](../../docs/device/DeviceEnumeration.md#default_capture_device)

```rust
use dotrs_audio::{AudioDeviceInfo, AudioError, default_capture_device};

fn get_default_capture() -> Result<Option<AudioDeviceInfo>, AudioError> {
    default_capture_device()
}
```

## enumerate_output_devices_with_options

[仕様を見る](../../docs/device/DeviceEnumeration.md#enumerate_output_devices_with_options)

仮想デバイスバスまたは `OutputTarget::Memory` を指定した再生デバイス列挙例です。

```rust
use dotrs_audio::{
    AudioDeviceInfo, AudioError, AudioOutputOptions, OutputTarget,
    enumerate_output_devices_with_options,
};

fn list_memory_output() -> Result<Vec<AudioDeviceInfo>, AudioError> {
    let options = AudioOutputOptions::new()
        .with_target(OutputTarget::Memory)
        .with_simulated_device_format(48_000, 2);
    enumerate_output_devices_with_options(&options)
}
```

## enumerate_capture_devices_with_options

[仕様を見る](../../docs/device/DeviceEnumeration.md#enumerate_capture_devices_with_options)

仮想デバイスバスを接続した録音デバイス列挙例です。

```rust
use dotrs_audio::{
    AudioCaptureOptions, AudioDeviceInfo, AudioError, VirtualDeviceBus,
    enumerate_capture_devices_with_options,
};

fn list_virtual_capture() -> Result<Vec<AudioDeviceInfo>, AudioError> {
    let bus = VirtualDeviceBus::new();
    let _ = bus.register_capture_device("virt:mic-1", "Virtual Mic 1", 48_000, 2, true)?;
    let options = AudioCaptureOptions::new().with_virtual_bus(bus);
    enumerate_capture_devices_with_options(&options)
}
```
