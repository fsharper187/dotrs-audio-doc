[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacFrameHeader ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacFrameHeader.md)

# FlacFrameHeader

RFC 9639 §9.1 のフレームヘッダを表す `FlacFrameHeader` と、シーク探索高速化のための学習済み索引エントリ `FlacFrameIndexEntry`（計 2 型）です。

* **所属クレート：** `dotrs_audio_codec`
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> 両型ともメソッドを持たない純粋データ型のため、コード例は [basic_usage](../../../examples/codec_flac/types/FlacFrameHeader.md#basic_usage) にまとめて掲載しています。

---

## `FlacFrameHeader`

* **定義：** `dotrs_audio_codec::flac::frame::FlacFrameHeader`（再エクスポート：`dotrs_audio_codec::FlacFrameHeader`）
* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct FlacFrameHeader {
    pub variable_block_size: bool,
    pub block_size: u32,
    pub sample_rate: u32,
    pub channel_assignment: FlacChannelAssignment,
    pub bits_per_sample: u8,
    pub start_sample: u64,
    pub crc8: u8,
}
```

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `variable_block_size` | `bool` | 可変ブロックサイズ戦略の場合 `true` |
| `block_size` | `u32` | このフレームのサンプルフレーム数 |
| `sample_rate` | `u32` | サンプルレート（Hz） |
| `channel_assignment` | [FlacChannelAssignment](./FlacStereoMode.md) | チャンネル割当方式 |
| `bits_per_sample` | `u8` | 量子化ビット深度 |
| `start_sample` | `u64` | ストリーム先頭からの開始サンプル番号 |
| `crc8` | `u8` | フレームヘッダ末尾の CRC-8 値 |

---

## `FlacFrameIndexEntry`

* **定義：** `dotrs_audio_codec::flac::decoder::FlacFrameIndexEntry`（再エクスポート：`dotrs_audio_codec::FlacFrameIndexEntry`）
* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct FlacFrameIndexEntry {
    pub sample_number: u64,
    pub byte_offset: u64,
}
```

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `sample_number` | `u64` | 対象フレームの開始サンプル番号 |
| `byte_offset` | `u64` | ストリーム先頭からの絶対バイトオフセット |
