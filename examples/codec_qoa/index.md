[サンプル集トップ](../index.md) > codec_qoa ｜ [仕様リファレンスへ戻る](../../docs/codec_qoa/index.md)

# codec_qoa コード例一覧

QOA（Quite OK Audio Format v1.1）非可逆圧縮オーディオ形式のストリーミング／一括デコード・エンコード、低水準プリミティブ・定数・テーブル、および補助型の `#![no_std]` 動作コード例集です。

- **対象リポジトリ**: `dotrs-audio`（v0.1.12、`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`）
- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## 主役コード例ページ

| ページ | 主な内容 |
| :--- | :--- |
| [`QoaDecoder`](./QoaDecoder.md) | QOA ストリーミング復号・ヘッダモード確認・フレーム精度シーク |
| [`QoaEncoder`](./QoaEncoder.md) | QOA ストリーミング符号化・無音出力・確定 |
| [`QoaHelpers`](./QoaHelpers.md) | 一括デコード・一括エンコード・ファイル書き出し・`AudioError` ブリッジ |
| [`QoaPrimitives`](./QoaPrimitives.md) | フレーム長計算・スライス梱包／展開・量子化・定数・テーブル参照 |

## 補助型コード例ページ（`types/`）

- [`QoaEncodeOptions`](./types/QoaEncodeOptions.md)
- [`QoaHeaderAndLms`](./types/QoaHeaderAndLms.md)
