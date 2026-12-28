[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3TagsAndGapless ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3TagsAndGapless.md)

# Mp3TagsAndGapless

MP3 デコーダ固有遅延定数 `MP3_DECODER_DELAY`、ID3v2 Synchsafe 整数復号、先頭 ID3v2 群とゼロパディングのスキップ（`iTunSMPB` 抽出含む）、末尾メタデータタグ除去、および `Xing` / `Info` / `LAME` / `VBRI` ヘッダ解析関数を提供します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/tags.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`
- **関連補助型：** [`Mp3GaplessInfo` / `Mp3VbrHeaderKind` / `VbrTagParseResult`](./types/Mp3GaplessInfo.md)、[`Id3v2SkipResult` / `ItunSmpbInfo`](./types/Mp3TagTypes.md)、[`Mp3FrameHeader`](./Mp3FrameHeader.md)

## 定数一覧（1 件）

| 定数名 | 型・値 | 用途 |
| :--- | :--- | :--- |
| `MP3_DECODER_DELAY` | `pub const MP3_DECODER_DELAY: u16 = 529;` | MP3 Layer III デコーダ固有の合成遅延（サンプルフレーム数）。 |

## 関数一覧（5 件）

| アンカー | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `decode_synchsafe_u32` | `Option<u32>` | 4 バイト Synchsafe 整数を 28-bit 値へ復号 | [例](../../examples/codec_mp3/Mp3TagsAndGapless.md#decode_synchsafe_u32) |
| `is_valid_id3v2_header` | `bool` | ID3v2 ヘッダ接頭辞の厳密検証 | [例](../../examples/codec_mp3/Mp3TagsAndGapless.md#is_valid_id3v2_header) |
| `skip_leading_id3v2` | `CodecResult<Id3v2SkipResult>` | 先頭 ID3v2 群・ゼロパディングをスキップし `iTunSMPB` を抽出 | [例](../../examples/codec_mp3/Mp3TagsAndGapless.md#skip_leading_id3v2) |
| `find_trailing_tag_end` | `CodecResult<u64>` | 末尾の ID3v1 / ID3v1+ / APE / Lyrics3v2 を反復除去 | [例](../../examples/codec_mp3/Mp3TagsAndGapless.md#find_trailing_tag_end) |
| `parse_vbr_header_frame` | `Option<VbrTagParseResult>` | 第 1 フレーム内の Xing / Info / LAME / VBRI を解析 | [例](../../examples/codec_mp3/Mp3TagsAndGapless.md#parse_vbr_header_frame) |

## 関数詳細

### decode_synchsafe_u32

[コード例を見る](../../examples/codec_mp3/Mp3TagsAndGapless.md#decode_synchsafe_u32)

```rust
pub fn decode_synchsafe_u32(bytes: [u8; 4]) -> Option<u32>
```

各バイトの最上位ビットが `0` である 4 バイト Synchsafe 整数を 28-bit `u32` 値へ復号します。いずれかのバイトで最上位ビットが立っている（`>= 0x80`）場合は `None` を返します。

### is_valid_id3v2_header

[コード例を見る](../../examples/codec_mp3/Mp3TagsAndGapless.md#is_valid_id3v2_header)

```rust
pub fn is_valid_id3v2_header(header: &[u8]) -> bool
```

先頭 3 バイトが `b"ID3"`、major / rev バージョンが `0xFF` 以外、かつ存在する範囲の 6〜9 バイト目がすべて `0x80` 未満かを厳密判定します。

### skip_leading_id3v2

[コード例を見る](../../examples/codec_mp3/Mp3TagsAndGapless.md#skip_leading_id3v2)

```rust
pub fn skip_leading_id3v2(
    reader: &mut dyn CodecReadSeek,
    stream_len: u64,
    quota: &CodecQuota,
) -> CodecResult<Id3v2SkipResult>
```

先頭の連続する ID3v2 タグ（v2.2 / v2.3 / v2.4、フッタおよび拡張ヘッダ考慮）とゼロパディング（最大 `min(16_384, quota.max_metadata_bytes())` バイト）をスキップします。メタデータ総量が [`CodecQuota`](../codec/CodecQuota.md) の上限を超過した場合はエラーを返します。走査中に `iTunSMPB` の `COMM` / `COM` フレームを発見した場合は抽出し、[`Id3v2SkipResult`](./types/Mp3TagTypes.md) として返します。

### find_trailing_tag_end

[コード例を見る](../../examples/codec_mp3/Mp3TagsAndGapless.md#find_trailing_tag_end)

```rust
pub fn find_trailing_tag_end(
    reader: &mut dyn CodecReadSeek,
    start_offset: u64,
    stream_len: u64,
) -> CodecResult<u64>
```

ストリーム末尾から ID3v1（128 B）・ID3v1+（227 B）・APEv1 / v2（32 B フッタ＋任意 32 B ヘッダ）・Lyrics3v2（`LYRICSBEGIN`〜`LYRICS200`）を反復除去し、有効な音声領域の終端オフセットを返します。

### parse_vbr_header_frame

[コード例を見る](../../examples/codec_mp3/Mp3TagsAndGapless.md#parse_vbr_header_frame)

```rust
pub fn parse_vbr_header_frame(
    header: &Mp3FrameHeader,
    frame_bytes: &[u8],
) -> Option<VbrTagParseResult>
```

第 1 フレーム内の `Xing` / `Info`（フラグに応じた `vbr_frames`・`vbr_bytes`・100 バイト `toc`・`quality`、および `LAME` / `Lavc` / `Lavf` / `GOGO` タグの 12-bit `encoder_delay` / `encoder_padding`）またはオフセット 36 の `VBRI` ヘッダを解析し、[`VbrTagParseResult`](./types/Mp3GaplessInfo.md) を返します。該当タグが存在しない場合は `None` を返します。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3TagsAndGapless.md)
- [Mp3GaplessInfo](./types/Mp3GaplessInfo.md)
- [Mp3TagTypes](./types/Mp3TagTypes.md)
- [Mp3FrameHeader](./Mp3FrameHeader.md)
- [CodecQuota](../codec/CodecQuota.md)
