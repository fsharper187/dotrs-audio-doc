[仕様トップ](../../index.md) > [capture](../index.md) > WindowsCaptureOptions ｜ [この型のコード例一覧へ](../../../examples/capture/types/WindowsCaptureOptions.md)

# `WindowsCaptureOptions`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_options.rs`
> - **公開経路**: `dotrs_audio::WindowsCaptureOptions` / `dotrs_audio_core::WindowsCaptureOptions`
> - **Feature 条件**: なし（**全 OS で常時コンパイル可能** — アプリ側の `#[cfg(windows)]` 不要）
> - **親オプション**: [`AudioCaptureOptions`](../AudioCaptureOptions.md)

## 概要

Windows 環境向けの録音固有オプションを保持する `Copy` 値型です。バックエンド種別・共有／排他モード・駆動モード上書き・録音モード上書き・排他モード時の目標バッファ周期・排他初期化失敗時の共有自動退避フラグを設定できます。

## 定義 / トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct WindowsCaptureOptions { /* 内部フィールド非公開 */ }

impl Default for WindowsCaptureOptions {
    fn default() -> Self {
        Self::new()
    }
}
```

### 既定値一覧（`WindowsCaptureOptions::new()`）

| 項目 | 既定値 |
| :--- | :--- |
| `backend` | `WindowsBackend::Wasapi` |
| `share_mode` | `ShareMode::Shared` |
| `drive_mode_override` | `None` |
| `capture_mode_override` | `None` |
| `exclusive_period_micros` | `None` |
| `exclusive_fallback_to_shared` | `false` |

## 公開メソッド一覧

### new

```rust
pub const fn new() -> Self
```

- **用途**: 既定値で `WindowsCaptureOptions` を構築します。
- **引数 / 戻り値**: 既定値の `Self`。
- **エラー / 状態遷移**: なし（非失敗 `const fn`）。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#new)

### with_backend

```rust
pub const fn with_backend(mut self, backend: WindowsBackend) -> Self
```

- **用途**: Windows バックエンドを設定します。
- **引数 / 戻り値**: `backend: WindowsBackend`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#with_backend)

### with_share_mode

```rust
pub const fn with_share_mode(mut self, share_mode: ShareMode) -> Self
```

- **用途**: 共有・排他モードを設定します。
- **引数 / 戻り値**: `share_mode: ShareMode`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#with_share_mode)

### with_drive_mode_override

```rust
pub const fn with_drive_mode_override(mut self, drive_mode: DriveMode) -> Self
```

- **用途**: 駆動モードの Windows 向け上書きを設定します。
- **引数 / 戻り値**: `drive_mode: DriveMode`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#with_drive_mode_override)

### clear_drive_mode_override

```rust
pub const fn clear_drive_mode_override(mut self) -> Self
```

- **用途**: 駆動モード上書きを解除して `None` に戻します。
- **引数 / 戻り値**: 更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#clear_drive_mode_override)

### with_capture_mode_override

```rust
pub const fn with_capture_mode_override(mut self, capture_mode: CaptureMode) -> Self
```

- **用途**: 録音モード（`Microphone` / `Loopback`）の Windows 向け上書きを設定します。
- **引数 / 戻り値**: `capture_mode: CaptureMode`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#with_capture_mode_override)

### clear_capture_mode_override

```rust
pub const fn clear_capture_mode_override(mut self) -> Self
```

- **用途**: 録音モード上書きを解除して `None` に戻します。
- **引数 / 戻り値**: 更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#clear_capture_mode_override)

### with_exclusive_period_micros

```rust
pub const fn with_exclusive_period_micros(mut self, micros: u32) -> Self
```

- **用途**: 排他モード時の目標バッファ周期（マイクロ秒）を設定します。
- **引数 / 戻り値**: `micros: u32`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#with_exclusive_period_micros)

### clear_exclusive_period_micros

```rust
pub const fn clear_exclusive_period_micros(mut self) -> Self
```

- **用途**: 排他モード時の目標バッファ周期指定を解除して `None` に戻します。
- **引数 / 戻り値**: 更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#clear_exclusive_period_micros)

### with_exclusive_fallback_to_shared

```rust
pub const fn with_exclusive_fallback_to_shared(mut self, allow: bool) -> Self
```

- **用途**: 排他モード初期化失敗時に共有モードへ自動退避するかどうかを設定します。
- **引数 / 戻り値**: `allow: bool`。更新後の `Self`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#with_exclusive_fallback_to_shared)

### backend

```rust
pub const fn backend(&self) -> WindowsBackend
```

- **用途**: 設定された Windows バックエンドを返します。
- **引数 / 戻り値**: `WindowsBackend`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#backend)

### share_mode

```rust
pub const fn share_mode(&self) -> ShareMode
```

- **用途**: 設定された共有・排他モードを返します。
- **引数 / 戻り値**: `ShareMode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#share_mode)

### drive_mode_override

```rust
pub const fn drive_mode_override(&self) -> Option<DriveMode>
```

- **用途**: 駆動モード上書き設定を返します。
- **引数 / 戻り値**: `Option<DriveMode>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#drive_mode_override)

### capture_mode_override

```rust
pub const fn capture_mode_override(&self) -> Option<CaptureMode>
```

- **用途**: 録音モード上書き設定を返します。
- **引数 / 戻り値**: `Option<CaptureMode>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#capture_mode_override)

### exclusive_period_micros

```rust
pub const fn exclusive_period_micros(&self) -> Option<u32>
```

- **用途**: 排他モード時の目標バッファ周期（マイクロ秒）を返します。
- **引数 / 戻り値**: `Option<u32>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#exclusive_period_micros)

### exclusive_fallback_to_shared

```rust
pub const fn exclusive_fallback_to_shared(&self) -> bool
```

- **用途**: 排他モード失敗時の共有モード自動退避設定を返します。
- **引数 / 戻り値**: `bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#exclusive_fallback_to_shared)

### effective_drive_mode

```rust
pub const fn effective_drive_mode(&self, default_mode: DriveMode) -> DriveMode
```

- **用途**: 共通駆動モードに上書きを適用した実効値を返します。
- **引数 / 戻り値**: `default_mode: DriveMode`。上書きが `Some(m)` なら `m`、それ以外は `default_mode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#effective_drive_mode)

### effective_capture_mode

```rust
pub const fn effective_capture_mode(&self, default_mode: CaptureMode) -> CaptureMode
```

- **用途**: 共通録音モードに上書きを適用した実効値を返します。
- **引数 / 戻り値**: `default_mode: CaptureMode`。上書きが `Some(m)` なら `m`、それ以外は `default_mode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../../examples/capture/types/WindowsCaptureOptions.md#effective_capture_mode)

## 関連項目

- [`AudioCaptureOptions`](../AudioCaptureOptions.md)
- [`LinuxCaptureOptions`](./LinuxCaptureOptions.md)
- [`CaptureMode`](./CaptureMode.md)
- [`WindowsOutputOptions`](../../output/types/WindowsOutputOptions.md)
- [`WindowsBackend`](../../output/types/WindowsBackend.md)
- [`ShareMode`](../../output/types/ShareMode.md)
- [`DriveMode`](../../output/types/DriveMode.md)
