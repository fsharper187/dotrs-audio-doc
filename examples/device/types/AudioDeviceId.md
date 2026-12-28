[サンプル集トップ](../../index.md) > [device](../index.md) > AudioDeviceId ｜ [仕様リファレンスへ戻る](../../../docs/device/types/AudioDeviceId.md)

# `AudioDeviceId` コード例

## create

[仕様を見る](../../../docs/device/types/AudioDeviceId.md#create)

```rust
use dotrs_audio::{AudioDeviceId, AudioError};

fn create_id() -> Result<AudioDeviceId, AudioError> {
    AudioDeviceId::create("virt:mic-01")
}
```

## create_with_quota

[仕様を見る](../../../docs/device/types/AudioDeviceId.md#create_with_quota)

```rust
use dotrs_audio::{AudioDeviceId, AudioError, AudioQuota};

fn create_id_with_quota() -> Result<AudioDeviceId, AudioError> {
    let quota = AudioQuota::new();
    AudioDeviceId::create_with_quota("virt:spk-01", &quota)
}
```

## as_str

[仕様を見る](../../../docs/device/types/AudioDeviceId.md#as_str)

```rust
use dotrs_audio::{AudioDeviceId, AudioError};

fn inspect_id() -> Result<usize, AudioError> {
    let id = AudioDeviceId::create("virt:mic-01")?;
    Ok(id.as_str().len())
}
```
