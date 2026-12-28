[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusConstants ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusConstants.md)

# OpusConstants コード例

各セクションは [OpusConstants 仕様](../../docs/codec_opus/OpusConstants.md) の同名定数見出しに対応します。

## OPUS_DEFAULT_MONO_BITRATE_BPS

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_default_mono_bitrate_bps)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OPUS_DEFAULT_MONO_BITRATE_BPS};

fn example_default_mono_bitrate() {
    let opts = OpusEncodeOptions::new().with_bitrate_bps(OPUS_DEFAULT_MONO_BITRATE_BPS);
    let _bps = opts.bitrate_bps;
}
```

## OPUS_DEFAULT_PRESKIP_48K

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_default_preskip_48k)

```rust
use dotrs_audio_codec::OPUS_DEFAULT_PRESKIP_48K;

fn example_default_preskip() {
    let _delay_samples = OPUS_DEFAULT_PRESKIP_48K;
}
```

## OPUS_DEFAULT_SAMPLE_RATE

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_default_sample_rate)

```rust
use dotrs_audio_codec::OPUS_DEFAULT_SAMPLE_RATE;

fn example_default_sample_rate() {
    let _hz = OPUS_DEFAULT_SAMPLE_RATE;
}
```

## OPUS_DEFAULT_STEREO_BITRATE_BPS

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_default_stereo_bitrate_bps)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OPUS_DEFAULT_STEREO_BITRATE_BPS};

fn example_default_stereo_bitrate() {
    let opts = OpusEncodeOptions::new().with_bitrate_bps(OPUS_DEFAULT_STEREO_BITRATE_BPS);
    let _bps = opts.bitrate_bps;
}
```

## OPUS_DEFAULT_VENDOR_STRING

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_default_vendor_string)

```rust
use dotrs_audio_codec::OPUS_DEFAULT_VENDOR_STRING;

fn example_default_vendor() {
    let _vendor: &str = OPUS_DEFAULT_VENDOR_STRING;
}
```

## OPUS_HEAD_MAGIC

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_head_magic)

```rust
use dotrs_audio_codec::OPUS_HEAD_MAGIC;

fn example_head_magic(packet: &[u8]) -> bool {
    packet.get(..8) == Some(OPUS_HEAD_MAGIC.as_slice())
}
```

## OPUS_HEAD_MIN_BYTES

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_head_min_bytes)

```rust
use dotrs_audio_codec::OPUS_HEAD_MIN_BYTES;

fn example_head_min_bytes(packet: &[u8]) -> bool {
    packet.len() >= OPUS_HEAD_MIN_BYTES
}
```

## OPUS_LOWDELAY_PRESKIP_48K

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_lowdelay_preskip_48k)

```rust
use dotrs_audio_codec::OPUS_LOWDELAY_PRESKIP_48K;

fn example_lowdelay_preskip() {
    let _delay_samples = OPUS_LOWDELAY_PRESKIP_48K;
}
```

## OPUS_MAX_BITRATE_BPS

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_max_bitrate_bps)

```rust
use dotrs_audio_codec::OPUS_MAX_BITRATE_BPS;

fn example_max_bitrate(bps: u32) -> u32 {
    bps.min(OPUS_MAX_BITRATE_BPS)
}
```

## OPUS_MAX_FRAME_SAMPLES_48K

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_max_frame_samples_48k)

```rust
use dotrs_audio_codec::OPUS_MAX_FRAME_SAMPLES_48K;

fn example_max_frame_samples() {
    let _buf = vec![0.0f32; OPUS_MAX_FRAME_SAMPLES_48K];
}
```

## OPUS_MAX_FRAMES_PER_PACKET

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_max_frames_per_packet)

```rust
use dotrs_audio_codec::OPUS_MAX_FRAMES_PER_PACKET;

fn example_max_frames_per_packet(frame_count: usize) -> bool {
    frame_count <= OPUS_MAX_FRAMES_PER_PACKET
}
```

## OPUS_MAX_PACKET_SAMPLES_48K

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_max_packet_samples_48k)

```rust
use dotrs_audio_codec::OPUS_MAX_PACKET_SAMPLES_48K;

fn example_max_packet_samples() {
    let _buf = vec![0.0f32; OPUS_MAX_PACKET_SAMPLES_48K];
}
```

## OPUS_MIN_BITRATE_BPS

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_min_bitrate_bps)

```rust
use dotrs_audio_codec::OPUS_MIN_BITRATE_BPS;

fn example_min_bitrate(bps: u32) -> u32 {
    bps.max(OPUS_MIN_BITRATE_BPS)
}
```

## OPUS_PREROLL_SAMPLES_48K

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_preroll_samples_48k)

```rust
use dotrs_audio_codec::OPUS_PREROLL_SAMPLES_48K;

fn example_preroll_start(target_frame: u64) -> u64 {
    target_frame.saturating_sub(OPUS_PREROLL_SAMPLES_48K)
}
```

## OPUS_TAGS_MAGIC

[仕様を見る](../../docs/codec_opus/OpusConstants.md#opus_tags_magic)

```rust
use dotrs_audio_codec::OPUS_TAGS_MAGIC;

fn example_tags_magic(packet: &[u8]) -> bool {
    packet.get(..8) == Some(OPUS_TAGS_MAGIC.as_slice())
}
```
