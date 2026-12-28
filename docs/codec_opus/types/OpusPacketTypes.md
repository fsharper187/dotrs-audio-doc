[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusPacketTypes ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusPacketTypes.md)

# OpusPacketTypes

RFC 6716 §3.1 パケット構造の解析結果を表す `OpusPacketToc`, `OpusParsedPacket<'a>`, `OpusFrameInfo<'a>` のリファレンスです。

- **クレート／モジュール：** `dotrs_audio_codec::opus::types`
- **必要な Cargo Feature：** `opus`
- **関連補助型：** [OpusModeEnums](./OpusModeEnums.md)

## 型 1：`OpusPacketToc`

Opus パケット先頭 TOC（Table of Contents）バイトの分解結果です。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OpusPacketToc {
    pub raw: u8,
    pub config: u8,
    pub mode: OpusMode,
    pub bandwidth: OpusBandwidth,
    pub frame_duration: OpusFrameDuration,
    pub stereo: bool,
    pub frame_code: u8,
}
```

### from_byte

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#from_byte)

```rust
pub const fn from_byte(raw: u8) -> Self
```

先頭 TOC バイト（全 32 種類の `config` 構成）を分解します。

### to_byte

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#to_byte)

```rust
pub const fn to_byte(&self) -> u8
```

元の TOC バイト値（`self.raw`）を返します。

### encode

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#encode)

```rust
pub const fn encode(config: u8, stereo: bool, frame_code: u8) -> CodecResult<u8>
```

`config <= 31` および `frame_code <= 3` を検証し、TOC バイトを組み立てます。

### config_from_parts

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#config_from_parts)

```rust
pub const fn config_from_parts(
    mode: OpusMode,
    bandwidth: OpusBandwidth,
    frame_duration: OpusFrameDuration,
) -> Option<u8>
```

動作モード・帯域幅・フレーム長から RFC 6716 Table 2 の `config`（`0..=31`）を逆引きします。未定義の組み合わせでは `None` を返します。

### channels

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#channels)

```rust
pub const fn channels(&self) -> usize
```

TOC が示すチャネル数（`stereo` が `true` なら `2`、`false` なら `1`）を返します。

---

## 型 2：`OpusParsedPacket<'a>`

`parse_opus_packet` / `parse_opus_packet_self_delimiting` / `split_multistream_packet` が返す解析済みパケット情報です。`frames` フィールドは非公開です。

```rust
pub struct OpusParsedPacket<'a> {
    pub toc: OpusPacketToc,
    /* frames フィールド非公開 */
    pub vbr: bool,
    pub padding_bytes: usize,
    pub packet_bytes_consumed: usize,
}
```

### frames

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#frames)

```rust
pub fn frames(&self) -> &[&'a [u8]]
```

パケット内の各フレーム切片スライスの一覧を返します。

### frame_count

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#frame_count)

```rust
pub fn frame_count(&self) -> usize
```

パケットに含まれるフレーム数（`1..=48`）を返します。

### total_samples_at_48k

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#total_samples_at_48k)

```rust
pub fn total_samples_at_48k(&self) -> usize
```

48 kHz 換算のパケット総再生サンプルフレーム数を返します。

### total_samples_at

[コード例を見る](../../../examples/codec_opus/types/OpusPacketTypes.md#total_samples_at)

```rust
pub fn total_samples_at(&self, rate: OpusSampleRate) -> usize
```

指定した出力サンプルレート（`OpusSampleRate`）でのパケット総再生サンプルフレーム数を返します。

---

## 型 3：`OpusFrameInfo<'a>`

単一 Opus フレームの TOC と生ペイロード参照をまとめた純粋データ型です（固有メソッドなし）。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OpusFrameInfo<'a> {
    pub toc: OpusPacketToc,
    pub data: &'a [u8],
}
```

使用例は [コード例（basic_usage）](../../../examples/codec_opus/types/OpusPacketTypes.md#basic_usage) を参照してください。
