[仕様トップ](../../index.md) > [codec_alac](../index.md) > BmffBoxTypes ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/BmffBoxTypes.md)

# `BmffBoxTypes`

ISO/IEC 14496-12（ISO BMFF / M4A）ボックスヘッダおよびサンプルテーブル（`elst` / `stsc` / `stts`）のエントリを表す純粋データ構造体 4 件のリファレンスです。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

- **収録公開シンボル数**: **4 件**（`BmffBoxHeader`, `ElstEntry`, `StscEntry`, `SttsEntry`）
- **定義元**: `crates/dotrs-audio-codec/src/m4a/boxes.rs`

## 1. `BmffBoxHeader`

[`read_box_header`](../M4aHelpers.md#read_box_header) が返す Box ヘッダ解析結果です。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct BmffBoxHeader {
    pub box_type: [u8; 4],
    pub start: u64,
    pub payload_start: u64,
    pub end: u64,
}
```

## 2. `ElstEntry`

`elst`（Edit List Box）の 1 エントリを表します。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct ElstEntry {
    pub segment_duration: u64,
    pub media_time: i64,
}
```

## 3. `StscEntry`

`stsc`（Sample To Chunk Box）の 1 エントリを表します。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct StscEntry {
    pub first_chunk: u32,
    pub samples_per_chunk: u32,
    pub sample_description_index: u32,
}
```

## 4. `SttsEntry`

`stts`（Decoding Time To Sample Box）の 1 エントリを表します。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct SttsEntry {
    pub sample_count: u32,
    pub sample_delta: u32,
}
```

## 関連リンク

- [M4aDecoder](../M4aDecoder.md)
- [M4aHelpers](../M4aHelpers.md)
- [M4aTrackTypes](./M4aTrackTypes.md)
- [コード例（basic_usage）](../../../examples/codec_alac/types/BmffBoxTypes.md#basic_usage)
