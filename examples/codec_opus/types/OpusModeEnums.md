[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusModeEnums ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusModeEnums.md)

# OpusModeEnums コード例

各セクションは [OpusModeEnums 仕様](../../../docs/codec_opus/types/OpusModeEnums.md) に対応します。

## silk_internal_khz

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#silk_internal_khz)

```rust
use dotrs_audio_codec::OpusBandwidth;

fn example_silk_internal_khz() {
    let _khz = OpusBandwidth::Wideband.silk_internal_khz();
}
```

## celt_end_band

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#celt_end_band)

```rust
use dotrs_audio_codec::OpusBandwidth;

fn example_celt_end_band() {
    let _end_band = OpusBandwidth::Fullband.celt_end_band();
}
```

## rank

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#rank)

```rust
use dotrs_audio_codec::OpusBandwidth;

fn example_rank() {
    let _r = OpusBandwidth::SuperWideband.rank();
}
```

## samples_at_48k

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#samples_at_48k)

```rust
use dotrs_audio_codec::OpusFrameDuration;

fn example_samples_at_48k() {
    let _n = OpusFrameDuration::Ms20.samples_at_48k();
}
```

## samples_at

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#samples_at)

```rust
use dotrs_audio_codec::{OpusFrameDuration, OpusSampleRate};

fn example_samples_at() {
    let _n = OpusFrameDuration::Ms20.samples_at(OpusSampleRate::Hz24000);
}
```

## celt_lm

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#celt_lm)

```rust
use dotrs_audio_codec::OpusFrameDuration;

fn example_celt_lm() {
    let _lm = OpusFrameDuration::Ms10.celt_lm();
}
```

## silk_frames_and_subframes

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#silk_frames_and_subframes)

```rust
use dotrs_audio_codec::OpusFrameDuration;

fn example_silk_frames_and_subframes() {
    let _pair = OpusFrameDuration::Ms60.silk_frames_and_subframes();
}
```

## basic_usage

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md)

```rust
use dotrs_audio_codec::OpusMode;

fn describe_mode(mode: OpusMode) -> &'static str {
    match mode {
        OpusMode::SilkOnly => "SILK",
        OpusMode::Hybrid => "Hybrid",
        OpusMode::CeltOnly => "CELT",
    }
}
```

## from_hz

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#from_hz)

```rust
use dotrs_audio_codec::OpusSampleRate;

fn example_from_hz() {
    let _rate = OpusSampleRate::from_hz(48_000);
}
```

## as_hz

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#as_hz)

```rust
use dotrs_audio_codec::OpusSampleRate;

fn example_as_hz() {
    let _hz = OpusSampleRate::Hz16000.as_hz();
}
```

## celt_downsample_factor

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#celt_downsample_factor)

```rust
use dotrs_audio_codec::OpusSampleRate;

fn example_downsample_factor() {
    let _d = OpusSampleRate::Hz24000.celt_downsample_factor();
}
```

## samples_per_2_5ms

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#samples_per_2_5ms)

```rust
use dotrs_audio_codec::OpusSampleRate;

fn example_samples_per_2_5ms() {
    let _s = OpusSampleRate::Hz48000.samples_per_2_5ms();
}
```

## is_valid_frame_samples

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#is_valid_frame_samples)

```rust
use dotrs_audio_codec::OpusSampleRate;

fn example_is_valid_frame() {
    let _ok = OpusSampleRate::Hz48000.is_valid_frame_samples(960);
}
```

## is_valid_packet_samples

[仕様を見る](../../../docs/codec_opus/types/OpusModeEnums.md#is_valid_packet_samples)

```rust
use dotrs_audio_codec::OpusSampleRate;

fn example_is_valid_packet() {
    let _ok = OpusSampleRate::Hz48000.is_valid_packet_samples(5_760);
}
```
