[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacMetadataTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacMetadataTypes.md)

# FlacMetadataTypes コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## basic_usage

[仕様を見る](../../../docs/codec_flac/types/FlacMetadataTypes.md)

```rust
use dotrs_audio_codec::FlacSeekPoint;

pub const fn make_seek_point() -> FlacSeekPoint {
    FlacSeekPoint {
        sample_number: 4_096,
        stream_offset: 2_048,
        frame_samples: 4_096,
    }
}
```

## get_first

[仕様を見る](../../../docs/codec_flac/types/FlacMetadataTypes.md#get_first)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs_audio_codec::FlacVorbisComments;

pub fn find_artist() -> Option<String> {
    let tags = FlacVorbisComments {
        vendor: String::from("dotrs-audio 0.1.4"),
        comments: vec![String::from("ARTIST=SampleArtist"), String::from("TITLE=Tone")],
    };
    tags.get_first("artist").map(String::from)
}
```
