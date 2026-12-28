[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > BmffBoxTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/BmffBoxTypes.md)

# `BmffBoxTypes` コード例

[仕様を見る](../../../docs/codec_alac/types/BmffBoxTypes.md)

## basic_usage

```rust
use dotrs_audio_codec::{BmffBoxHeader, ElstEntry, StscEntry, SttsEntry};

pub const fn build_sample_entries() -> (BmffBoxHeader, ElstEntry, StscEntry, SttsEntry) {
    let header = BmffBoxHeader {
        box_type: *b"ftyp",
        start: 0,
        payload_start: 8,
        end: 28,
    };
    let elst = ElstEntry {
        segment_duration: 48_000,
        media_time: 0,
    };
    let stsc = StscEntry {
        first_chunk: 1,
        samples_per_chunk: 1,
        sample_description_index: 1,
    };
    let stts = SttsEntry {
        sample_count: 1,
        sample_delta: 4_096,
    };
    (header, elst, stsc, stts)
}
```
