[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3FrameHeader ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3FrameHeader.md)

# Mp3FrameHeader

MPEG-1 / MPEG-2 LSF / MPEG-2.5 オーディオフレームの 4 バイトヘッダ解析構造体、関連定数、CRC-16 計算、2 フレーム連続同期ロック探索、および末尾タグ接頭辞判定関数を提供するリファレンスです。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/header.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`
- **関連補助型：** [`MpegVersion`](./types/MpegVersion.md)、[`Mp3ChannelMode`](./types/Mp3ChannelMode.md)

## 定数一覧（3 件）

| 定数名 | 型・値 | 用途 |
| :--- | :--- | :--- |
| `MP3_HEADER_BYTES` | `pub const MP3_HEADER_BYTES: usize = 4;` | MPEG オーディオフレームヘッダの固定バイト長。 |
| `MPEG1_FRAME_SAMPLES` | `pub const MPEG1_FRAME_SAMPLES: u32 = 1_152;` | MPEG-1 Layer III の 1 フレームあたりサンプルフレーム数（2 グラニュール × 576）。 |
| `MPEG2_FRAME_SAMPLES` | `pub const MPEG2_FRAME_SAMPLES: u32 = 576;` | MPEG-2 / MPEG-2.5 Layer III の 1 フレームあたりサンプルフレーム数（1 グラニュール × 576）。 |

## 構造体定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct Mp3FrameHeader {
    pub version: MpegVersion,
    pub layer: u8,
    pub has_crc: bool,
    pub bitrate_kbps: u32,
    pub sample_rate: u32,
    pub padding: bool,
    pub private_bit: bool,
    pub channel_mode: Mp3ChannelMode,
    pub mode_extension: u8,
    pub copyright: bool,
    pub original: bool,
    pub emphasis: u8,
    pub frame_bytes: usize,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## メソッド・自由関数一覧

| アンカー | 種別 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse_any_layer` | 関連関数 | `Option<Self>` | Layer I / II / III を受理して 4 バイトヘッダを解析 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#parse_any_layer) |
| `parse_layer3` | 関連関数 | `Option<Self>` | Layer III のみ受理して 4 バイトヘッダを解析 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#parse_layer3) |
| `side_info_offset` | メソッド | `usize` | サイド情報開始オフセット（6 または 4） | [例](../../examples/codec_mp3/Mp3FrameHeader.md#side_info_offset) |
| `side_info_bytes` | メソッド | `usize` | サイド情報バイト長 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#side_info_bytes) |
| `main_data_offset` | メソッド | `usize` | メインデータ開始オフセット | [例](../../examples/codec_mp3/Mp3FrameHeader.md#main_data_offset) |
| `main_data_bytes` | メソッド | `usize` | フレーム内メインデータバイト長 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#main_data_bytes) |
| `samples_per_frame` | メソッド | `u32` | 1 フレームあたりサンプルフレーム数 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#samples_per_frame) |
| `channels` | メソッド | `u16` | 出力チャンネル数（1 または 2） | [例](../../examples/codec_mp3/Mp3FrameHeader.md#channels) |
| `ms_stereo` | メソッド | `bool` | MS Stereo 有効判定 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#ms_stereo) |
| `intensity_stereo` | メソッド | `bool` | Intensity Stereo 有効判定 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#intensity_stereo) |
| `is_compatible_stream` | メソッド | `bool` | ストリーム互換性判定（2 フレーム同期検証用） | [例](../../examples/codec_mp3/Mp3FrameHeader.md#is_compatible_stream) |
| `is_compatible_audio` | メソッド | `bool` | 音声互換性判定（チャンネル数一致含む） | [例](../../examples/codec_mp3/Mp3FrameHeader.md#is_compatible_audio) |
| `compute_frame_crc16` | 自由関数 | `u16` | ISO/IEC 11172-3 CRC-16 を計算 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#compute_frame_crc16) |
| `find_first_sync_in_slice` | 自由関数 | `CodecResult<(usize, Mp3FrameHeader)>` | 2 フレーム連続同期ロックで最初の Layer III フレームを探す | [例](../../examples/codec_mp3/Mp3FrameHeader.md#find_first_sync_in_slice) |
| `is_trailing_tag_prefix` | 自由関数 | `bool` | ID3v1 / APE / Lyrics3v2 接頭辞かを判定 | [例](../../examples/codec_mp3/Mp3FrameHeader.md#is_trailing_tag_prefix) |

## 詳細

### parse_any_layer

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#parse_any_layer)

```rust
pub fn parse_any_layer(bytes: &[u8; 4]) -> Option<Self>
```

4 バイトヘッダを解析し、Layer I / II / III を受理します。同期ワード `0xFFE`（11 bit）不一致、予約バージョン、予約 Layer、free / forbidden ビットレート、予約サンプルレート、および Layer III において `frame_bytes < main_data_offset()` の場合は `None` を返します。

### parse_layer3

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#parse_layer3)

```rust
pub fn parse_layer3(bytes: &[u8; 4]) -> Option<Self>
```

4 バイトヘッダを解析し、Layer III のみを受理します。Layer I / II および不正ヘッダの場合は `None` を返します。

### side_info_offset

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#side_info_offset)

```rust
pub const fn side_info_offset(&self) -> usize
```

CRC 有り（`has_crc == true`）時は `6`、無し時は `4` を返します。

### side_info_bytes

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#side_info_bytes)

```rust
pub const fn side_info_bytes(&self) -> usize
```

`self.channel_mode.side_info_bytes(self.version)` を返します（MPEG-1 Mono: `17` / 他: `32`、MPEG-2/2.5 LSF Mono: `9` / 他: `17`）。

### main_data_offset

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#main_data_offset)

```rust
pub const fn main_data_offset(&self) -> usize
```

`side_info_offset().saturating_add(side_info_bytes())` を返します。

### main_data_bytes

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#main_data_bytes)

```rust
pub const fn main_data_bytes(&self) -> usize
```

`self.frame_bytes.saturating_sub(self.main_data_offset())` を返します。

### samples_per_frame

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#samples_per_frame)

```rust
pub const fn samples_per_frame(&self) -> u32
```

MPEG-1 で `1_152`（`MPEG1_FRAME_SAMPLES`）、MPEG-2 / 2.5 で `576`（`MPEG2_FRAME_SAMPLES`）を返します。

### channels

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#channels)

```rust
pub const fn channels(&self) -> u16
```

`Mp3ChannelMode::Mono` で `1`、`Stereo` / `JointStereo` / `DualChannel` で `2` を返します。

### ms_stereo

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#ms_stereo)

```rust
pub const fn ms_stereo(&self) -> bool
```

`channel_mode` が `JointStereo` かつ `mode_extension & 0x02 != 0` のとき `true` を返します。

### intensity_stereo

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#intensity_stereo)

```rust
pub const fn intensity_stereo(&self) -> bool
```

`channel_mode` が `JointStereo` かつ `mode_extension & 0x01 != 0` のとき `true` を返します。

### is_compatible_stream

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#is_compatible_stream)

```rust
pub const fn is_compatible_stream(&self, other: &Self) -> bool
```

バージョン一致・双方 Layer III・サンプルレート一致を判定します（2 フレーム連続同期検証に使用）。

### is_compatible_audio

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#is_compatible_audio)

```rust
pub const fn is_compatible_audio(&self, other: &Self) -> bool
```

`is_compatible_stream` の条件に加えて、出力チャンネル数の一致を判定します。

### compute_frame_crc16

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#compute_frame_crc16)

```rust
pub fn compute_frame_crc16(header_b2_b3: [u8; 2], side_info: &[u8]) -> u16
```

ISO/IEC 11172-3 CRC-16（多項式 `0x8005`、初期値 `0xFFFF`）をヘッダ後半 2 バイト `header_b2_b3` と `side_info` に適用して計算します。

### find_first_sync_in_slice

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#find_first_sync_in_slice)

```rust
pub fn find_first_sync_in_slice(
    data: &[u8],
    start: usize,
    end: usize,
    max_scan: usize,
) -> CodecResult<(usize, Mp3FrameHeader)>
```

スライス `[start, end)` から最大 `max_scan` バイト範囲で、2 フレーム連続同期ロック（または正当な終端／末尾タグ接頭辞）を満たす最初の Layer III フレーム位置とヘッダを返します。

- Layer I / II 検出時：`CodecErrorKind::UnsupportedEncoding`
- 探索打切り時：`CodecErrorKind::QuotaExceeded`
- `start >= end`：`CodecErrorKind::UnexpectedEof`
- 未検出時：`CodecErrorKind::CorruptHeader`

### is_trailing_tag_prefix

[コード例を見る](../../examples/codec_mp3/Mp3FrameHeader.md#is_trailing_tag_prefix)

```rust
pub fn is_trailing_tag_prefix(bytes: &[u8]) -> bool
```

先頭バイト列が `b"TAG"`（ID3v1）、`b"APETAGEX"`（APEv1 / v2）、または `b"LYRICSBEGIN"`（Lyrics3v2）に一致するかを判定します。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3FrameHeader.md)
- [MpegVersion](./types/MpegVersion.md)
- [Mp3ChannelMode](./types/Mp3ChannelMode.md)
- [Mp3TagsAndGapless](./Mp3TagsAndGapless.md)
- [CodecError](../codec/types/CodecError.md)
