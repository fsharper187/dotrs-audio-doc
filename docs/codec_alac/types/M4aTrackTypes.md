[仕様トップ](../../index.md) > [codec_alac](../index.md) > M4aTrackTypes ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/M4aTrackTypes.md)

# `M4aTrackTypes`

ISO BMFF / M4A の音声トラックプローブ結果（`M4aTrackInfo`）および完全解析済みトラック情報（`ParsedAudioTrack`）の純粋データ構造体 2 件のリファレンスです。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

- **収録公開シンボル数**: **2 件**（`M4aTrackInfo`, `ParsedAudioTrack`）
- **定義元**: `crates/dotrs-audio-codec/src/m4a/boxes.rs`

## 1. `M4aTrackInfo`

[`probe_m4a_tracks`](../M4aHelpers.md#probe_m4a_tracks) 系関数や [`M4aDecoder::tracks`](../M4aDecoder.md#tracks) が返す音声トラック（`soun`）要約情報です。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct M4aTrackInfo {
    pub track_id: u32,
    pub codec_fourcc: [u8; 4],
    pub sample_rate: u32,
    pub channels: u16,
    pub bit_depth: u16,
    pub total_frames: u64,
    pub packet_count: usize,
    pub is_supported: bool,
}
```

## 2. `ParsedAudioTrack`

[`parse_moov_audio_tracks`](../M4aHelpers.md#parse_moov_audio_tracks) が返す、サンプルテーブルと `elst` トリミング情報まで解決済みの音声トラック構造体です。

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct ParsedAudioTrack {
    pub info: M4aTrackInfo,
    pub alac_config: Option<AlacConfig>,
    pub packet_offsets: Vec<u64>,
    pub packet_sizes: Vec<u32>,
    pub packet_frames: Vec<u32>,
    pub cum_frames: Vec<u64>,
    pub priming_frames: u64,
    pub valid_frames: u64,
}
```

## 関連リンク

- [M4aDecoder](../M4aDecoder.md)
- [M4aHelpers](../M4aHelpers.md)
- [AlacConfig](./AlacConfig.md)
- [BmffBoxTypes](./BmffBoxTypes.md)
- [コード例（basic_usage）](../../../examples/codec_alac/types/M4aTrackTypes.md#basic_usage)
