[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > Mp3GaplessInfo ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/Mp3GaplessInfo.md)

# Mp3GaplessInfo コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## mp3gaplessinfo_empty

[仕様を見る](../../../docs/codec_mp3/types/Mp3GaplessInfo.md#mp3gaplessinfo_empty)

```rust
use dotrs_audio_codec::Mp3GaplessInfo;

fn empty_gapless() -> Mp3GaplessInfo {
    Mp3GaplessInfo::empty()
}
```

## mp3gaplessinfo_compute_trim

[仕様を見る](../../../docs/codec_mp3/types/Mp3GaplessInfo.md#mp3gaplessinfo_compute_trim)

```rust
use dotrs_audio_codec::Mp3GaplessInfo;

fn recompute_lame_trim(delay: u16, padding: u16) -> (u32, u32) {
    let mut info = Mp3GaplessInfo::empty();
    info.has_gapless_tag = true;
    info.encoder_delay = delay;
    info.encoder_padding = padding;
    info.compute_trim();
    (info.lead_in_trim_frames, info.tail_trim_frames)
}
```

## mp3gaplessinfo_effective_total_frames

[仕様を見る](../../../docs/codec_mp3/types/Mp3GaplessInfo.md#mp3gaplessinfo_effective_total_frames)

```rust
use dotrs_audio_codec::Mp3GaplessInfo;

fn logical_length(info: &Mp3GaplessInfo, raw_frames: u64) -> u64 {
    info.effective_total_frames(raw_frames, true)
}
```

## basic_usage

[仕様を見る](../../../docs/codec_mp3/types/Mp3GaplessInfo.md)

```rust
use dotrs_audio_codec::{Mp3FrameHeader, Mp3VbrHeaderKind, parse_vbr_header_frame};

fn inspect_vbr_tag(header: &Mp3FrameHeader, frame_bytes: &[u8]) -> Option<(Mp3VbrHeaderKind, u16)> {
    let parsed = parse_vbr_header_frame(header, frame_bytes)?;
    Some((parsed.kind, parsed.encoder_delay))
}
```
