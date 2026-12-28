[仕様トップ](../../index.md) > [codec_mp3](../index.md) > Mp3ChannelMode ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/Mp3ChannelMode.md)

# Mp3ChannelMode

MP3 オーディオフレームのチャンネルモード（Stereo / Joint Stereo / Dual Channel / Mono）を表す列挙型です。

- **再公開パス：** `dotrs_audio_codec::Mp3ChannelMode` / `dotrs_audio::codec::Mp3ChannelMode`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/header.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 列挙型定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum Mp3ChannelMode {
    DualChannel,
    JointStereo,
    Mono,
    Stereo,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## メソッド一覧

| アンカー | シグネチャ | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `from_bits` | `pub const fn from_bits(bits: u8) -> Self` | 2-bit 値から列挙値へ変換 | [例](../../../examples/codec_mp3/types/Mp3ChannelMode.md#from_bits) |
| `channels` | `pub const fn channels(self) -> u16` | 出力チャンネル数（1 または 2）を返す | [例](../../../examples/codec_mp3/types/Mp3ChannelMode.md#channels) |
| `side_info_bytes` | `pub const fn side_info_bytes(self, version: MpegVersion) -> usize` | 指定バージョンでのサイド情報バイト長を返す | [例](../../../examples/codec_mp3/types/Mp3ChannelMode.md#side_info_bytes) |

## メソッド詳細

### from_bits

[コード例を見る](../../../examples/codec_mp3/types/Mp3ChannelMode.md#from_bits)

```rust
pub const fn from_bits(bits: u8) -> Self
```

ヘッダの 2-bit チャンネルモード値（下位 2 bit）から変換します。`0b00` → `Stereo`、`0b01` → `JointStereo`、`0b10` → `DualChannel`、`0b11` → `Mono`。

### channels

[コード例を見る](../../../examples/codec_mp3/types/Mp3ChannelMode.md#channels)

```rust
pub const fn channels(self) -> u16
```

`Mono` は `1`、`Stereo`・`JointStereo`・`DualChannel` は `2` を返します。

### side_info_bytes

[コード例を見る](../../../examples/codec_mp3/types/Mp3ChannelMode.md#side_info_bytes)

```rust
pub const fn side_info_bytes(self, version: MpegVersion) -> usize
```

`(Mpeg1, Mono)` は `17`、`(Mpeg1, その他)` は `32`、`(Mpeg2 | Mpeg2_5, Mono)` は `9`、`(Mpeg2 | Mpeg2_5, その他)` は `17` を返します。

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/Mp3ChannelMode.md)
- [Mp3FrameHeader](../Mp3FrameHeader.md)
- [MpegVersion](./MpegVersion.md)
