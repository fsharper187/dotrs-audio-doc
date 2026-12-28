[サンプル集トップ](../index.md) > codec_aiff_au ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/index.md)

# codec_aiff_au コード例一覧

Apple AIFF / AIFF-C および Sun Microsystems / NeXT `.au` / `.snd` のストリーミング／一括エンコード・デコード、IEEE 754 80-bit 拡張精度浮動小数変換、および補助型の `#![no_std]` 動作コード例集です。

- **対象リポジトリ**: `dotrs-audio`（v0.1.12、`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`）
- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## 主役コード例ページ

| ページ | 主な内容 |
| :--- | :--- |
| [`AiffDecoder`](./AiffDecoder.md) | AIFF / AIFF-C ストリーミング復号・メタ情報取得・シーク |
| [`AiffEncoder`](./AiffEncoder.md) | AIFF / AIFF-C 定数参照・ストリーミング符号化・無音挿入・確定 |
| [`AiffHelpers`](./AiffHelpers.md) | 一括バイト列生成・ファイル書き出し・`AudioError` ブリッジ |
| [`Ieee80Conversion`](./Ieee80Conversion.md) | 80-bit IEEE 754 BE 10 バイトと `f64` / `u32` の相互変換 |
| [`AuDecoder`](./AuDecoder.md) | `.au` / `.snd` 定数参照・アノテーション読み取り・復号・シーク |
| [`AuEncoderAndHelpers`](./AuEncoderAndHelpers.md) | `.au` / `.snd` エンコード・一括バイト列生成・ファイル書き出し |

## 補助型コード例ページ（`types/`）

- [`AiffEncodeOptions`](./types/AiffEncodeOptions.md)
- [`AiffContainerMode`](./types/AiffContainerMode.md)
- [`AiffSampleEncoding`](./types/AiffSampleEncoding.md)
- [`AuEncodeOptions`](./types/AuEncodeOptions.md)
- [`AuSampleEncoding`](./types/AuSampleEncoding.md)
