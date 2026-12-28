[仕様トップ](../../index.md) > [codec_alac](../index.md) > AlacConfig ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/AlacConfig.md)

# `AlacConfig`

`ALACSpecificConfig`（24 バイト Big-Endian）および任意のチャンネルレイアウトタグ（`chan`）を保持する設定構造体です。Magic Cookie（生 24B / `alac` FullBox 36B / 旧 QuickTime `frma+alac` ラップ）の相互変換を提供します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 定義 / シグネチャ

- **定義元**: `crates/dotrs-audio-codec/src/alac/{types,cookie}.rs`
- **導出トレイト**: `#[derive(Clone, Copy, Debug, Eq, PartialEq)]`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct AlacConfig {
    pub frame_length: u32,
    pub compatible_version: u8,
    pub bit_depth: u8,
    pub pb: u8,
    pub mb: u8,
    pub kb: u8,
    pub num_channels: u8,
    pub max_run: u16,
    pub max_frame_bytes: u32,
    pub avg_bit_rate: u32,
    pub sample_rate: u32,
    pub channel_layout_tag: Option<u32>,
}
```

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 標準パラメータで構築（`const fn`） | [例](../../../examples/codec_alac/types/AlacConfig.md#new) |
| `with_frame_length` | `Self` | 基準フレーム長を設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacConfig.md#with_frame_length) |
| `with_max_frame_bytes` | `Self` | 最大パケットバイト長を設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacConfig.md#with_max_frame_bytes) |
| `with_avg_bit_rate` | `Self` | 平均ビットレート（bps）を設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacConfig.md#with_avg_bit_rate) |
| `with_channel_layout_tag` | `Self` | チャンネルレイアウトタグを設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacConfig.md#with_channel_layout_tag) |
| `max_uncompressed_bytes` | `usize` | 1 パケットあたり最大非圧縮バイト数目安（`const fn`） | [例](../../../examples/codec_alac/types/AlacConfig.md#max_uncompressed_bytes) |
| `parse_magic_cookie` | `CodecResult<Self>` | 3 形式の Magic Cookie を解析・検証 | [例](../../../examples/codec_alac/types/AlacConfig.md#parse_magic_cookie) |
| `encode_specific_config` | `[u8; 24]` | 24B Big-Endian `ALACSpecificConfig` を生成 | [例](../../../examples/codec_alac/types/AlacConfig.md#encode_specific_config) |
| `encode_channel_layout_info` | `[u8; 24]` | 24B `chan` チャンクを生成 | [例](../../../examples/codec_alac/types/AlacConfig.md#encode_channel_layout_info) |
| `encode_caf_kuki` | `Vec<u8>` | CAF `kuki` チャンク（24B または 48B）を生成 | [例](../../../examples/codec_alac/types/AlacConfig.md#encode_caf_kuki) |
| `encode_mp4_alac_box` | `[u8; 36]` | M4A `alac` FullBox（36B）を生成 | [例](../../../examples/codec_alac/types/AlacConfig.md#encode_mp4_alac_box) |

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#new)

```rust
pub const fn new(sample_rate: u32, num_channels: u8, bit_depth: u8) -> Self
```

標準パラメータ（`frame_length = 4096`、`compatible_version = 0`、`pb = 40`、`mb = 10`、`kb = 14`、`max_run = 255`、`max_frame_bytes = 0`、`avg_bit_rate = 0`、`channel_layout_tag = AlacChannelLayoutTag::for_channels(num_channels)`）で構築します。

### with_frame_length

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#with_frame_length)

```rust
pub const fn with_frame_length(mut self, frame_length: u32) -> Self
```

1 パケットあたりの基準サンプルフレーム数を設定します。

### with_max_frame_bytes

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#with_max_frame_bytes)

```rust
pub const fn with_max_frame_bytes(mut self, max_frame_bytes: u32) -> Self
```

最大パケットバイト長を設定します。

### with_avg_bit_rate

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#with_avg_bit_rate)

```rust
pub const fn with_avg_bit_rate(mut self, avg_bit_rate: u32) -> Self
```

平均ビットレート（bps）を設定します。

### with_channel_layout_tag

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#with_channel_layout_tag)

```rust
pub const fn with_channel_layout_tag(mut self, tag: Option<u32>) -> Self
```

任意のチャンネルレイアウトタグ（[`AlacChannelLayoutTag`](./AlacChannelTypes.md) 参照）を設定します。

### max_uncompressed_bytes

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#max_uncompressed_bytes)

```rust
pub const fn max_uncompressed_bytes(&self) -> usize
```

符号付き整数 `bit_depth` における 1 パケットあたりの最大非圧縮バイト数目安（`ceil(num_channels * bit_depth * frame_length / 8) + 32`）を飽和演算で算出して返します。

### parse_magic_cookie

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#parse_magic_cookie)

```rust
pub fn parse_magic_cookie(bytes: &[u8], quota: &CodecQuota) -> CodecResult<Self>
```

以下 3 形式（いずれも後続に任意の 24 バイト `chan` アトムが付随可能）を解析し、内部で [`validate_alac_config`](../AlacBitAndDsp.md#validate_alac_config) による検証まで実行します。
1. 生 24 バイト `ALACSpecificConfig`
2. 36 バイト以上の `alac` FullBox（12B ヘッダ + 24B 本文）
3. 旧 QuickTime `frma` + `alac` ラップ（先頭 12B スキップ後に 1 または 2 を解析）

### encode_specific_config

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#encode_specific_config)

```rust
pub fn encode_specific_config(&self) -> [u8; ALAC_SPECIFIC_CONFIG_BYTES]
```

24 バイト Big-Endian の `ALACSpecificConfig` 配列を生成します。

### encode_channel_layout_info

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#encode_channel_layout_info)

```rust
pub fn encode_channel_layout_info(tag: u32) -> [u8; ALAC_CHANNEL_LAYOUT_INFO_BYTES]
```

指定レイアウトタグから 24 バイト Big-Endian の `ALACChannelLayoutInfo`（`chan` チャンク）を生成します。

### encode_caf_kuki

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#encode_caf_kuki)

```rust
pub fn encode_caf_kuki(&self, include_channel_layout: bool) -> Vec<u8>
```

CAF `kuki` チャンク用 Magic Cookie（`include_channel_layout == false` またはタグなし時は 24 バイト、タグ付き時は 48 バイト）を生成します。

### encode_mp4_alac_box

[コード例を見る](../../../examples/codec_alac/types/AlacConfig.md#encode_mp4_alac_box)

```rust
pub fn encode_mp4_alac_box(&self) -> [u8; 36]
```

ISO BMFF / M4A `alac` FullBox（12 バイトヘッダ + 24 バイト `ALACSpecificConfig`）を生成します。

## 関連リンク

- [AlacPacketDecoder](../AlacPacketDecoder.md)
- [AlacPacketEncoder](../AlacPacketEncoder.md)
- [AlacBitAndDsp](../AlacBitAndDsp.md)
- [AlacChannelTypes](./AlacChannelTypes.md)
- [CafDecoder](../CafDecoder.md)
- [M4aDecoder](../M4aDecoder.md)
