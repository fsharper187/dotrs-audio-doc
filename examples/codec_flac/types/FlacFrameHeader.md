[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacFrameHeader ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacFrameHeader.md)

# FlacFrameHeader コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## basic_usage

[仕様を見る](../../../docs/codec_flac/types/FlacFrameHeader.md)

```rust
use dotrs_audio_codec::{FlacChannelAssignment, FlacFrameHeader, FlacFrameIndexEntry};

pub const fn sample_frame_metadata() -> (FlacFrameHeader, FlacFrameIndexEntry) {
    let header = FlacFrameHeader {
        variable_block_size: false,
        block_size: 4_096,
        sample_rate: 44_100,
        channel_assignment: FlacChannelAssignment::MidSide,
        bits_per_sample: 16,
        start_sample: 0,
        crc8: 0,
    };
    let entry = FlacFrameIndexEntry {
        sample_number: 4_096,
        byte_offset: 1_024,
    };
    (header, entry)
}
```
