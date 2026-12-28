[仕様トップ](../../index.md) > [output](../index.md) > OutputTarget ｜ [この型のコード例一覧へ](../../../examples/output/types/OutputTarget.md)

# OutputTarget

出力ストリームの送出先ターゲット種別を表す列挙体です。

* **定義元：** `dotrs-audio-core::options::OutputTarget`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::OutputTarget`、`dotrs_audio_core::options::OutputTarget`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [OutputTarget の使用例](../../../examples/output/types/OutputTarget.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum OutputTarget {
    Hardware,
    Memory,
    Null,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Hardware` | 実機のネイティブオーディオ出力デバイスへ送出します（[AudioOutputOptions](../AudioOutputOptions.md) の既定値）。 |
| `Memory` | サンプル列をメモリ内の捕捉バッファへ保持します。ヘッドレス検証や波形確認向けです。 |
| `Null` | サンプルを破棄しつつレンダリング済みフレーム数だけを計測します。 |

---

## 関連項目

* 出力オプション：[AudioOutputOptions](../AudioOutputOptions.md)
* 出力ストリーム：[AudioOutputStream](../AudioOutputStream.md)
* 稼働中バックエンド：[ActiveBackend](./ActiveBackend.md)
