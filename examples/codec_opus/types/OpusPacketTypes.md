[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusPacketTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusPacketTypes.md)

# OpusPacketTypes コード例

各セクションは [OpusPacketTypes 仕様](../../../docs/codec_opus/types/OpusPacketTypes.md) に対応します。

## from_byte

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#from_byte)

```rust
use dotrs_audio_codec::OpusPacketToc;

fn example_toc_from_byte() {
    let toc = OpusPacketToc::from_byte(0xF8);
    let _ = (toc.config, toc.mode, toc.bandwidth, toc.frame_duration);
}
```

## to_byte

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#to_byte)

```rust
use dotrs_audio_codec::OpusPacketToc;

fn example_toc_to_byte() {
    let toc = OpusPacketToc::from_byte(0xFC);
    let _raw = toc.to_byte();
}
```

## encode

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#encode)

```rust
use dotrs_audio_codec::OpusPacketToc;

fn example_toc_encode() {
    let Ok(raw) = OpusPacketToc::encode(31, true, 0) else {
        return;
    };
    let _ = raw;
}
```

## config_from_parts

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#config_from_parts)

```rust
use dotrs_audio_codec::{OpusBandwidth, OpusFrameDuration, OpusMode, OpusPacketToc};

fn example_config_from_parts() {
    let _cfg = OpusPacketToc::config_from_parts(
        OpusMode::CeltOnly,
        OpusBandwidth::Fullband,
        OpusFrameDuration::Ms20,
    );
}
```

## channels

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#channels)

```rust
use dotrs_audio_codec::OpusPacketToc;

fn example_toc_channels() {
    let toc = OpusPacketToc::from_byte(0xFC);
    let _ch = toc.channels();
}
```

## frames

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#frames)

```rust
use dotrs_audio_codec::parse_opus_packet;

fn example_parsed_frames(packet: &[u8]) {
    let Ok(parsed) = parse_opus_packet(packet) else {
        return;
    };
    for frame in parsed.frames() {
        let _len = frame.len();
    }
}
```

## frame_count

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#frame_count)

```rust
use dotrs_audio_codec::parse_opus_packet;

fn example_frame_count(packet: &[u8]) {
    let Ok(parsed) = parse_opus_packet(packet) else {
        return;
    };
    let _count = parsed.frame_count();
}
```

## total_samples_at_48k

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#total_samples_at_48k)

```rust
use dotrs_audio_codec::parse_opus_packet;

fn example_total_samples_48k(packet: &[u8]) {
    let Ok(parsed) = parse_opus_packet(packet) else {
        return;
    };
    let _samples = parsed.total_samples_at_48k();
}
```

## total_samples_at

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md#total_samples_at)

```rust
use dotrs_audio_codec::{parse_opus_packet, OpusSampleRate};

fn example_total_samples_at(packet: &[u8]) {
    let Ok(parsed) = parse_opus_packet(packet) else {
        return;
    };
    let _samples = parsed.total_samples_at(OpusSampleRate::Hz16000);
}
```

## basic_usage

[仕様を見る](../../../docs/codec_opus/types/OpusPacketTypes.md)

```rust
use dotrs_audio_codec::{OpusFrameInfo, OpusPacketToc};

fn example_frame_info_basic(payload: &[u8]) {
    let info = OpusFrameInfo {
        toc: OpusPacketToc::from_byte(0xF8),
        data: payload,
    };
    let _ = (info.toc.channels(), info.data.len());
}
```
