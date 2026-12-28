[仕様トップ](../../index.md) > [output](../index.md) > DeviceFallbackPolicy ｜ [この型のコード例一覧へ](../../../examples/output/types/DeviceFallbackPolicy.md)

# DeviceFallbackPolicy

デバイス不在時やストリーム切断時（および自動再接続上限到達時）のフォールバック方針を表す列挙体です。

* **定義元：** `dotrs-audio-core::options::DeviceFallbackPolicy`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::DeviceFallbackPolicy`、`dotrs_audio_core::options::DeviceFallbackPolicy`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [DeviceFallbackPolicy の使用例](../../../examples/output/types/DeviceFallbackPolicy.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum DeviceFallbackPolicy {
    ReturnError,
    FallbackToNull,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `ReturnError` | デバイス不在時はエラーを返し、稼働中切断時は `StreamState::Disconnected` へ遷移します（[AudioOutputOptions](../AudioOutputOptions.md) の既定値）。 |
| `FallbackToNull` | 非構成系エラーによるデバイス不在・切断時に Null シンクへ退避し、無音計測モードで稼働を継続します。ただし `UnsupportedFormat`・`InvalidConfig`・`QuotaExceeded`・`DeviceInUse`・`ExclusiveModeUnavailable` は `create` 時にエラーのまま返します。 |

---

## 関連項目

* 出力オプション：[AudioOutputOptions](../AudioOutputOptions.md)
* 出力ストリーム：[AudioOutputStream](../AudioOutputStream.md)
* 再接続ポリシー：[ReconnectPolicy](../../device/ReconnectPolicy.md)
