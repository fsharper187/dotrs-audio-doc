[サンプル集トップ](../index.md) > [codec_ogg](./index.md) > OggDemuxer ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/OggDemuxer.md)

# OggDemuxer コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#new)

```rust
use dotrs_audio_codec::{OggDemuxer, SliceReader};

pub fn create_default_demuxer(bytes: &[u8]) -> OggDemuxer<SliceReader<'_>> {
    OggDemuxer::new(SliceReader::new(bytes))
}
```

## with_options

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#with_options)

```rust
use dotrs_audio_codec::{OggDemuxOptions, OggDemuxer, SliceReader};

pub fn create_chained_demuxer(bytes: &[u8]) -> OggDemuxer<SliceReader<'_>> {
    let options = OggDemuxOptions::new()
        .with_allow_chained_streams(true)
        .with_resync_corrupt_pages(true);
    OggDemuxer::with_options(SliceReader::new(bytes), options)
}
```

## open

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#open)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn open_ogg_bytes(bytes: &[u8]) -> CodecResult<OggDemuxer<SliceReader<'_>>> {
    let options = OggDemuxOptions::new();
    OggDemuxer::open(SliceReader::new(bytes), options)
}
```

## streams

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#streams)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn count_detected_streams(bytes: &[u8]) -> CodecResult<usize> {
    let demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    Ok(demux.streams().len())
}
```

## primary_bos_info

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#primary_bos_info)

```rust
use dotrs_audio_codec::{
    CodecResult, OggBosInfo, OggDemuxOptions, OggDemuxer, SliceReader,
};

pub fn read_primary_bos(bytes: &[u8]) -> CodecResult<Option<OggBosInfo>> {
    let demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    Ok(demux.primary_bos_info().copied())
}
```

## active_serial

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#active_serial)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn get_active_serial(bytes: &[u8]) -> CodecResult<Option<u32>> {
    let demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    Ok(demux.active_serial())
}
```

## options

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#options)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn is_strict_sequence_enabled(bytes: &[u8]) -> CodecResult<bool> {
    let demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    Ok(demux.options().strict_sequence())
}
```

## into_inner

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#into_inner)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn recover_reader(bytes: &[u8]) -> CodecResult<SliceReader<'_>> {
    let demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    Ok(demux.into_inner())
}
```

## next_packet

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#next_packet)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, OggPacket, SliceReader};

pub fn collect_all_packets(bytes: &[u8]) -> CodecResult<Vec<OggPacket>> {
    let mut demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    let mut packets = Vec::new();
    while let Some(pkt) = demux.next_packet()? {
        packets.push(pkt);
    }
    Ok(packets)
}
```

## set_audio_start_offset

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#set_audio_start_offset)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn configure_audio_start(
    bytes: &[u8],
    known_audio_offset: u64,
) -> CodecResult<OggDemuxer<SliceReader<'_>>> {
    let mut demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    demux.set_audio_start_offset(known_audio_offset);
    Ok(demux)
}
```

## rewind_to_bos

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#rewind_to_bos)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, OggPacket, SliceReader};

pub fn read_bos_twice(bytes: &[u8]) -> CodecResult<(Option<OggPacket>, Option<OggPacket>)> {
    let mut demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    let first = demux.next_packet()?;
    demux.rewind_to_bos()?;
    let second = demux.next_packet()?;
    Ok((first, second))
}
```

## total_granules

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#total_granules)

```rust
use dotrs_audio_codec::{CodecResult, OggDemuxOptions, OggDemuxer, SliceReader};

pub fn inspect_total_granules(bytes: &[u8]) -> CodecResult<Option<u64>> {
    let mut demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    demux.total_granules()
}
```

## seek_to_granule

[仕様を見る](../../docs/codec_ogg/OggDemuxer.md#seek_to_granule)

```rust
use dotrs_audio_codec::{
    CodecResult, OggDemuxOptions, OggDemuxer, OggPacket, OggSeekResult, SliceReader,
};

pub fn seek_and_read_next(
    bytes: &[u8],
    target_granule: u64,
    preroll_granules: u64,
) -> CodecResult<(OggSeekResult, Option<OggPacket>)> {
    let mut demux = OggDemuxer::open(SliceReader::new(bytes), OggDemuxOptions::new())?;
    let landed = demux.seek_to_granule(target_granule, preroll_granules)?;
    let next_pkt = demux.next_packet()?;
    Ok((landed, next_pkt))
}
```
