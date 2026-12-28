[サンプル集トップ](../../index.md) > [codec_ogg](../index.md) > OggSeekResult ｜ [仕様リファレンスへ戻る](../../../docs/codec_ogg/types/OggSeekResult.md)

# OggSeekResult コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## basic_usage

[仕様を見る](../../../docs/codec_ogg/types/OggSeekResult.md)

```rust
use dotrs_audio_codec::{
    CodecResult, OggDemuxOptions, OggDemuxer, OggSeekResult, SliceReader,
};

pub fn seek_and_compute_trim(
    bytes: &[u8],
    target_granule: u64,
    preroll_granules: u64,
) -> CodecResult<(OggSeekResult, u64)> {
    let mut demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    let result = demux.seek_to_granule(target_granule, preroll_granules)?;
    let skip_from_base = result.target_granule.saturating_sub(result.base_granule);
    Ok((result, skip_from_base))
}
```
