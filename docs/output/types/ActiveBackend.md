[仕様トップ](../../index.md) > [output](../index.md) > ActiveBackend ｜ [この型のコード例一覧へ](../../../examples/output/types/ActiveBackend.md)

# ActiveBackend

現在実際に選択・稼働しているオーディオ出力バックエンド種別を表す列挙体です。

* **定義元：** `dotrs-audio-core::options::ActiveBackend`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::ActiveBackend`、`dotrs_audio_core::options::ActiveBackend`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [ActiveBackend の使用例](../../../examples/output/types/ActiveBackend.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum ActiveBackend {
    Null,
    Memory,
    Wasapi,
    PulseSocket,
    AlsaLib,
    AlsaIoctl,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Null` | サンプルを破棄しつつフレーム数を計測する Null バックエンドです（Null フォールバック退避中を含みます）。 |
| `Memory` | メモリ捕捉バッファへ書き込むヘッドレス検証用バックエンドです（仮想デバイスバス使用時もこれに該当します）。 |
| `Wasapi` | Windows WASAPI ネイティブバックエンドです。 |
| `PulseSocket` | Linux PulseAudio UNIX ソケットバックエンドです。 |
| `AlsaLib` | Linux ALSA ライブラリ経由バックエンドです。 |
| `AlsaIoctl` | Linux ALSA ioctl 直接制御バックエンドです。 |

---

## 関連項目

* 出力ストリーム：[AudioOutputStream::active_backend](../AudioOutputStream.md#active_backend)
* 実装判定関数：[BackendCapabilities](../BackendCapabilities.md)
* 出力ターゲット：[OutputTarget](./OutputTarget.md)
