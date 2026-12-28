[仕様トップ](../../index.md) > [output](../index.md) > WindowsBackend ｜ [この型のコード例一覧へ](../../../examples/output/types/WindowsBackend.md)

# WindowsBackend

Windows 向けオーディオ出力バックエンドの種別を表す列挙体です。非 Windows 環境を含む全 OS ターゲットで常時コンパイル可能です。

* **定義元：** `dotrs-audio-core::options::WindowsBackend`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::WindowsBackend`、`dotrs_audio_core::options::WindowsBackend`
* **Feature 条件：** 常時有効（全 OS 共通コンパイル）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [WindowsBackend の使用例](../../../examples/output/types/WindowsBackend.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum WindowsBackend {
    Wasapi,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Wasapi` | Windows WASAPI 出力バックエンドを使用します（[WindowsOutputOptions](./WindowsOutputOptions.md) の既定値）。 |

---

## 関連項目

* Windows 固有オプション：[WindowsOutputOptions](./WindowsOutputOptions.md)
* 実装判定関数：[BackendCapabilities](../BackendCapabilities.md)
* 稼働中バックエンド：[ActiveBackend](./ActiveBackend.md)
