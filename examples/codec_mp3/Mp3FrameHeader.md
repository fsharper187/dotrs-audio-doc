[サンプル集トップ](../index.md) > [codec_mp3](./index.md) > Mp3FrameHeader ｜ [仕様リファレンスへ戻る](../../docs/codec_mp3/Mp3FrameHeader.md)

# Mp3FrameHeader コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## parse_any_layer

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#parse_any_layer)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn inspect_any_layer(header_bytes: &[u8; 4]) -> Option<u8> {
    Mp3FrameHeader::parse_any_layer(header_bytes).map(|hdr| hdr.layer)
}
```

## parse_layer3

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#parse_layer3)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn inspect_layer3(header_bytes: &[u8; 4]) -> Option<(u32, u32, usize)> {
    let hdr = Mp3FrameHeader::parse_layer3(header_bytes)?;
    Some((hdr.bitrate_kbps, hdr.sample_rate, hdr.frame_bytes))
}
```

## side_info_offset

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#side_info_offset)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn get_side_info_offset(hdr: &Mp3FrameHeader) -> usize {
    hdr.side_info_offset()
}
```

## side_info_bytes

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#side_info_bytes)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn get_side_info_len(hdr: &Mp3FrameHeader) -> usize {
    hdr.side_info_bytes()
}
```

## main_data_offset

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#main_data_offset)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn get_main_data_offset(hdr: &Mp3FrameHeader) -> usize {
    hdr.main_data_offset()
}
```

## main_data_bytes

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#main_data_bytes)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn get_main_data_len(hdr: &Mp3FrameHeader) -> usize {
    hdr.main_data_bytes()
}
```

## samples_per_frame

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#samples_per_frame)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn get_frame_samples(hdr: &Mp3FrameHeader) -> u32 {
    hdr.samples_per_frame()
}
```

## channels

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#channels)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn get_channels(hdr: &Mp3FrameHeader) -> u16 {
    hdr.channels()
}
```

## ms_stereo

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#ms_stereo)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn uses_ms_stereo(hdr: &Mp3FrameHeader) -> bool {
    hdr.ms_stereo()
}
```

## intensity_stereo

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#intensity_stereo)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn uses_intensity_stereo(hdr: &Mp3FrameHeader) -> bool {
    hdr.intensity_stereo()
}
```

## is_compatible_stream

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#is_compatible_stream)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn same_stream_format(first: &Mp3FrameHeader, second: &Mp3FrameHeader) -> bool {
    first.is_compatible_stream(second)
}
```

## is_compatible_audio

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#is_compatible_audio)

```rust
use dotrs_audio_codec::Mp3FrameHeader;

fn same_audio_format(first: &Mp3FrameHeader, second: &Mp3FrameHeader) -> bool {
    first.is_compatible_audio(second)
}
```

## compute_frame_crc16

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#compute_frame_crc16)

```rust
use dotrs_audio_codec::compute_frame_crc16;

fn verify_crc16(header_b2_b3: [u8; 2], side_info: &[u8], expected: u16) -> bool {
    compute_frame_crc16(header_b2_b3, side_info) == expected
}
```

## find_first_sync_in_slice

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#find_first_sync_in_slice)

```rust
use dotrs_audio_codec::{CodecResult, Mp3FrameHeader, find_first_sync_in_slice};

fn locate_first_frame(data: &[u8]) -> CodecResult<(usize, Mp3FrameHeader)> {
    find_first_sync_in_slice(data, 0, data.len(), 65_536)
}
```

## is_trailing_tag_prefix

[仕様を見る](../../docs/codec_mp3/Mp3FrameHeader.md#is_trailing_tag_prefix)

```rust
use dotrs_audio_codec::is_trailing_tag_prefix;

fn starts_with_tag(bytes: &[u8]) -> bool {
    is_trailing_tag_prefix(bytes)
}
```
