[仕様トップ](../../index.md) > [output](../index.md) > LinuxOutputOptions ｜ [この型のコード例一覧へ](../../../examples/output/types/LinuxOutputOptions.md)

# LinuxOutputOptions

Linux 固有のオーディオ出力設定を保持する値型オプションです。非 Linux 環境を含む全 OS ターゲットで常時コンパイル可能です。

* **定義元：** `dotrs-audio-core::options::LinuxOutputOptions`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::LinuxOutputOptions`、`dotrs_audio_core::options::LinuxOutputOptions`
* **Feature 条件：** 常時有効（全 OS 共通コンパイル）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct LinuxOutputOptions { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
* **トレイト実装：** `Default`（`LinuxOutputOptions::new()` と等価）

### 既定値（全 2 フィールド非公開）

| フィールド名 | 型 | 既定値 |
| :--- | :--- | :--- |
| `backend` | [LinuxBackendPolicy](./LinuxBackendPolicy.md) | `LinuxBackendPolicy::PulseThenAlsa` |
| `drive_mode_override` | `Option<DriveMode>` | `None` |

---

## 公開メソッド・関連関数一覧

すべての公開メソッド・関連関数は `pub const fn` です。

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定値で構築 | [例](../../../examples/output/types/LinuxOutputOptions.md#new) |
| `with_backend` | `Self` | バックエンド選択方針を設定 | [例](../../../examples/output/types/LinuxOutputOptions.md#with_backend) |
| `with_drive_mode_override` | `Self` | 駆動モード上書きを設定 | [例](../../../examples/output/types/LinuxOutputOptions.md#with_drive_mode_override) |
| `clear_drive_mode_override` | `Self` | 駆動モード上書きを解除 | [例](../../../examples/output/types/LinuxOutputOptions.md#clear_drive_mode_override) |
| `backend` | `LinuxBackendPolicy` | バックエンド選択方針を取得 | [例](../../../examples/output/types/LinuxOutputOptions.md#backend) |
| `drive_mode_override` | `Option<DriveMode>` | 駆動モード上書きを取得 | [例](../../../examples/output/types/LinuxOutputOptions.md#drive_mode_override) |
| `effective_drive_mode` | `DriveMode` | 上書きを反映した実効駆動モードを取得 | [例](../../../examples/output/types/LinuxOutputOptions.md#effective_drive_mode) |

---

## 公開メソッド・関連関数詳細

### new

```rust
pub const fn new() -> Self
```

既定値（`PulseThenAlsa` / 駆動モード上書きなし）で構築します。

* コード例：[new の使用例](../../../examples/output/types/LinuxOutputOptions.md#new)

### with_backend

```rust
pub const fn with_backend(mut self, backend: LinuxBackendPolicy) -> Self
```

Linux バックエンド選択方針（[LinuxBackendPolicy](./LinuxBackendPolicy.md)）を設定します。

* コード例：[with_backend の使用例](../../../examples/output/types/LinuxOutputOptions.md#with_backend)

### with_drive_mode_override

```rust
pub const fn with_drive_mode_override(mut self, drive_mode: DriveMode) -> Self
```

Linux 向けの駆動モード（[DriveMode](./DriveMode.md)）上書きを設定します。

* コード例：[with_drive_mode_override の使用例](../../../examples/output/types/LinuxOutputOptions.md#with_drive_mode_override)

### clear_drive_mode_override

```rust
pub const fn clear_drive_mode_override(mut self) -> Self
```

駆動モード上書きを解除し、`None` に戻します。

* コード例：[clear_drive_mode_override の使用例](../../../examples/output/types/LinuxOutputOptions.md#clear_drive_mode_override)

### backend

```rust
pub const fn backend(&self) -> LinuxBackendPolicy
```

設定中の Linux バックエンド選択方針を返します。

* コード例：[backend の使用例](../../../examples/output/types/LinuxOutputOptions.md#backend)

### drive_mode_override

```rust
pub const fn drive_mode_override(&self) -> Option<DriveMode>
```

設定中の駆動モード上書きを返します。未設定時は `None` です。

* コード例：[drive_mode_override の使用例](../../../examples/output/types/LinuxOutputOptions.md#drive_mode_override)

### effective_drive_mode

```rust
pub const fn effective_drive_mode(&self, default_mode: DriveMode) -> DriveMode
```

上書き設定があればその値を、なければ `default_mode` を返します。

* コード例：[effective_drive_mode の使用例](../../../examples/output/types/LinuxOutputOptions.md#effective_drive_mode)

---

## 関連項目

* 親オプション：[AudioOutputOptions](../AudioOutputOptions.md)
* 関連列挙体：[LinuxBackendPolicy](./LinuxBackendPolicy.md)、[DriveMode](./DriveMode.md)
