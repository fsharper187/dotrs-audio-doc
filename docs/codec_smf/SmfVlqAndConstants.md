[仕様トップ](../index.md) > [codec_smf](./index.md) > SmfVlqAndConstants ｜ [この型のコード例一覧へ](../../examples/codec_smf/SmfVlqAndConstants.md)

# `SmfVlqAndConstants`

- クレート／公開経路：`dotrs_audio_codec::<Sym>` / `dotrs_audio::codec::<Sym>`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/{parser,writer,events}.rs`

SMF の 28-bit 可変長数値（VLQ）読み書き関数（2 件）および基本定数（4 件）を提供します。収録公開シンボル数は計 6 件です。

## 定義 / シグネチャ

```rust
pub const SMF_DEFAULT_TEMPO_US_PER_QN: u32 = 500_000;
pub const SMF_HEADER_MAGIC: [u8; 4] = *b"MThd";
pub const SMF_TRACK_MAGIC: [u8; 4] = *b"MTrk";
pub const SMF_VLQ_MAX: u32 = 0x0FFF_FFFF;
```

## 関連定数・トレイト実装

| 定数名 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `SMF_DEFAULT_TEMPO_US_PER_QN` | `u32` | `500_000` | 既定テンポ（500,000 マイクロ秒 / 四分音符 = 120 BPM） |
| `SMF_HEADER_MAGIC` | `[u8; 4]` | `*b"MThd"` | SMF ヘッダチャンクマジック |
| `SMF_TRACK_MAGIC` | `[u8; 4]` | `*b"MTrk"` | SMF トラックチャンクマジック |
| `SMF_VLQ_MAX` | `u32` | `0x0FFF_FFFF` | 28-bit 可変長数値（VLQ）の最大値 |

## API 一覧

### read_vlq_u32

- 公開経路：`dotrs_audio_codec::read_vlq_u32` / `dotrs_audio::codec::read_vlq_u32`
- シグネチャ：`pub fn read_vlq_u32(data: &[u8], pos: &mut usize) -> CodecResult<u32>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`data` の `*pos` から最大 4 バイト（28-bit）の SMF 可変長数値（VLQ）を読み取り、`*pos` を進めて値を返します。4 バイト超過は `CorruptData`、途中終端は `UnexpectedEof` を返します。
- [コード例へ](../../examples/codec_smf/SmfVlqAndConstants.md#read_vlq_u32)

### write_vlq_u32

- 公開経路：`dotrs_audio_codec::write_vlq_u32` / `dotrs_audio::codec::write_vlq_u32`
- シグネチャ：`pub fn write_vlq_u32(val: u32, out: &mut Vec<u8>) -> CodecResult<()>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`SMF_VLQ_MAX`（`0x0FFF_FFFF`）以下の整数を VLQ 形式で `out` へ追記します。上限超過時は `InvalidParameter` を返します。
- [コード例へ](../../examples/codec_smf/SmfVlqAndConstants.md#write_vlq_u32)

## 関連リンク

- [SmfParserAndWriter](./SmfParserAndWriter.md)
- [SmfTimelineBuilder](./SmfTimelineBuilder.md)
