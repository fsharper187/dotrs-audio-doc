[サンプル集トップ](../index.md) > [core](./index.md) > PcmFormat ｜ [仕様リファレンスへ戻る](../../docs/core/PcmFormat.md)

# PcmFormat コード例

## create

[仕様を見る](../../docs/core/PcmFormat.md#create)

既定クォータで 48 kHz・2 チャンネル・`F32` のフォーマットを生成し、フレームバイト数を算出する例です。

```rust
use dotrs_audio::{AudioError, PcmFormat, SampleFormat};

pub fn build_default_format() -> Result<usize, AudioError> {
    let fmt = PcmFormat::create(48_000, 2, SampleFormat::F32)?;
    fmt.bytes_per_frame()
}
```

## create_with_quota

[仕様を見る](../../docs/core/PcmFormat.md#create_with_quota)

カスタムクォータで上限を 96 kHz・2 チャンネルに絞って検証する例です。

```rust
use dotrs_audio::{AudioError, AudioQuota, PcmFormat, SampleFormat};

pub fn build_with_custom_quota() -> Result<PcmFormat, AudioError> {
    let quota = AudioQuota::new()
        .with_max_sample_rate(96_000)
        .with_max_channels(2);
    PcmFormat::create_with_quota(96_000, 2, SampleFormat::I16, &quota)
}
```

## stereo_48k_f32

[仕様を見る](../../docs/core/PcmFormat.md#stereo_48k_f32)

```rust
use dotrs_audio::PcmFormat;

pub const DEFAULT_FMT: PcmFormat = PcmFormat::stereo_48k_f32();
```

## stereo_44k1_f32

[仕様を見る](../../docs/core/PcmFormat.md#stereo_44k1_f32)

```rust
use dotrs_audio::PcmFormat;

pub const CD_STEREO_F32: PcmFormat = PcmFormat::stereo_44k1_f32();
```

## mono_44k1_f32

[仕様を見る](../../docs/core/PcmFormat.md#mono_44k1_f32)

```rust
use dotrs_audio::PcmFormat;

pub const MONO_F32: PcmFormat = PcmFormat::mono_44k1_f32();
```

## stereo_48k_i16

[仕様を見る](../../docs/core/PcmFormat.md#stereo_48k_i16)

```rust
use dotrs_audio::PcmFormat;

pub const STEREO_I16: PcmFormat = PcmFormat::stereo_48k_i16();
```

## sample_rate

[仕様を見る](../../docs/core/PcmFormat.md#sample_rate)

```rust
use dotrs_audio::PcmFormat;

pub const fn read_rate() -> u32 {
    let fmt = PcmFormat::stereo_48k_f32();
    fmt.sample_rate()
}
```

## channels

[仕様を見る](../../docs/core/PcmFormat.md#channels)

```rust
use dotrs_audio::PcmFormat;

pub const fn read_channels() -> u16 {
    let fmt = PcmFormat::mono_44k1_f32();
    fmt.channels()
}
```

## sample_format

[仕様を見る](../../docs/core/PcmFormat.md#sample_format)

```rust
use dotrs_audio::{PcmFormat, SampleFormat};

pub const fn read_sample_format() -> SampleFormat {
    let fmt = PcmFormat::stereo_48k_i16();
    fmt.sample_format()
}
```

## bytes_per_frame

[仕様を見る](../../docs/core/PcmFormat.md#bytes_per_frame)

```rust
use dotrs_audio::{AudioError, PcmFormat};

pub const fn stereo_f32_frame_bytes() -> Result<usize, AudioError> {
    let fmt = PcmFormat::stereo_48k_f32();
    fmt.bytes_per_frame()
}
```

## sample_i16_to_f32

[仕様を見る](../../docs/core/PcmFormat.md#sample_i16_to_f32)

```rust
use dotrs_audio::sample_i16_to_f32;

pub const fn convert_min_mid_zero() -> (f32, f32, f32) {
    (
        sample_i16_to_f32(i16::MIN),
        sample_i16_to_f32(0),
        sample_i16_to_f32(i16::MAX),
    )
}
```

## sample_f32_to_i16

[仕様を見る](../../docs/core/PcmFormat.md#sample_f32_to_i16)

異常値（`NaN`・`+Inf`）が無音 `0` になり、範囲外が飽和する例です。

```rust
use dotrs_audio::sample_f32_to_i16;

pub const fn convert_with_safety() -> (i16, i16, i16, i16) {
    (
        sample_f32_to_i16(f32::NAN),
        sample_f32_to_i16(f32::INFINITY),
        sample_f32_to_i16(-1.5),
        sample_f32_to_i16(0.5),
    )
}
```
