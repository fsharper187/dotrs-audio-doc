[仕様トップ](../../index.md) > [output](../index.md) > ShareMode ｜ [この型のコード例一覧へ](../../../examples/output/types/ShareMode.md)

# ShareMode

オーディオデバイスの共有・排他モードを表す列挙体です。

* **定義元：** `dotrs-audio-core::options::ShareMode`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::ShareMode`、`dotrs_audio_core::options::ShareMode`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [ShareMode の使用例](../../../examples/output/types/ShareMode.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum ShareMode {
    Shared,
    Exclusive,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Shared` | OS ミキサーを介して他アプリケーションとデバイスを共有します（[WindowsOutputOptions](./WindowsOutputOptions.md) の既定値）。 |
| `Exclusive` | デバイスを排他的に占有して低遅延出力を試みます。失敗時は `with_exclusive_fallback_to_shared(true)` の設定により `Shared` へ自動退避できます。 |

---

## 関連項目

* Windows 固有オプション：[WindowsOutputOptions](./WindowsOutputOptions.md)
* 出力ストリーム：[AudioOutputStream::effective_share_mode](../AudioOutputStream.md#effective_share_mode)
