[サンプル集トップ](../index.md) > device ｜ [仕様リファレンスへ戻る](../../docs/device/index.md)

# `device` ドメイン コード例一覧

`device` ドメインの列挙関数・メタ情報・セレクタ・自動再接続ポリシー・仮想ホットプラグバスのコード例を収録しています。すべてのコード例は Panic-Free・添字ゼロ・OS 条件分岐ゼロ・外部クレート依存ゼロで記述されています。

## 主役ページ一覧

| 型 / ページ | 主な内容 | 仕様 |
| :--- | :--- | :--- |
| [`DeviceEnumeration`](./DeviceEnumeration.md) | 再生・録音デバイス列挙および既定デバイス取得 全 7 関数例 | [仕様](../../docs/device/DeviceEnumeration.md) |
| [`AudioDeviceInfo`](./AudioDeviceInfo.md) | デバイスメタ情報の構築・推奨形式・排他フラグ操作 全 16 メソッド例 | [仕様](../../docs/device/AudioDeviceInfo.md) |
| [`DeviceSelector`](./DeviceSelector.md) | 既定／ID 完全一致／表示名部分一致セレクタ 全 7 メソッド例 | [仕様](../../docs/device/DeviceSelector.md) |
| [`ReconnectPolicy`](./ReconnectPolicy.md) | 自動再接続ポリシーとプリセット 全 13 メソッド例 | [仕様](../../docs/device/ReconnectPolicy.md) |
| [`VirtualDeviceBus`](./VirtualDeviceBus.md) | 仮想ホットプラグ・再生捕捉・録音注入 全 19 メソッド例 | [仕様](../../docs/device/VirtualDeviceBus.md) |

## 補助型ページ一覧（`types/`）

- [`AudioDeviceId`](./types/AudioDeviceId.md) — 検証済みデバイス識別子 全 3 メソッド例
- [`DeviceDirection`](./types/DeviceDirection.md) — `Output` / `Capture` 全バリアント例
- [`ReconnectMode`](./types/ReconnectMode.md) — `Disabled` / `SameDevice` / `SameDeviceThenDefault` / `SystemDefaultOnly` 全バリアント例

## ライセンス

`dotrs-audio` および本コード例集は **`MITNC-1.0 OR Commercial`** のデュアルライセンスの下で提供されます。
