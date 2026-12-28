[仕様トップ](../../index.md) > [output](../index.md) > WindowsOutputOptions ｜ [この型のコード例一覧へ](../../../examples/output/types/WindowsOutputOptions.md)

# WindowsOutputOptions

Windows 固有のオーディオ出力設定を保持する値型オプションです。非 Windows 環境を含む全 OS ターゲットで常時コンパイル可能です。

* **定義元：** `dotrs-audio-core::options::WindowsOutputOptions`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::WindowsOutputOptions`、`dotrs_audio_core::options::WindowsOutputOptions`
* **Feature 条件：** 常時有効（全 OS 共通コンパイル）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct WindowsOutputOptions { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
* **トレイト実装：** `Default`（`WindowsOutputOptions::new()` と等価）

### 既定値（全 5 フィールド非公開）

| フィールド名 | 型 | 既定値 |
| :--- | :--- | :--- |
| `backend` | [WindowsBackend](./WindowsBackend.md) | `WindowsBackend::Wasapi` |
| `share_mode` | [ShareMode](./ShareMode.md) | `ShareMode::Shared` |
| `drive_mode_override` | `Option<DriveMode>` | `None` |
| `exclusive_period_micros` | `Option<u32>` | `None` |
| `exclusive_fallback_to_shared` | `bool` | `false` |

---

## 公開メソッド・関連関数一覧

すべての公開メソッド・関連関数は `pub const fn` です。

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定値で構築 | [例](../../../examples/output/types/WindowsOutputOptions.md#new) |
| `with_backend` | `Self` | バックエンドを設定 | [例](../../../examples/output/types/WindowsOutputOptions.md#with_backend) |
| `with_share_mode` | `Self` | 共有・排他モードを設定 | [例](../../../examples/output/types/WindowsOutputOptions.md#with_share_mode) |
| `with_drive_mode_override` | `Self` | 駆動モード上書きを設定 | [例](../../../examples/output/types/WindowsOutputOptions.md#with_drive_mode_override) |
| `clear_drive_mode_override` | `Self` | 駆動モード上書きを解除 | [例](../../../examples/output/types/WindowsOutputOptions.md#clear_drive_mode_override) |
| `with_exclusive_period_micros` | `Self` | 排他モード目標バッファ周期（マイクロ秒）を設定 | [例](../../../examples/output/types/WindowsOutputOptions.md#with_exclusive_period_micros) |
| `clear_exclusive_period_micros` | `Self` | 排他モード目標バッファ周期を解除 | [例](../../../examples/output/types/WindowsOutputOptions.md#clear_exclusive_period_micros) |
| `with_exclusive_fallback_to_shared` | `Self` | 排他失敗時の共有モード自動退避を設定 | [例](../../../examples/output/types/WindowsOutputOptions.md#with_exclusive_fallback_to_shared) |
| `backend` | `WindowsBackend` | バックエンドを取得 | [例](../../../examples/output/types/WindowsOutputOptions.md#backend) |
| `share_mode` | `ShareMode` | 共有・排他モードを取得 | [例](../../../examples/output/types/WindowsOutputOptions.md#share_mode) |
| `drive_mode_override` | `Option<DriveMode>` | 駆動モード上書きを取得 | [例](../../../examples/output/types/WindowsOutputOptions.md#drive_mode_override) |
| `exclusive_period_micros` | `Option<u32>` | 排他モード目標周期（マイクロ秒）を取得 | [例](../../../examples/output/types/WindowsOutputOptions.md#exclusive_period_micros) |
| `exclusive_fallback_to_shared` | `bool` | 排他失敗時の共有モード自動退避設定を取得 | [例](../../../examples/output/types/WindowsOutputOptions.md#exclusive_fallback_to_shared) |
| `effective_drive_mode` | `DriveMode` | 上書きを反映した実効駆動モードを取得 | [例](../../../examples/output/types/WindowsOutputOptions.md#effective_drive_mode) |

---

## 公開メソッド・関連関数詳細

### new

```rust
pub const fn new() -> Self
```

既定値（`Wasapi` / `Shared` / 駆動モード上書きなし / 排他周期指定なし / 排他自動退避無効）で構築します。

* コード例：[new の使用例](../../../examples/output/types/WindowsOutputOptions.md#new)

### with_backend

```rust
pub const fn with_backend(mut self, backend: WindowsBackend) -> Self
```

Windows オーディオバックエンド（[WindowsBackend](./WindowsBackend.md)）を設定します。

* コード例：[with_backend の使用例](../../../examples/output/types/WindowsOutputOptions.md#with_backend)

### with_share_mode

```rust
pub const fn with_share_mode(mut self, share_mode: ShareMode) -> Self
```

共有・排他モード（[ShareMode](./ShareMode.md)）を設定します。

* コード例：[with_share_mode の使用例](../../../examples/output/types/WindowsOutputOptions.md#with_share_mode)

### with_drive_mode_override

```rust
pub const fn with_drive_mode_override(mut self, drive_mode: DriveMode) -> Self
```

Windows 向けの駆動モード（[DriveMode](./DriveMode.md)）上書きを設定します。

* コード例：[with_drive_mode_override の使用例](../../../examples/output/types/WindowsOutputOptions.md#with_drive_mode_override)

### clear_drive_mode_override

```rust
pub const fn clear_drive_mode_override(mut self) -> Self
```

駆動モード上書きを解除し、`None` に戻します。

* コード例：[clear_drive_mode_override の使用例](../../../examples/output/types/WindowsOutputOptions.md#clear_drive_mode_override)

### with_exclusive_period_micros

```rust
pub const fn with_exclusive_period_micros(mut self, micros: u32) -> Self
```

排他モード時の目標バッファ周期（マイクロ秒）を設定します。

* コード例：[with_exclusive_period_micros の使用例](../../../examples/output/types/WindowsOutputOptions.md#with_exclusive_period_micros)

### clear_exclusive_period_micros

```rust
pub const fn clear_exclusive_period_micros(mut self) -> Self
```

排他モード時の目標バッファ周期指定を解除し、`None` に戻します。

* コード例：[clear_exclusive_period_micros の使用例](../../../examples/output/types/WindowsOutputOptions.md#clear_exclusive_period_micros)

### with_exclusive_fallback_to_shared

```rust
pub const fn with_exclusive_fallback_to_shared(mut self, allow: bool) -> Self
```

排他モード初期化失敗時に共有モードへ自動退避するかどうかを設定します。

* コード例：[with_exclusive_fallback_to_shared の使用例](../../../examples/output/types/WindowsOutputOptions.md#with_exclusive_fallback_to_shared)

### backend

```rust
pub const fn backend(&self) -> WindowsBackend
```

設定中の Windows バックエンドを返します。

* コード例：[backend の使用例](../../../examples/output/types/WindowsOutputOptions.md#backend)

### share_mode

```rust
pub const fn share_mode(&self) -> ShareMode
```

設定中の共有・排他モードを返します。

* コード例：[share_mode の使用例](../../../examples/output/types/WindowsOutputOptions.md#share_mode)

### drive_mode_override

```rust
pub const fn drive_mode_override(&self) -> Option<DriveMode>
```

設定中の駆動モード上書きを返します。未設定時は `None` です。

* コード例：[drive_mode_override の使用例](../../../examples/output/types/WindowsOutputOptions.md#drive_mode_override)

### exclusive_period_micros

```rust
pub const fn exclusive_period_micros(&self) -> Option<u32>
```

排他モード時の目標バッファ周期（マイクロ秒）を返します。未設定時は `None` です。

* コード例：[exclusive_period_micros の使用例](../../../examples/output/types/WindowsOutputOptions.md#exclusive_period_micros)

### exclusive_fallback_to_shared

```rust
pub const fn exclusive_fallback_to_shared(&self) -> bool
```

排他モード失敗時の共有モード自動退避フラグを返します。

* コード例：[exclusive_fallback_to_shared の使用例](../../../examples/output/types/WindowsOutputOptions.md#exclusive_fallback_to_shared)

### effective_drive_mode

```rust
pub const fn effective_drive_mode(&self, default_mode: DriveMode) -> DriveMode
```

上書き設定があればその値を、なければ `default_mode` を返します。

* コード例：[effective_drive_mode の使用例](../../../examples/output/types/WindowsOutputOptions.md#effective_drive_mode)

---

## 関連項目

* 親オプション：[AudioOutputOptions](../AudioOutputOptions.md)
* 関連列挙体：[WindowsBackend](./WindowsBackend.md)、[ShareMode](./ShareMode.md)、[DriveMode](./DriveMode.md)
