[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusHeadAndTags ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusHeadAndTags.md)

# OpusHeadAndTags

RFC 7845 §5.1 / §5.2 のヘッダ型 `OpusHead`, `OpusTagEntry`, `OpusTags` のリファレンスです。`OpusHead` と `OpusTags` で `parse_packet` / `encode_packet` が衝突するため、両型のメソッドアンカーには `<lowercasetypename>_<method_name>` 形式を採用しています。

- **クレート／モジュール：** `dotrs_audio_codec::opus::header`
- **必要な Cargo Feature：** `opus`
- **関連補助型：** [OpusGaplessAndLoop](./OpusGaplessAndLoop.md)

## 型 1：`OpusHead`

RFC 7845 §5.1 識別ヘッダ（ID Header）構造体です。

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct OpusHead {
    pub version: u8,
    pub channels: u8,
    pub pre_skip: u16,
    pub input_sample_rate: u32,
    pub output_gain_q8: i16,
    pub mapping_family: u8,
    pub stream_count: u8,
    pub coupled_count: u8,
    pub channel_mapping: Vec<u8>,
}
```

### opushead_parse_packet

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opushead_parse_packet)

```rust
pub fn parse_packet(packet: &[u8], quota: &CodecQuota) -> CodecResult<Self>
```

RFC 7845 §5.1 に従い厳密検証・解析します。`version` は `1..=15`、Mapping Family は `0`（1..=2 ch・19 バイト固定）、`1`（1..=8 ch）、`255` のみ対応します。

### opushead_output_gain_linear

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opushead_output_gain_linear)

```rust
pub fn output_gain_linear(&self) -> f32
```

`opus_q8_gain_to_linear(self.output_gain_q8)` により Q7.8 dB 値を線形振幅倍率へ変換して返します。

### opushead_channel_mask

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opushead_channel_mask)

```rust
pub const fn channel_mask(&self) -> u32
```

チャネル数に応じた標準チャネルマスクを返します（1ch=`0x0004`, 2ch=`0x0003`, 3ch=`0x0007`, 4ch=`0x0033`, 5ch=`0x0037`, 6ch=`0x003F`, 7ch=`0x013F`, 8ch=`0x063F`、その他は `0`）。

### opushead_encode_packet

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opushead_encode_packet)

```rust
pub fn encode_packet(&self, quota: &CodecQuota) -> CodecResult<Vec<u8>>
```

`OpusHead` バイナリパケットへシリアライズします。

---

## 型 2：`OpusTagEntry`

`OpusTags` 内のキー・値ペアを表す純粋データ構造です（固有メソッドなし）。

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct OpusTagEntry {
    pub key: String,
    pub value: String,
}
```

使用例は [コード例（basic_usage）](../../../examples/codec_opus/types/OpusHeadAndTags.md#basic_usage) を参照してください。

---

## 型 3：`OpusTags`

RFC 7845 §5.2 コメントヘッダ構造体です。内部フィールドは非公開です。

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct OpusTags { /* 内部フィールド非公開 */ }
```

- **ループタグ認識キー（大文字小文字非依存）：**
  - 開始：`LOOPSTART`, `LOOP_START`, `LOOPPOINT`
  - 長さ：`LOOPLENGTH`, `LOOP_LENGTH`
  - 終端：`LOOPEND`, `LOOP_END`
- **ゲイン認識キー：** `R128_TRACK_GAIN`, `R128_ALBUM_GAIN`

### opustags_empty

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_empty)

```rust
pub fn empty() -> Self
```

空の `OpusTags` を構築します。

### opustags_create

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_create)

```rust
pub fn create(
    vendor: &str,
    entries: Vec<OpusTagEntry>,
    quota: &CodecQuota,
) -> CodecResult<Self>
```

ベンダ文字列とタグエントリ群から構築します。キー非空かつ `'='` 非含有、および `CodecQuota` 上限を検証します。

### opustags_encode_packet

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_encode_packet)

```rust
pub fn encode_packet(&self, quota: &CodecQuota) -> CodecResult<Vec<u8>>
```

RFC 7845 §5.2 `OpusTags` バイナリパケットへシリアライズします。

### opustags_parse_packet

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_parse_packet)

```rust
pub fn parse_packet(packet: &[u8], quota: &CodecQuota) -> CodecResult<Self>
```

`CodecQuota` 防御付きで `OpusTags` パケットを解析します。

### opustags_vendor

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_vendor)

```rust
pub fn vendor(&self) -> &str
```

格納されている Vendor 文字列スライスを返します。

### opustags_entries

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_entries)

```rust
pub fn entries(&self) -> &[OpusTagEntry]
```

すべてのタグエントリのスライスを返します。

### opustags_get_first

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_get_first)

```rust
pub fn get_first(&self, key: &str) -> Option<&str>
```

大文字小文字を区別せず、最初にキー一致したエントリの値スライスを返します。

### opustags_r128_track_gain_q8

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_r128_track_gain_q8)

```rust
pub const fn r128_track_gain_q8(&self) -> Option<i16>
```

`R128_TRACK_GAIN` から抽出された Q7.8 dB ゲイン値を返します。

### opustags_r128_album_gain_q8

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_r128_album_gain_q8)

```rust
pub const fn r128_album_gain_q8(&self) -> Option<i16>
```

`R128_ALBUM_GAIN` から抽出された Q7.8 dB ゲイン値を返します。

### opustags_loop_info

[コード例を見る](../../../examples/codec_opus/types/OpusHeadAndTags.md#opustags_loop_info)

```rust
pub const fn loop_info(&self) -> Option<OpusLoopInfo>
```

抽出済みのループ情報（[OpusGaplessAndLoop](./OpusGaplessAndLoop.md)）を返します。
