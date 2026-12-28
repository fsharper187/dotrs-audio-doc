[仕様トップ](../../index.md) > [device](../index.md) > AudioDeviceId ｜ [この型のコード例一覧へ](../../../examples/device/types/AudioDeviceId.md)

# `AudioDeviceId`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/device.rs`
> - **公開経路**: `dotrs_audio::AudioDeviceId` / `dotrs_audio_core::AudioDeviceId`
> - **Feature 条件**: なし（既定 Feature 非依存）

## 概要

クォータ上限チェックおよび制御文字排除の検証を通過したオーディオデバイス識別子です。`Hash`・`Ord`・`Display` を実装しているため、集合・マップのキーやログ出力へ安全に利用できます。

### 検証ルール

- `AudioQuota::validate_device_id_bytes` によるバイト長上限チェック（既定 512 バイト）。
- NUL（`0x00`）・制御文字（`< 0x20`）・DEL（`0x7F`）を含む文字列は `AudioErrorKind::InvalidParameter` で拒否されます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Debug, Eq, Hash, Ord, PartialEq, PartialOrd)]
pub struct AudioDeviceId { /* 内部フィールド非公開 */ }

impl fmt::Display for AudioDeviceId {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(self.value.as_str())
    }
}
```

## 公開メソッド一覧

### create

```rust
pub fn create(id: &str) -> Result<Self, AudioError>
```

- **用途**: 既定クォータ（`AudioQuota::new()`）で検証してデバイス識別子を構築します。
- **引数 / 戻り値**: `id: &str`。
- **エラー / 状態遷移**: バイト長超過時は `QuotaExceeded`、制御文字混入時は `InvalidParameter`。
- **コード例**: [コード例へ](../../../examples/device/types/AudioDeviceId.md#create)

### create_with_quota

```rust
pub fn create_with_quota(id: &str, quota: &AudioQuota) -> Result<Self, AudioError>
```

- **用途**: 指定クォータで検証してデバイス識別子を構築します。
- **引数 / 戻り値**: `id: &str`、`quota: &AudioQuota`。
- **エラー / 状態遷移**: クォータ違反時は `QuotaExceeded`、制御文字混入時は `InvalidParameter`。
- **コード例**: [コード例へ](../../../examples/device/types/AudioDeviceId.md#create_with_quota)

### as_str

```rust
pub fn as_str(&self) -> &str
```

- **用途**: 内部の識別子文字列スライスを返します。
- **引数 / 戻り値**: `&str`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/device/types/AudioDeviceId.md#as_str)

## 関連項目

- [`AudioDeviceInfo`](../AudioDeviceInfo.md)
- [`DeviceSelector`](../DeviceSelector.md)
- [`VirtualDeviceBus`](../VirtualDeviceBus.md)
- [`AudioCaptureOptions`](../../capture/AudioCaptureOptions.md)
- [`AudioCaptureStream`](../../capture/AudioCaptureStream.md)
- [`AudioQuota`](../../core/AudioQuota.md)
- [`AudioError`](../../core/types/AudioError.md)
