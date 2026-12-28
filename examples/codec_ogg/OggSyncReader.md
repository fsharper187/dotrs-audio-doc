[サンプル集トップ](../index.md) > [codec_ogg](./index.md) > OggSyncReader ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/OggSyncReader.md)

# OggSyncReader コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#new)

```rust
use dotrs_audio_codec::{OggSyncReader, SliceReader};

pub fn create_sync_reader(bytes: &[u8]) -> OggSyncReader<SliceReader<'_>> {
    OggSyncReader::new(SliceReader::new(bytes))
}
```

## logical_offset

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#logical_offset)

```rust
use dotrs_audio_codec::{CodecResult, OggSyncReader, SliceReader};

pub fn offset_after_first_page(bytes: &[u8]) -> CodecResult<u64> {
    let mut sync = OggSyncReader::new(SliceReader::new(bytes));
    let _ = sync.read_next_page(true, 65_536, true, true)?;
    Ok(sync.logical_offset())
}
```

## reset_at

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#reset_at)

```rust
use dotrs_audio_codec::{CodecResult, CodecSeek, OggPage, OggSyncReader, SliceReader};

pub fn restart_from_offset(bytes: &[u8], offset: u64) -> CodecResult<Option<OggPage>> {
    let mut sync = OggSyncReader::new(SliceReader::new(bytes));
    let _ = sync.inner_mut().seek_abs(offset)?;
    sync.reset_at(offset);
    sync.read_next_page(true, 65_536, true, true)
}
```

## inner_mut

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#inner_mut)

```rust
use dotrs_audio_codec::{CodecResult, CodecSeek, OggSyncReader, SliceReader};

pub fn seek_inner_to_start(sync: &mut OggSyncReader<SliceReader<'_>>) -> CodecResult<u64> {
    let pos = sync.inner_mut().seek_abs(0)?;
    sync.reset_at(pos);
    Ok(pos)
}
```

## into_inner

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#into_inner)

```rust
use dotrs_audio_codec::{OggSyncReader, SliceReader};

pub fn take_inner_reader(sync: OggSyncReader<SliceReader<'_>>) -> SliceReader<'_> {
    sync.into_inner()
}
```

## read_next_page

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#read_next_page)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggPage, OggSyncReader, SliceReader};

pub fn read_all_valid_pages(bytes: &[u8]) -> CodecResult<Vec<OggPage>> {
    let mut sync = OggSyncReader::new(SliceReader::new(bytes));
    let mut pages = Vec::new();
    while let Some(page) = sync.read_next_page(true, 1_048_576, true, false)? {
        pages.push(page);
    }
    Ok(pages)
}
```

## sync_next_page

[仕様を見る](../../docs/codec_ogg/OggSyncReader.md#sync_next_page)

```rust
use dotrs_audio_codec::{CodecResult, OggPage, SliceReader, sync_next_page};

pub fn find_first_page(bytes: &[u8]) -> CodecResult<Option<OggPage>> {
    let mut reader = SliceReader::new(bytes);
    sync_next_page(&mut reader, 65_536, true)
}
```
