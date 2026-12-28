[仕様トップ](../index.md) > [device](./index.md) > DeviceSelector ｜ [この型のコード例一覧へ](../../examples/device/DeviceSelector.md)

# `DeviceSelector`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/device.rs`
> - **公開経路**: `dotrs_audio::DeviceSelector` / `dotrs_audio_core::DeviceSelector`
> - **Feature 条件**: なし（既定 Feature 非依存）
> - **関連補助型**: [`AudioDeviceId`](./types/AudioDeviceId.md)

## 概要

ストリーム作成時の明示的なデバイス選択条件を表す列挙型です。システム既定の自動選択に加え、デバイス ID の完全一致や表示名・ID の部分一致で決定論的に対象デバイスを選択できます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum DeviceSelector {
    SystemDefault,
    ById(AudioDeviceId),
    ByNameSubstring(String),
}

impl Default for DeviceSelector {
    fn default() -> Self {
        Self::new()
    }
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `SystemDefault` | システム既定デバイスを選択します（`info.is_default()` に一致）。 |
| `ById(AudioDeviceId)` | デバイス ID 完全一致で選択します。`"pulse:"` または `"alsa:"` 接頭辞を剥がした素の ID がターゲット文字列と一致する場合も一致とみなします。 |
| `ByNameSubstring(String)` | 表示名または ID に対する ASCII 大文字小文字非依存の部分一致で選択します（空クエリは常に `false`）。 |

## 公開メソッド一覧

### new

```rust
pub const fn new() -> Self
```

- **用途**: 既定値（`DeviceSelector::SystemDefault`）を構築します。
- **引数 / 戻り値**: `DeviceSelector::SystemDefault`。
- **エラー / 状態遷移**: なし（非失敗 `const fn`）。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#new)

### from_id

```rust
pub const fn from_id(id: AudioDeviceId) -> Self
```

- **用途**: 検証済み `AudioDeviceId` から `ById` セレクタを構築します。
- **引数 / 戻り値**: `id: AudioDeviceId`。
- **エラー / 状態遷移**: なし（非失敗 `const fn`）。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#from_id)

### create_by_id

```rust
pub fn create_by_id(id: &str) -> Result<Self, AudioError>
```

- **用途**: 既定クォータで検証し ID 完全一致セレクタを構築します。
- **引数 / 戻り値**: `id: &str`。
- **エラー / 状態遷移**: ID のバイト長超過時は `QuotaExceeded`、制御文字混入時は `InvalidParameter`。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#create_by_id)

### create_by_id_with_quota

```rust
pub fn create_by_id_with_quota(id: &str, quota: &AudioQuota) -> Result<Self, AudioError>
```

- **用途**: 指定クォータで検証し ID 完全一致セレクタを構築します。
- **引数 / 戻り値**: `id: &str`、`quota: &AudioQuota`。
- **エラー / 状態遷移**: クォータまたは制御文字検証に違反した場合は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#create_by_id_with_quota)

### create_by_name

```rust
pub fn create_by_name(query: &str) -> Result<Self, AudioError>
```

- **用途**: 既定クォータで検証し表示名・ID 部分一致セレクタを構築します。
- **引数 / 戻り値**: `query: &str`。
- **エラー / 状態遷移**: クエリ長超過時は `QuotaExceeded`、制御文字混入時は `InvalidParameter`。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#create_by_name)

### create_by_name_with_quota

```rust
pub fn create_by_name_with_quota(query: &str, quota: &AudioQuota) -> Result<Self, AudioError>
```

- **用途**: 指定クォータで検証し表示名・ID 部分一致セレクタを構築します。
- **引数 / 戻り値**: `query: &str`、`quota: &AudioQuota`。
- **エラー / 状態遷移**: クォータまたは制御文字検証に違反した場合は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#create_by_name_with_quota)

### matches

```rust
pub fn matches(&self, info: &AudioDeviceInfo) -> bool
```

- **用途**: 対象デバイス情報がこの選択条件に合致するかを決定論的に判定します。
- **引数 / 戻り値**: `info: &AudioDeviceInfo`。合致すれば `true`。
- **エラー / 状態遷移**: なし。`ById` では `"pulse:"` / `"alsa:"` 接頭辞除去比較にも対応し、`ByNameSubstring` は空文字列に対して常に `false` を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceSelector.md#matches)

## 関連項目

- [`AudioDeviceInfo`](./AudioDeviceInfo.md)
- [`AudioDeviceId`](./types/AudioDeviceId.md)
- [`VirtualDeviceBus`](./VirtualDeviceBus.md)
- [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md)
- [`AudioOutputOptions`](../output/AudioOutputOptions.md)
- [`AudioQuota`](../core/AudioQuota.md)
- [`AudioError`](../core/types/AudioError.md)
