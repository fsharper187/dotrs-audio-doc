[サンプル集トップ](../index.md) > codec_ogg ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/index.md)

# `codec_ogg` コード例一覧

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。ライセンスは `MITNC-1.0 OR Commercial`（デュアルライセンス）です。

## 主役コード例ページ

| ページ | 内容 | 仕様リファレンス |
| :--- | :--- | :--- |
| [OggDemuxer](./OggDemuxer.md) | 構築・BOS 確定オープン・パケット逐次抽出・終端 Granule 探索・二分探索シーク | [仕様](../../docs/codec_ogg/OggDemuxer.md) |
| [OggMuxer](./OggMuxer.md) | BOS/EOS/ヘッダ/データパケット出力・ページフラッシュ・連鎖ストリーム生成 | [仕様](../../docs/codec_ogg/OggMuxer.md) |
| [OggSyncReader](./OggSyncReader.md) | 再同期ページ読み取り・オフセット管理・`sync_next_page` 探索 | [仕様](../../docs/codec_ogg/OggSyncReader.md) |
| [OggProbeAndHelpers](./OggProbeAndHelpers.md) | プローブ・デマルチプレクス・マルチプレクス・BOS 識別・`AudioQuota` ブリッジ関数 16 件 | [仕様](../../docs/codec_ogg/OggProbeAndHelpers.md) |
| [OggCrc32](./OggCrc32.md) | RFC 3533 直接 MSB-first CRC-32 定数・計算関数 6 件 | [仕様](../../docs/codec_ogg/OggCrc32.md) |
| [OggConstants](./OggConstants.md) | Ogg ページ構造・既定シリアル番号・上限値定数 10 件 | [仕様](../../docs/codec_ogg/OggConstants.md) |

> [!NOTE]
> 補助型のコード例ページ（[OggBosInfo](./types/OggBosInfo.md)、[OggPacket](./types/OggPacket.md)、[OggPage](./types/OggPage.md)、[OggDemuxOptions](./types/OggDemuxOptions.md)、[OggMuxOptions](./types/OggMuxOptions.md)、[OggSeekResult](./types/OggSeekResult.md)）は `examples/codec_ogg/types/` 配下に配置しています。
