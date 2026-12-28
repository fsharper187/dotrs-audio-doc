[仕様トップ](../index.md) > [device](./index.md) > AudioDeviceInfo ｜ [この型のコード例一覧へ](../../examples/device/AudioDeviceInfo.md)

# `AudioDeviceInfo`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/device.rs`
> - **公開経路**: `dotrs_audio::AudioDeviceInfo` / `dotrs_audio_core::AudioDeviceInfo`
> - **Feature 条件**: なし（既定 Feature 非依存）
> - **関連補助型**: [`AudioDeviceId`](./types/AudioDeviceId.md)、[`DeviceDirection`](./types/DeviceDirection.md)

## 概要

列挙されたオーディオデバイスのメタ情報（デバイス識別子・正規化済み表示名・入出力方向・提供バックエンド・既定フラグ・推奨サンプルレート／チャンネル数・排他モード対応可否）を保持する型です。

- 表示名 `name` からは制御文字（`< 0x20`, `0x7F`）が自動除去され、連続空白（`' '`, `'\t'`, `'\n'`, `'\r'`）は単一の半角スペースへ正規化・前後トリムされます。正規化後に空になった場合はデバイス ID 文字列へフォールバックします。
- `new` の初期値は `is_default: false`、`preferred_sample_rate: None`、`preferred_channels: None`、`supports_exclusive: false` です。

## 定義 / トレイト実装

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct AudioDeviceInfo { /* 内部フィールド非公開 */ }
```

## 公開メソッド一覧

### new

```rust
pub fn new(
    id: AudioDeviceId,
    name: &str,
    direction: DeviceDirection,
    backend: ActiveBackend,
) -> Self
```

- **用途**: 検証済み `AudioDeviceId` からデバイス情報を非失敗構築します（表示名を正規化）。
- **引数 / 戻り値**: `id: AudioDeviceId`、`name: &str`、`direction: DeviceDirection`、`backend: ActiveBackend`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#new)

### create

```rust
pub fn create(
    id: &str,
    name: &str,
    direction: DeviceDirection,
    backend: ActiveBackend,
) -> Result<Self, AudioError>
```

- **用途**: 既定クォータで ID を検証してデバイス情報を構築します。
- **引数 / 戻り値**: `id: &str`、`name: &str`、`direction: DeviceDirection`、`backend: ActiveBackend`。
- **エラー / 状態遷移**: ID のバイト長超過時は `QuotaExceeded`、制御文字混入時は `InvalidParameter`。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#create)

### create_with_quota

```rust
pub fn create_with_quota(
    id: &str,
    name: &str,
    direction: DeviceDirection,
    backend: ActiveBackend,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

- **用途**: 指定クォータで ID を検証してデバイス情報を構築します。
- **引数 / 戻り値**: `id: &str`、`name: &str`、`direction: DeviceDirection`、`backend: ActiveBackend`、`quota: &AudioQuota`。
- **エラー / 状態遷移**: ID がクォータ検証または制御文字検証に違反した場合は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#create_with_quota)

### with_default

```rust
pub const fn with_default(mut self, is_default: bool) -> Self
```

- **用途**: システム既定デバイスフラグを設定します。
- **引数 / 戻り値**: `is_default: bool`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#with_default)

### with_preferred_format

```rust
pub const fn with_preferred_format(mut self, sample_rate: u32, channels: u16) -> Self
```

- **用途**: 推奨サンプルレート（Hz）と推奨チャンネル数を同時設定します。
- **引数 / 戻り値**: `sample_rate: u32`、`channels: u16`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#with_preferred_format)

### with_preferred_sample_rate

```rust
pub const fn with_preferred_sample_rate(mut self, sample_rate: Option<u32>) -> Self
```

- **用途**: 推奨サンプルレート（Hz）を設定します。
- **引数 / 戻り値**: `sample_rate: Option<u32>`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#with_preferred_sample_rate)

### with_preferred_channels

```rust
pub const fn with_preferred_channels(mut self, channels: Option<u16>) -> Self
```

- **用途**: 推奨チャンネル数を設定します。
- **引数 / 戻り値**: `channels: Option<u16>`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#with_preferred_channels)

### with_supports_exclusive

```rust
pub const fn with_supports_exclusive(mut self, supports_exclusive: bool) -> Self
```

- **用途**: 排他モード対応可否フラグを設定します。
- **引数 / 戻り値**: `supports_exclusive: bool`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#with_supports_exclusive)

### id

```rust
pub const fn id(&self) -> &AudioDeviceId
```

- **用途**: デバイス ID への参照を返します。
- **引数 / 戻り値**: `&AudioDeviceId`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#id)

### name

```rust
pub fn name(&self) -> &str
```

- **用途**: 正規化済みの人間可読表示名を返します。
- **引数 / 戻り値**: `&str`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#name)

### direction

```rust
pub const fn direction(&self) -> DeviceDirection
```

- **用途**: 入出力方向を返します。
- **引数 / 戻り値**: `DeviceDirection`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#direction)

### backend

```rust
pub const fn backend(&self) -> ActiveBackend
```

- **用途**: バックエンド種別を返します。
- **引数 / 戻り値**: `ActiveBackend`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#backend)

### is_default

```rust
pub const fn is_default(&self) -> bool
```

- **用途**: システム既定デバイスかどうかを返します。
- **引数 / 戻り値**: `bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#is_default)

### preferred_sample_rate

```rust
pub const fn preferred_sample_rate(&self) -> Option<u32>
```

- **用途**: 推奨サンプルレート（Hz）を返します。
- **引数 / 戻り値**: `Option<u32>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#preferred_sample_rate)

### preferred_channels

```rust
pub const fn preferred_channels(&self) -> Option<u16>
```

- **用途**: 推奨チャンネル数を返します。
- **引数 / 戻り値**: `Option<u16>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#preferred_channels)

### supports_exclusive

```rust
pub const fn supports_exclusive(&self) -> bool
```

- **用途**: 排他モード対応可否を返します。
- **引数 / 戻り値**: `bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/AudioDeviceInfo.md#supports_exclusive)

## 関連項目

- [`DeviceEnumeration`](./DeviceEnumeration.md)
- [`DeviceSelector`](./DeviceSelector.md)
- [`VirtualDeviceBus`](./VirtualDeviceBus.md)
- [`AudioDeviceId`](./types/AudioDeviceId.md)
- [`DeviceDirection`](./types/DeviceDirection.md)
- [`ActiveBackend`](../output/types/ActiveBackend.md)
- [`AudioQuota`](../core/AudioQuota.md)
- [`AudioError`](../core/types/AudioError.md)
