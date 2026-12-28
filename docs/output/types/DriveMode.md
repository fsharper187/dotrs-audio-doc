[仕様トップ](../../index.md) > [output](../index.md) > DriveMode ｜ [この型のコード例一覧へ](../../../examples/output/types/DriveMode.md)

# DriveMode

オーディオ出力バックエンドの駆動方式を表す列挙体です。

* **定義元：** `dotrs-audio-core::options::DriveMode`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::DriveMode`、`dotrs_audio_core::options::DriveMode`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [DriveMode の使用例](../../../examples/output/types/DriveMode.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum DriveMode {
    EventAsync,
    Polling,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `EventAsync` | イベント駆動による非同期待機でバッファ補充を行います（[AudioOutputOptions](../AudioOutputOptions.md) の既定値）。 |
| `Polling` | ポーリングベースでバッファ空き容量を確認して補充します。 |

---

## 関連項目

* 出力オプション：[AudioOutputOptions](../AudioOutputOptions.md)
* OS 固有オプション：[WindowsOutputOptions](./WindowsOutputOptions.md)、[LinuxOutputOptions](./LinuxOutputOptions.md)
