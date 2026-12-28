[仕様トップ](../../index.md) > [codec_ogg](../index.md) > OggPacket ｜ [この型のコード例一覧へ](../../../examples/codec_ogg/types/OggPacket.md)

# OggPacket

Ogg ページ列から 255 レーシング規則に従って再構成された論理パケットです。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::demuxer::OggPacket`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 型定義・トレイト実装

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct OggPacket {
    pub data: Vec<u8>,
    pub stream_serial: u32,
    pub page_sequence: u32,
    pub granule_position: i64,
    pub is_bos: bool,
    pub is_eos: bool,
}
```

## 公開フィールド（6 件）

| フィールド | 型 | 概要 |
| :--- | :--- | :--- |
| `data` | `Vec<u8>` | 再構成済みパケットペイロード（`alloc::vec::Vec<u8>`） |
| `stream_serial` | `u32` | パケットが完了したページの論理シリアル番号 |
| `page_sequence` | `u32` | パケットが完了したページの連番 |
| `granule_position` | `i64` | ページ内最終完了パケットに付与される Granule Position（それ以外は `OGG_GRANULE_UNKNOWN = -1`） |
| `is_bos` | `bool` | BOS ページ内の先頭パケットかどうか |
| `is_eos` | `bool` | EOS ページ内の最終パケットかどうか |

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `has_known_granule` | `bool` | 有効な `granule_position`（`>= 0`）を持つか（`const fn`） | [例](../../../examples/codec_ogg/types/OggPacket.md#has_known_granule) |
| `granule_position_raw` | `u64` | 生の 64-bit 符号なし整数表現を取得（`const fn`） | [例](../../../examples/codec_ogg/types/OggPacket.md#granule_position_raw) |

## メソッド詳細

### has_known_granule

[コード例を見る](../../../examples/codec_ogg/types/OggPacket.md#has_known_granule)

```rust
pub const fn has_known_granule(&self) -> bool
```

`self.granule_position >= 0` の場合に `true` を返します。

### granule_position_raw

[コード例を見る](../../../examples/codec_ogg/types/OggPacket.md#granule_position_raw)

```rust
pub const fn granule_position_raw(&self) -> u64
```

`self.granule_position as u64` として生の 64-bit 符号なし整数表現を返します。

関連：[OggDemuxer](../OggDemuxer.md)、[OggProbeAndHelpers](../OggProbeAndHelpers.md)、[OggConstants](../OggConstants.md)
