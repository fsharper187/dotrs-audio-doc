[仕様トップ](../index.md) > [device](./index.md) > ReconnectPolicy ｜ [この型のコード例一覧へ](../../examples/device/ReconnectPolicy.md)

# `ReconnectPolicy`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/reconnect.rs`
> - **公開経路**: `dotrs_audio::ReconnectPolicy` / `dotrs_audio_core::ReconnectPolicy`
> - **Feature 条件**: なし（既定 Feature 非依存）
> - **関連補助型**: [`ReconnectMode`](./types/ReconnectMode.md)、[`DeviceFallbackPolicy`](../output/types/DeviceFallbackPolicy.md)

## 概要

ストリーム切断検知時の自動復旧ポリシーを保持する `Copy` 値型です。再接続モード、最大再試行回数、非ブロッキング再試行間隔、および試行回数枯渇時のフォールバック方針を定義します。

### 内部クランプ上限（非公開定数）

- `MAX_RECONNECT_ATTEMPTS: u32 = 64`（`with_max_attempts` で超過値をクランプ）
- `MAX_RETRY_INTERVAL_MS: u32 = 10_000`（`with_retry_interval_ms` で超過値をクランプ、`0` は即時試行）

### プリセット既定値比較

| コンストラクタ | `mode` | `max_attempts` | `retry_interval_ms` | `exhausted_fallback` |
| :--- | :--- | :---: | :---: | :--- |
| `new()` | `Disabled` | `3` | `100` | `ReturnError` |
| `same_or_default()` | `SameDeviceThenDefault` | `5` | `100` | `ReturnError` |
| `same_device()` | `SameDevice` | `5` | `100` | `ReturnError` |
| `system_default()` | `SystemDefaultOnly` | `5` | `100` | `ReturnError` |

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct ReconnectPolicy { /* 内部フィールド非公開 */ }

impl Default for ReconnectPolicy {
    fn default() -> Self {
        Self::new()
    }
}
```

## 公開メソッド一覧

### new

```rust
pub const fn new() -> Self
```

- **用途**: 自動再接続無効の既定値で構築します。
- **引数 / 戻り値**: 既定値の `Self`。
- **エラー / 状態遷移**: なし（非失敗 `const fn`）。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#new)

### same_or_default

```rust
pub const fn same_or_default() -> Self
```

- **用途**: 同一デバイス再試行後、不在時にシステム既定へ切り替えるプリセットです。
- **引数 / 戻り値**: `SameDeviceThenDefault` / `max_attempts: 5` / `retry_interval_ms: 100` / `ReturnError`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#same_or_default)

### same_device

```rust
pub const fn same_device() -> Self
```

- **用途**: 切断前と同一デバイスのみへ再接続するプリセットです。
- **引数 / 戻り値**: `SameDevice` / `max_attempts: 5` / `retry_interval_ms: 100` / `ReturnError`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#same_device)

### system_default

```rust
pub const fn system_default() -> Self
```

- **用途**: 切断検知時にシステム既定デバイスへ切り替えるプリセットです。
- **引数 / 戻り値**: `SystemDefaultOnly` / `max_attempts: 5` / `retry_interval_ms: 100` / `ReturnError`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#system_default)

### with_mode

```rust
pub const fn with_mode(mut self, mode: ReconnectMode) -> Self
```

- **用途**: 自動再接続モードを設定します。
- **引数 / 戻り値**: `mode: ReconnectMode`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#with_mode)

### with_max_attempts

```rust
pub const fn with_max_attempts(mut self, max_attempts: u32) -> Self
```

- **用途**: 最大再試行回数を設定します（上限 `64` でクランプ）。
- **引数 / 戻り値**: `max_attempts: u32`。更新後の `Self`。
- **エラー / 状態遷移**: `0` を設定すると `is_enabled()` は `false` になります。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#with_max_attempts)

### with_retry_interval_ms

```rust
pub const fn with_retry_interval_ms(mut self, retry_interval_ms: u32) -> Self
```

- **用途**: 非ブロッキング再試行間隔（ミリ秒）を設定します（上限 `10_000` でクランプ、`0` は即時試行）。
- **引数 / 戻り値**: `retry_interval_ms: u32`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#with_retry_interval_ms)

### with_exhausted_fallback

```rust
pub const fn with_exhausted_fallback(mut self, fallback: DeviceFallbackPolicy) -> Self
```

- **用途**: 最大試行回数枯渇時のフォールバック方針を設定します。
- **引数 / 戻り値**: `fallback: DeviceFallbackPolicy`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#with_exhausted_fallback)

### mode

```rust
pub const fn mode(&self) -> ReconnectMode
```

- **用途**: 自動再接続モードを返します。
- **引数 / 戻り値**: `ReconnectMode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#mode)

### max_attempts

```rust
pub const fn max_attempts(&self) -> u32
```

- **用途**: 最大再試行回数を返します。
- **引数 / 戻り値**: `u32`（`0..=64`）。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#max_attempts)

### retry_interval_ms

```rust
pub const fn retry_interval_ms(&self) -> u32
```

- **用途**: 非ブロッキング再試行間隔（ミリ秒）を返します。
- **引数 / 戻り値**: `u32`（`0..=10_000`）。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#retry_interval_ms)

### exhausted_fallback

```rust
pub const fn exhausted_fallback(&self) -> DeviceFallbackPolicy
```

- **用途**: 枯渇時フォールバック方針を返します。
- **引数 / 戻り値**: `DeviceFallbackPolicy`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#exhausted_fallback)

### is_enabled

```rust
pub const fn is_enabled(&self) -> bool
```

- **用途**: 自動再接続が有効かどうかを返します。
- **引数 / 戻り値**: `mode != ReconnectMode::Disabled && max_attempts > 0` のとき `true`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/ReconnectPolicy.md#is_enabled)

## 関連項目

- [`ReconnectMode`](./types/ReconnectMode.md)
- [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md)
- [`AudioCaptureStream`](../capture/AudioCaptureStream.md)
- [`AudioOutputStream`](../output/AudioOutputStream.md)
- [`DeviceFallbackPolicy`](../output/types/DeviceFallbackPolicy.md)
