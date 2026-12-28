[仕様トップ](../index.md) > device ｜ [このドメインのコード例一覧へ](../../examples/device/index.md)

# `device` ドメイン

`device` ドメインは、オーディオ入出力デバイスの列挙・メタ情報・明示選択・自動再接続ポリシー・仮想ホットプラグ検証バスを提供する API 群です。本ドメインの全 14 公開シンボルは既定 Feature 非依存（`default-features = false` で常時利用可能）であり、`#![no_std]`・`#![forbid(unsafe_code)]`・外部クレート依存ゼロで動作します。

> [!NOTE]
> **補助型ページ（`types/`）**
> 以下の一覧表は主役ページ（5 件）のみを掲載しています。識別子や列挙型などの補助型ページ（3 件）は次のリンクから参照できます。
> - [`AudioDeviceId`](./types/AudioDeviceId.md) — クォータ・制御文字検証済みのオーディオデバイス識別子
> - [`DeviceDirection`](./types/DeviceDirection.md) — 入出力方向列挙型（`Output` / `Capture`）
> - [`ReconnectMode`](./types/ReconnectMode.md) — ストリーム切断検知時の自動再接続モード

## 主役ページ一覧

| 型 / ページ | 概要 | コード例 |
| :--- | :--- | :--- |
| [`DeviceEnumeration`](./DeviceEnumeration.md) | 再生・録音デバイスの列挙と既定デバイス取得を行う自由関数 7 件 | [例](../../examples/device/DeviceEnumeration.md) |
| [`AudioDeviceInfo`](./AudioDeviceInfo.md) | 列挙されたオーディオデバイスのメタ情報（ID・表示名・方向・バックエンド・推奨形式・排他可否） | [例](../../examples/device/AudioDeviceInfo.md) |
| [`DeviceSelector`](./DeviceSelector.md) | ストリーム作成時の明示デバイス選択条件（既定／ID 完全一致／表示名・ID 部分一致） | [例](../../examples/device/DeviceSelector.md) |
| [`ReconnectPolicy`](./ReconnectPolicy.md) | ストリーム切断検知時の自動再接続ポリシーとプリセット群 | [例](../../examples/device/ReconnectPolicy.md) |
| [`VirtualDeviceBus`](./VirtualDeviceBus.md) | 3 環境共通のヘッドレス検証用スレッド安全仮想ホットプラグ・デバイスバス | [例](../../examples/device/VirtualDeviceBus.md) |

## 設計の要点

- **安全なデバイス不在処理**: デバイス列挙関数群は接続デバイスが 0 台でもエラーとせず `Ok(Vec::new())` または `Ok(None)` を返します。
- **クロスプラットフォーム同一性**: 実ハードウェアだけでなく、`VirtualDeviceBus` に登録した仮想再生・録音デバイスを再生ストリーム・録音ストリーム双方へ同じオプション API で接続し、抜去・再接続・フォーマット変化を決定論的に検証できます。
- **世代エポックによる切断検知**: `VirtualDeviceBus` は抜去のたびに `plug_epoch` をインクリメントするため、同一 ID で再接続された後でも旧セッションは確実に `StreamDisconnected` として識別されます。

## ライセンス

`dotrs-audio` および本ドキュメントは **`MITNC-1.0 OR Commercial`** のデュアルライセンスの下で提供されます。

## 関連ドメイン

- [`capture`](../capture/index.md) — 録音ストリーム・録音オプション・録音安全弁群
- [`output`](../output/index.md) — 再生ストリーム・再生オプション・バックエンド能力確認
- [`core`](../core/index.md) — `AudioQuota`・`AudioError`・フォーマット基盤
