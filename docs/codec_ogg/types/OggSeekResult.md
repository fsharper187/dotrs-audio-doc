[仕様トップ](../../index.md) > [codec_ogg](../index.md) > OggSeekResult ｜ [この型のコード例一覧へ](../../../examples/codec_ogg/types/OggSeekResult.md)

# OggSeekResult

`OggDemuxer::seek_to_granule` の着地位置および上位デコーダでのトリム計算用メタデータを格納する純粋データ型です。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::seek::OggSeekResult`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OggSeekResult {
    pub page_offset: u64,
    pub base_granule: u64,
    pub effective_target: u64,
    pub target_granule: u64,
}
```

## 公開フィールド（4 件）

| フィールド | 型 | 概要 |
| :--- | :--- | :--- |
| `page_offset` | `u64` | 着地基準ページの絶対バイト位置 |
| `base_granule` | `u64` | 着地基準ページの Granule Position（先頭復帰時は `0`） |
| `effective_target` | `u64` | プリロール適用後の目標位置（`target_granule.saturating_sub(preroll_granules)`） |
| `target_granule` | `u64` | 呼び出し元が要求した目標 Granule Position |

関連：[OggDemuxer](../OggDemuxer.md)（`seek_to_granule`）
