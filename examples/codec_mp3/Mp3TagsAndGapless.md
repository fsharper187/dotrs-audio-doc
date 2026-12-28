[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3TagsAndGapless ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3TagsAndGapless.md)

# Mp3TagsAndGapless コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## decode_synchsafe_u32

[仕様を見る](../../docs/codec_mp3/Mp3TagsAndGapless.md#decode_synchsafe_u32)

```rust
use dotrs_audio_codec::decode_synchsafe_u32;

fn parse_id3_size(raw: [u8; 4]) -> Option<u32> {
    decode_synchsafe_u32(raw)
}
```

## find_trailing_tag_end

[仕様を見る](../../docs/codec_mp3/Mp3TagsAndGapless.md#find_trailing_tag_end)

```rust
use dotrs_audio_codec::{CodecResult, SliceReader, find_trailing_tag_end};

fn effective_audio_end(mp3_bytes: &[u8], start_offset: u64) -> CodecResult<u64> {
    let mut reader = SliceReader::new(mp3_bytes);
    find_trailing_tag_end(&mut reader, start_offset, mp3_bytes.len() as u64)
}
```

## is_valid_id3v2_header

[仕様を見る](../../docs/codec_mp3/Mp3TagsAndGapless.md#is_valid_id3v2_header)

```rust
use dotrs_audio_codec::is_valid_id3v2_header;

fn has_id3v2_prefix(data: &[u8]) -> bool {
    is_valid_id3v2_header(data)
}
```

## parse_vbr_header_frame

[仕様を見る](../../docs/codec_mp3/Mp3TagsAndGapless.md#parse_vbr_header_frame)

```rust
use dotrs_audio_codec::{Mp3FrameHeader, Mp3VbrHeaderKind, parse_vbr_header_frame};

fn detect_vbr_kind(header: &Mp3FrameHeader, frame_bytes: &[u8]) -> Mp3VbrHeaderKind {
    match parse_vbr_header_frame(header, frame_bytes) {
        Some(result) => result.kind,
        None => Mp3VbrHeaderKind::None,
    }
}
```

## skip_leading_id3v2

[仕様を見る](../../docs/codec_mp3/Mp3TagsAndGapless.md#skip_leading_id3v2)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, SliceReader, skip_leading_id3v2};

fn skip_tags(mp3_bytes: &[u8]) -> CodecResult<(u64, usize)> {
    let mut reader = SliceReader::new(mp3_bytes);
    let quota = CodecQuota::new();
    let result = skip_leading_id3v2(&mut reader, mp3_bytes.len() as u64, &quota)?;
    Ok((result.audio_start_offset, result.tag_count))
}
```
