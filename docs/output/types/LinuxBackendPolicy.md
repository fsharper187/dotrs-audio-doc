[仕様トップ](../../index.md) > [output](../index.md) > LinuxBackendPolicy ｜ [この型のコード例一覧へ](../../../examples/output/types/LinuxBackendPolicy.md)

# LinuxBackendPolicy

Linux 向けオーディオ出力バックエンドの選択優先方針を表す列挙体です。非 Linux 環境を含む全 OS ターゲットで常時コンパイル可能です。

* **定義元：** `dotrs-audio-core::options::LinuxBackendPolicy`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::LinuxBackendPolicy`、`dotrs_audio_core::options::LinuxBackendPolicy`
* **Feature 条件：** 常時有効（全 OS 共通コンパイル）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）
* **コード例：** [LinuxBackendPolicy の使用例](../../../examples/output/types/LinuxBackendPolicy.md#basic_usage)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum LinuxBackendPolicy {
    PulseThenAlsa,
    AlsaThenPulse,
    PulseSocketOnly,
    AlsaOnly,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `PulseThenAlsa` | PulseAudio UNIX ソケットを優先し、利用不可なら ALSA を試みます（[LinuxOutputOptions](./LinuxOutputOptions.md) の既定値）。 |
| `AlsaThenPulse` | ALSA を優先し、利用不可なら PulseAudio UNIX ソケットを試みます。 |
| `PulseSocketOnly` | PulseAudio UNIX ソケットのみを使用します。 |
| `AlsaOnly` | ALSA（`AlsaLib` / `AlsaIoctl`）のみを使用します。 |

---

## 関連項目

* Linux 固有オプション：[LinuxOutputOptions](./LinuxOutputOptions.md)
* 実装判定関数：[BackendCapabilities](../BackendCapabilities.md)
* 稼働中バックエンド：[ActiveBackend](./ActiveBackend.md)
