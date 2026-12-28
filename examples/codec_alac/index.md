[サンプル集トップ](../index.md) > codec_alac ｜ [仕様リファレンスへ戻る](../../docs/codec_alac/index.md)

# `codec_alac` コード例辞典

ALAC パケットエンコード・デコード、ビットストリーム / DSP 補助関数、Apple Core Audio Format（`.caf`）、および ISO BMFF / M4A（`.m4a`）の Panic-Free ＆ 添字ゼロ実践コード例集です。

- **ライセンス**: `MITNC-1.0 OR Commercial`（デュアルライセンス）
- **対象 Feature**: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`（ファイル I/O 関数はさらに `feature = "fs"`）

## 主役コード例一覧

| ページ | 区分 | 収録内容 | 仕様 |
| :--- | :--- | :--- | :--- |
| [AlacPacketDecoder](./AlacPacketDecoder.md) | ALAC パケット | パケットデコーダ構築・チャンネル順設定・右詰め `i32` 復号 | [仕様](../../docs/codec_alac/AlacPacketDecoder.md) |
| [AlacPacketEncoder](./AlacPacketEncoder.md) | ALAC パケット | エンコーダ構築・設定参照・単一パケット可逆符号化 | [仕様](../../docs/codec_alac/AlacPacketEncoder.md) |
| [AlacBitAndDsp](./AlacBitAndDsp.md) | ALAC 基盤 | `AlacBitReader` / `AlacBitWriter`・設定検証・ステレオ相関・Shifted LSB | [仕様](../../docs/codec_alac/AlacBitAndDsp.md) |
| [CafDecoder](./CafDecoder.md) | CAF コンテナ | CAF ストリーミング復号・`info` / `chan` 取得・シーク・リセット | [仕様](../../docs/codec_alac/CafDecoder.md) |
| [CafEncoder](./CafEncoder.md) | CAF コンテナ | CAF ストリーミング符号化・無音出力・`finalize` 確定処理 | [仕様](../../docs/codec_alac/CafEncoder.md) |
| [CafHelpers](./CafHelpers.md) | CAF ヘルパ | 7-bit BE varint・`pakt` / コンテナ解析・一括変換・ファイル I/O・ブリッジ | [仕様](../../docs/codec_alac/CafHelpers.md) |
| [M4aDecoder](./M4aDecoder.md) | M4A コンテナ | 音声トラック選択・`elst` 補正シーク・ストリーミング復号 | [仕様](../../docs/codec_alac/M4aDecoder.md) |
| [M4aEncoder](./M4aEncoder.md) | M4A コンテナ | M4A ストリーミング符号化・生 `i32` 書込み・`finalize` | [仕様](../../docs/codec_alac/M4aEncoder.md) |
| [M4aHelpers](./M4aHelpers.md) | M4A ヘルパ | Box 解析・トラックプローブ・一括変換・ファイル I/O・ブリッジ | [仕様](../../docs/codec_alac/M4aHelpers.md) |

> [!NOTE]
> 補助型（`types/` 配下 8 ページ）のコード例は、各主役ページまたは下記仕様リンク先の「コード例」リンクから遷移できます。
