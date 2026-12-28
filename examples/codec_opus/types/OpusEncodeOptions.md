[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusEncodeOptions.md)

# OpusEncodeOptions コード例

各セクションは [OpusEncodeOptions 仕様](../../../docs/codec_opus/types/OpusEncodeOptions.md) の同名アンカーに対応します。

## opusencodeoptions_new

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_new)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_new() {
    let opts = OpusEncodeOptions::new();
    let _c = opts.complexity;
}
```

## opusencodeoptions_with_application

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_application)

```rust
use dotrs_audio_codec::{OpusApplication, OpusEncodeOptions};

fn example_pkt_app() {
    let _opts = OpusEncodeOptions::new().with_application(OpusApplication::Voip);
}
```

## opusencodeoptions_with_mode_policy

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_mode_policy)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusModePolicy};

fn example_pkt_mode_policy() {
    let _opts = OpusEncodeOptions::new().with_mode_policy(OpusModePolicy::ForceCelt);
}
```

## opusencodeoptions_with_bitrate_mode

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_bitrate_mode)

```rust
use dotrs_audio_codec::{OpusBitrateMode, OpusEncodeOptions};

fn example_pkt_bitrate_mode() {
    let _opts = OpusEncodeOptions::new().with_bitrate_mode(OpusBitrateMode::Cbr);
}
```

## opusencodeoptions_with_bitrate_bps

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_bitrate_bps)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_bitrate_bps() {
    let _opts = OpusEncodeOptions::new().with_bitrate_bps(96_000);
}
```

## opusencodeoptions_with_max_bandwidth

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_max_bandwidth)

```rust
use dotrs_audio_codec::{OpusBandwidth, OpusEncodeOptions};

fn example_pkt_max_bandwidth() {
    let _opts = OpusEncodeOptions::new().with_max_bandwidth(Some(OpusBandwidth::SuperWideband));
}
```

## opusencodeoptions_with_frame_duration

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_frame_duration)

```rust
use dotrs_audio_codec::{OpusEncodeOptions, OpusFrameDuration};

fn example_pkt_frame_duration() {
    let _opts = OpusEncodeOptions::new().with_frame_duration(OpusFrameDuration::Ms10);
}
```

## opusencodeoptions_with_complexity

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_complexity)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_complexity() {
    let _opts = OpusEncodeOptions::new().with_complexity(8);
}
```

## opusencodeoptions_with_inband_fec

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_inband_fec)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_inband_fec() {
    let _opts = OpusEncodeOptions::new()
        .with_inband_fec(true)
        .with_packet_loss_perc(10);
}
```

## opusencodeoptions_with_packet_loss_perc

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_packet_loss_perc)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_loss_perc() {
    let _opts = OpusEncodeOptions::new().with_packet_loss_perc(5);
}
```

## opusencodeoptions_with_dtx

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_dtx)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_dtx() {
    let _opts = OpusEncodeOptions::new().with_dtx(true);
}
```

## opusencodeoptions_resolve_bitrate_bps

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_resolve_bitrate_bps)

```rust
use dotrs_audio_codec::OpusEncodeOptions;

fn example_pkt_resolve() {
    let opts = OpusEncodeOptions::new();
    let Ok(bps) = opts.resolve_bitrate_bps(2) else {
        return;
    };
    let _ = bps;
}
```

## opusencodeoptions_recommended_pre_skip_48k

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_recommended_pre_skip_48k)

```rust
use dotrs_audio_codec::{OpusApplication, OpusEncodeOptions};

fn example_pkt_preskip() {
    let opts = OpusEncodeOptions::new().with_application(OpusApplication::LowDelay);
    let _pre_skip = opts.recommended_pre_skip_48k();
}
```

## oggopusencodeoptions_new

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_new)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_new() {
    let opts = OggOpusEncodeOptions::new();
    let _gain = opts.output_gain_q8;
}
```

## oggopusencodeoptions_with_packet_options

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_packet_options)

```rust
use dotrs_audio_codec::{OggOpusEncodeOptions, OpusEncodeOptions};

fn example_ogg_pkt_opts() {
    let pkt = OpusEncodeOptions::new().with_bitrate_bps(64_000);
    let _opts = OggOpusEncodeOptions::new().with_packet_options(pkt);
}
```

## oggopusencodeoptions_with_output_gain_q8

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_output_gain_q8)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_gain() {
    let _opts = OggOpusEncodeOptions::new().with_output_gain_q8(256);
}
```

## oggopusencodeoptions_with_serial_number

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_serial_number)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_serial() {
    let _opts = OggOpusEncodeOptions::new().with_serial_number(0x1234_5678);
}
```

## oggopusencodeoptions_with_vendor

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_vendor)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_vendor() {
    let _opts = OggOpusEncodeOptions::new().with_vendor("dotrs-audio-example");
}
```

## oggopusencodeoptions_with_comment

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_comment)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_comment() {
    let _opts = OggOpusEncodeOptions::new()
        .with_comment("TITLE", "Sample")
        .with_comment("ARTIST", "Author");
}
```

## oggopusencodeoptions_with_loop_start

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_loop_start)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_loop_start() {
    let _opts = OggOpusEncodeOptions::new().with_loop_start(4_800);
}
```

## oggopusencodeoptions_with_loop_length

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_loop_length)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_loop_length() {
    let _opts = OggOpusEncodeOptions::new()
        .with_loop_start(4_800)
        .with_loop_length(48_000);
}
```

## oggopusencodeoptions_with_loop_end

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_loop_end)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_loop_end() {
    let _opts = OggOpusEncodeOptions::new()
        .with_loop_start(4_800)
        .with_loop_end(52_800);
}
```

## oggopusencodeoptions_with_mapping_family_override

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_mapping_family_override)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_family() {
    let _opts = OggOpusEncodeOptions::new().with_mapping_family_override(0);
}
```

## oggopusencodeoptions_with_max_page_payload_bytes

[仕様を見る](../../../docs/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_max_page_payload_bytes)

```rust
use dotrs_audio_codec::OggOpusEncodeOptions;

fn example_ogg_max_page_payload() {
    let _opts = OggOpusEncodeOptions::new().with_max_page_payload_bytes(16_384);
}
```
