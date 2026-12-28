[仕様トップ](../../index.md) > [codec_alac](../index.md) > CafContainerTypes ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/CafContainerTypes.md)

# `CafContainerTypes`

Apple Core Audio Format（`.caf`）コンテナ解析関数（[`parse_caf_pakt`](../CafHelpers.md#parse_caf_pakt) / [`parse_caf_container`](../CafHelpers.md#parse_caf_container)）が返す純粋データ構造体 3 件のリファレンスです。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

- **収録公開シンボル数**: **3 件**（`CafAudioDescription`, `CafPacketTable`, `ParsedCafContainer`）
- **定義元**: `crates/dotrs-audio-codec/src/caf/chunks.rs`

## 1. `CafAudioDescription`

CAF `desc` チャンク（固定 32 バイト本文）の内容を保持します。`sample_rate: f64` を持つため `Eq` は実装していません。

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct CafAudioDescription {
    pub sample_rate: f64,
    pub format_id: [u8; 4],
    pub format_flags: u32,
    pub bytes_per_packet: u32,
    pub frames_per_packet: u32,
    pub channels_per_frame: u32,
    pub bits_per_channel: u32,
}
```

## 2. `CafPacketTable`

CAF `pakt` チャンクのヘッダおよび解決済みパケットテーブルを保持します。

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct CafPacketTable {
    pub number_packets: i64,
    pub number_valid_frames: i64,
    pub priming_frames: i32,
    pub remainder_frames: i32,
    pub packet_sizes: Vec<u32>,
    pub packet_frames: Vec<u32>,
    pub packet_offsets: Vec<u64>,
}
```

## 3. `ParsedCafContainer`

CAF コンテナ全体を走査して得た各チャンクおよび `data` ペイロード位置情報を保持します。`desc: CafAudioDescription` を持つため `Eq` は実装していません。

```rust
#[derive(Clone, Debug, PartialEq)]
pub struct ParsedCafContainer {
    pub desc: CafAudioDescription,
    pub kuki: Option<Vec<u8>>,
    pub pakt: Option<CafPacketTable>,
    pub channel_layout_tag: Option<u32>,
    pub info_entries: Vec<(String, String)>,
    pub data_chunk_pos: u64,
    pub data_payload_pos: u64,
    pub data_payload_len: Option<u64>,
    pub data_edit_count: u32,
}
```

## 関連リンク

- [CafDecoder](../CafDecoder.md)
- [CafHelpers](../CafHelpers.md)
- [コード例（basic_usage）](../../../examples/codec_alac/types/CafContainerTypes.md#basic_usage)
