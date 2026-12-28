[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > M4aTrackTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/M4aTrackTypes.md)

# `M4aTrackTypes` コード例

[仕様を見る](../../../docs/codec_alac/types/M4aTrackTypes.md)

## basic_usage

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::{
    CodecQuota, CodecResult, M4aTrackInfo, ParsedAudioTrack, parse_moov_audio_tracks,
};

pub fn first_supported_track_summary(
    moov_body: &[u8],
) -> CodecResult<Option<(M4aTrackInfo, u64)>> {
    let quota = CodecQuota::new();
    let tracks: Vec<ParsedAudioTrack> = parse_moov_audio_tracks(moov_body, &quota)?;
    let found = tracks
        .iter()
        .find(|track| track.info.is_supported)
        .map(|track| (track.info, track.valid_frames));
    Ok(found)
}
```
