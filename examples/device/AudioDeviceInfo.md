[サンプル集トップ](../index.md) > [device](./index.md) > AudioDeviceInfo ｜ [仕様リファレンスへ戻る](../../docs/device/AudioDeviceInfo.md)

# `AudioDeviceInfo` コード例

## new

[仕様を見る](../../docs/device/AudioDeviceInfo.md#new)

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceId, AudioDeviceInfo, AudioError, DeviceDirection};

fn build_with_validated_id() -> Result<AudioDeviceInfo, AudioError> {
    let id = AudioDeviceId::create("virt:spk-01")?;
    Ok(AudioDeviceInfo::new(
        id,
        "Studio  Speaker",
        DeviceDirection::Output,
        ActiveBackend::Memory,
    ))
}
```

## create

[仕様を見る](../../docs/device/AudioDeviceInfo.md#create)

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceInfo, AudioError, DeviceDirection};

fn create_info() -> Result<AudioDeviceInfo, AudioError> {
    AudioDeviceInfo::create(
        "virt:mic-01",
        "USB Mic",
        DeviceDirection::Capture,
        ActiveBackend::Memory,
    )
}
```

## create_with_quota

[仕様を見る](../../docs/device/AudioDeviceInfo.md#create_with_quota)

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceInfo, AudioError, AudioQuota, DeviceDirection};

fn create_info_with_quota() -> Result<AudioDeviceInfo, AudioError> {
    let quota = AudioQuota::new();
    AudioDeviceInfo::create_with_quota(
        "virt:mic-02",
        "Desk Mic",
        DeviceDirection::Capture,
        ActiveBackend::Memory,
        &quota,
    )
}
```

## with_default

[仕様を見る](../../docs/device/AudioDeviceInfo.md#with_default)

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceInfo, AudioError, DeviceDirection};

fn mark_default() -> Result<AudioDeviceInfo, AudioError> {
    let info = AudioDeviceInfo::create(
        "virt:out",
        "Main Output",
        DeviceDirection::Output,
        ActiveBackend::Memory,
    )?;
    Ok(info.with_default(true))
}
```

## with_preferred_format

[仕様を見る](../../docs/device/AudioDeviceInfo.md#with_preferred_format)

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceInfo, AudioError, DeviceDirection};

fn set_preferred_format() -> Result<AudioDeviceInfo, AudioError> {
    let info = AudioDeviceInfo::create(
        "virt:out",
        "Main Output",
        DeviceDirection::Output,
        ActiveBackend::Memory,
    )?;
    Ok(info.with_preferred_format(48_000, 2))
}
```

## with_preferred_sample_rate

[仕様を見る](../../docs/device/AudioDeviceInfo.md#with_preferred_sample_rate)

```rust
use dotrs_audio::AudioDeviceInfo;

fn set_rate(info: AudioDeviceInfo) -> AudioDeviceInfo {
    info.with_preferred_sample_rate(Some(44_100))
}
```

## with_preferred_channels

[仕様を見る](../../docs/device/AudioDeviceInfo.md#with_preferred_channels)

```rust
use dotrs_audio::AudioDeviceInfo;

fn set_channels(info: AudioDeviceInfo) -> AudioDeviceInfo {
    info.with_preferred_channels(Some(2))
}
```

## with_supports_exclusive

[仕様を見る](../../docs/device/AudioDeviceInfo.md#with_supports_exclusive)

```rust
use dotrs_audio::AudioDeviceInfo;

fn set_exclusive(info: AudioDeviceInfo) -> AudioDeviceInfo {
    info.with_supports_exclusive(true)
}
```

## id

[仕様を見る](../../docs/device/AudioDeviceInfo.md#id)

```rust
use dotrs_audio::{AudioDeviceId, AudioDeviceInfo};

fn read_id(info: &AudioDeviceInfo) -> &AudioDeviceId {
    info.id()
}
```

## name

[仕様を見る](../../docs/device/AudioDeviceInfo.md#name)

```rust
use dotrs_audio::AudioDeviceInfo;

fn read_name(info: &AudioDeviceInfo) -> &str {
    info.name()
}
```

## direction

[仕様を見る](../../docs/device/AudioDeviceInfo.md#direction)

```rust
use dotrs_audio::{AudioDeviceInfo, DeviceDirection};

fn read_direction(info: &AudioDeviceInfo) -> DeviceDirection {
    info.direction()
}
```

## backend

[仕様を見る](../../docs/device/AudioDeviceInfo.md#backend)

```rust
use dotrs_audio::{ActiveBackend, AudioDeviceInfo};

fn read_backend(info: &AudioDeviceInfo) -> ActiveBackend {
    info.backend()
}
```

## is_default

[仕様を見る](../../docs/device/AudioDeviceInfo.md#is_default)

```rust
use dotrs_audio::AudioDeviceInfo;

fn check_default(info: &AudioDeviceInfo) -> bool {
    info.is_default()
}
```

## preferred_sample_rate

[仕様を見る](../../docs/device/AudioDeviceInfo.md#preferred_sample_rate)

```rust
use dotrs_audio::AudioDeviceInfo;

fn read_rate(info: &AudioDeviceInfo) -> Option<u32> {
    info.preferred_sample_rate()
}
```

## preferred_channels

[仕様を見る](../../docs/device/AudioDeviceInfo.md#preferred_channels)

```rust
use dotrs_audio::AudioDeviceInfo;

fn read_channels(info: &AudioDeviceInfo) -> Option<u16> {
    info.preferred_channels()
}
```

## supports_exclusive

[仕様を見る](../../docs/device/AudioDeviceInfo.md#supports_exclusive)

```rust
use dotrs_audio::AudioDeviceInfo;

fn check_exclusive(info: &AudioDeviceInfo) -> bool {
    info.supports_exclusive()
}
```
