[サンプル集トップ](../index.md) > [device](./index.md) > DeviceSelector ｜ [仕様リファレンスへ戻る](../../docs/device/DeviceSelector.md)

# `DeviceSelector` コード例

## new

[仕様を見る](../../docs/device/DeviceSelector.md#new)

```rust
use dotrs_audio::DeviceSelector;

fn default_selector() -> DeviceSelector {
    DeviceSelector::new()
}
```

## from_id

[仕様を見る](../../docs/device/DeviceSelector.md#from_id)

```rust
use dotrs_audio::{AudioDeviceId, AudioError, DeviceSelector};

fn selector_from_id() -> Result<DeviceSelector, AudioError> {
    let id = AudioDeviceId::create("virt:mic-01")?;
    Ok(DeviceSelector::from_id(id))
}
```

## create_by_id

[仕様を見る](../../docs/device/DeviceSelector.md#create_by_id)

```rust
use dotrs_audio::{AudioError, DeviceSelector};

fn by_id() -> Result<DeviceSelector, AudioError> {
    DeviceSelector::create_by_id("pulse:alsa_input.usb")
}
```

## create_by_id_with_quota

[仕様を見る](../../docs/device/DeviceSelector.md#create_by_id_with_quota)

```rust
use dotrs_audio::{AudioError, AudioQuota, DeviceSelector};

fn by_id_with_quota() -> Result<DeviceSelector, AudioError> {
    let quota = AudioQuota::new();
    DeviceSelector::create_by_id_with_quota("virt:mic-02", &quota)
}
```

## create_by_name

[仕様を見る](../../docs/device/DeviceSelector.md#create_by_name)

```rust
use dotrs_audio::{AudioError, DeviceSelector};

fn by_name() -> Result<DeviceSelector, AudioError> {
    DeviceSelector::create_by_name("studio")
}
```

## create_by_name_with_quota

[仕様を見る](../../docs/device/DeviceSelector.md#create_by_name_with_quota)

```rust
use dotrs_audio::{AudioError, AudioQuota, DeviceSelector};

fn by_name_with_quota() -> Result<DeviceSelector, AudioError> {
    let quota = AudioQuota::new();
    DeviceSelector::create_by_name_with_quota("headset", &quota)
}
```

## matches

[仕様を見る](../../docs/device/DeviceSelector.md#matches)

ASCII 大文字小文字を区別しない表示名部分一致と、`"pulse:"` 接頭辞除去による ID 一致の例です。

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceInfo, AudioError, DeviceDirection, DeviceSelector};

fn test_matching() -> Result<(bool, bool), AudioError> {
    let info = AudioDeviceInfo::create(
        "pulse:usb_mic_1",
        "Studio USB Microphone",
        DeviceDirection::Capture,
        ActiveBackend::PulseSocket,
    )?;
    let by_raw_id = DeviceSelector::create_by_id("usb_mic_1")?;
    let by_name = DeviceSelector::create_by_name("studio usb")?;
    Ok((by_raw_id.matches(&info), by_name.matches(&info)))
}
```
