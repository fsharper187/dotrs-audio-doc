[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisCommentAndLoop ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md)

# VorbisCommentAndLoop コード例

## vorbiscommententry_key

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscommententry_key)

```rust
use alloc::string::String;
use dotrs_audio::codec::VorbisCommentEntry;

pub fn entry_key_example() -> bool {
    let entry = VorbisCommentEntry {
        key: String::from("TITLE"),
        value: String::from("Stage 1"),
    };
    entry.key() == "TITLE"
}
```

## vorbiscommententry_value

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscommententry_value)

```rust
use alloc::string::String;
use dotrs_audio::codec::VorbisCommentEntry;

pub fn entry_value_example() -> bool {
    let entry = VorbisCommentEntry {
        key: String::from("TITLE"),
        value: String::from("Stage 1"),
    };
    entry.value() == "Stage 1"
}
```

## vorbisloopinfo_resolve_for_total_frames

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbisloopinfo_resolve_for_total_frames)

```rust
use dotrs_audio::codec::VorbisLoopInfo;

pub fn resolve_loop() -> Option<(u64, u64)> {
    let info = VorbisLoopInfo {
        start_frame: 1_000,
        end_frame: Some(5_000),
        length_frames: Some(4_000),
    };
    info.resolve_for_total_frames(10_000)
}
```

## vorbiscomment_from_parts

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_from_parts)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs_audio::codec::{VorbisComment, VorbisCommentEntry};

pub fn build_comment() -> Option<u64> {
    let entries = vec![VorbisCommentEntry {
        key: String::from("LOOPSTART"),
        value: String::from("2048"),
    }];
    let comment = VorbisComment::from_parts(String::from("dotrs"), entries);
    comment.loop_info().map(|l| l.start_frame)
}
```

## vorbiscomment_empty

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_empty)

```rust
use dotrs_audio::codec::VorbisComment;

pub fn empty_comment() -> bool {
    VorbisComment::empty().is_empty()
}
```

## vorbiscomment_parse_packet

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_parse_packet)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, VorbisComment};

pub fn parse_comment(pkt: &[u8]) -> CodecResult<usize> {
    let quota = CodecQuota::new();
    let comment = VorbisComment::parse_packet(pkt, &quota)?;
    Ok(comment.len())
}
```

## vorbiscomment_vendor

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_vendor)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs_audio::codec::VorbisComment;

pub fn read_vendor() -> bool {
    let comment = VorbisComment::from_parts(String::from("dotrs"), Vec::new());
    comment.vendor() == "dotrs"
}
```

## vorbiscomment_entries

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_entries)

```rust
use dotrs_audio::codec::VorbisComment;

pub fn first_entry_key(comment: &VorbisComment) -> Option<&str> {
    comment.entries().first().map(|e| e.key())
}
```

## vorbiscomment_len

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_len)

```rust
use dotrs_audio::codec::VorbisComment;

pub fn count_entries(comment: &VorbisComment) -> usize {
    comment.len()
}
```

## vorbiscomment_is_empty

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_is_empty)

```rust
use dotrs_audio::codec::VorbisComment;

pub fn check_empty(comment: &VorbisComment) -> bool {
    comment.is_empty()
}
```

## vorbiscomment_get_first

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_get_first)

```rust
use dotrs_audio::codec::VorbisComment;

pub fn find_title(comment: &VorbisComment) -> Option<&str> {
    comment.get_first("title")
}
```

## vorbiscomment_loop_info

[仕様を見る](../../../docs/codec_vorbis/types/VorbisCommentAndLoop.md#vorbiscomment_loop_info)

```rust
use dotrs_audio::codec::{VorbisComment, VorbisLoopInfo};

pub fn get_loop(comment: &VorbisComment) -> Option<VorbisLoopInfo> {
    comment.loop_info()
}
```
