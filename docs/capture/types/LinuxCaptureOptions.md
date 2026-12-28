[仕様トップ](../../index.md) > [capture](../index.md) > LinuxCaptureOptions ｜ [この型のコード例一覧へ](../../../examples/capture/types/LinuxCaptureOptions.md)

# `LinuxCaptureOptions`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_options.rs`
> - **公開経路**: `dotrs_audio::LinuxCaptureOptions` / `dotrs_audio_core::LinuxCaptureOptions`
> - **Feature 条件**: なし（**全 OS で常時コンパイル可能** — アプリ側の `#[cfg(unix)]` 不要）
> - **親オプション**: [`AudioCaptureOptions`](../AudioCaptureOptions.md)

## 概要

Linux 環境向けの録音固有オプションを保持する `Copy` 値型です。PulseAudio / ALSA のバックエンド選択方針、駆動モード上書き、および録音モード上書きを設定できます。[`enumerate_capture_devices_with_options`](../../device/DeviceEnumeration.md#enumerate_capture_devices_with_options) もこの設定の `backend()` を参照します。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct LinuxCaptureOptions { /* 内部フィールド非公開 */ }

impl Default for LinuxCaptureOptions {
    fn default() -> Self {
        Self::new()
    }
}
```

### 既定値一覧（`LinuxCaptureOptions::new()`）

| 項目 | 既定値 |
| :--- | :--- |
| `backend` | `LinuxBackendPolicy::PulseThenAlsa` |
| `drive_mode_override` | `None` |
| `capture_mode_override` | `None` |

## 公開メソッド一覧

### new

```rust
pub const fn new() -> Self
```

- **用途**: 既定値で `LinuxCaptureOptions` を構築します。
- **引数 / 戻り値**: 既定値の `Self`。
- **エラー / 状態遷移**: なし（非失敗 `const fn`）。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#new)

### with_backend

```rust
pub const fn with_backend(mut self, backend: LinuxBackendPolicy) -> Self
```

- **用途**: Linux バックエンド方針を設定します。
- **引数 / 戻り値**: `backend: LinuxBackendPolicy`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#with_backend)

### with_drive_mode_override

```rust
pub const fn with_drive_mode_override(mut self, drive_mode: DriveMode) -> Self
```

- **用途**: 駆動モードの Linux 向け上書きを設定します。
- **引数 / 戻り値**: `drive_mode: DriveMode`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#with_drive_mode_override)

### clear_drive_mode_override

```rust
pub const fn clear_drive_mode_override(mut self) -> Self
```

- **用途**: 駆動モード上書きを解除して `None` に戻します。
- **引数 / 戻り値**: 更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#clear_drive_mode_override)

### with_capture_mode_override

```rust
pub const fn with_capture_mode_override(mut self, capture_mode: CaptureMode) -> Self
```

- **用途**: 録音モード（`Microphone` / `Loopback`）の Linux 向け上書きを設定します。
- **引数 / 戻り値**: `capture_mode: CaptureMode`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#with_capture_mode_override)

### clear_capture_mode_override

```rust
pub const fn clear_capture_mode_override(mut self) -> Self
```

- **用途**: 録音モード上書きを解除して `None` に戻します。
- **引数 / 戻り値**: 更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#clear_capture_mode_override)

### backend

```rust
pub const fn backend(&self) -> LinuxBackendPolicy
```

- **用途**: 設定された Linux バックエンド方針を返します。
- **引数 / 戻り値**: `LinuxBackendPolicy`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#backend)

### drive_mode_override

```rust
pub const fn drive_mode_override(&self) -> Option<DriveMode>
```

- **用途**: 駆動モード上書き設定を返します。
- **引数 / 戻り値**: `Option<DriveMode>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#drive_mode_override)

### capture_mode_override

```rust
pub const fn capture_mode_override(&self) -> Option<CaptureMode>
```

- **用途**: 録音モード上書き設定を返します。
- **引数 / 戻り値**: `Option<CaptureMode>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#capture_mode_override)

### effective_drive_mode

```rust
pub const fn effective_drive_mode(&self, default_mode: DriveMode) -> DriveMode
```

- **用途**: 共通駆動モードに上書きを適用した実効値を返します。
- **引数 / 戻り値**: `default_mode: DriveMode`。上書きが `Some(m)` なら `m`、それ以外は `default_mode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#effective_drive_mode)

### effective_capture_mode

```rust
pub const fn effective_capture_mode(&self, default_mode: CaptureMode) -> CaptureMode
```

- **用途**: 共通録音モードに上書きを適用した実効値を返します。
- **引数 / 戻り値**: `default_mode: CaptureMode`。上書きが `Some(m)` なら `m`、それ以外は `default_mode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/LinuxCaptureOptions.md#effective_capture_mode)

## 関連項目

- [`AudioCaptureOptions`](../AudioCaptureOptions.md)
- [`WindowsCaptureOptions`](./WindowsCaptureOptions.md)
- [`CaptureMode`](./CaptureMode.md)
- [`DeviceEnumeration`](../../device/DeviceEnumeration.md)
- [`LinuxOutputOptions`](../../output/types/LinuxOutputOptions.md)
- [`LinuxBackendPolicy`](../../output/types/LinuxBackendPolicy.md)
- [`DriveMode`](../../output/types/DriveMode.md)
