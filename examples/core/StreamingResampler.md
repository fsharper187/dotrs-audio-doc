[サンプル集トップ](../index.md) > [core](./index.md) > StreamingResampler ｜ [仕様リファレンスへ戻る](../../docs/core/StreamingResampler.md)

# StreamingResampler コード例

## create

[仕様を見る](../../docs/core/StreamingResampler.md#create)

```rust
use dotrs_audio::{AudioError, StreamingResampler};

pub fn make_resampler() -> Result<StreamingResampler, AudioError> {
    StreamingResampler::create(44_100, 48_000, 2)
}
```

## create_with_quota

[仕様を見る](../../docs/core/StreamingResampler.md#create_with_quota)

```rust
use dotrs_audio::{AudioError, AudioQuota, StreamingResampler};

pub fn make_resampler_with_quota() -> Result<StreamingResampler, AudioError> {
    let quota = AudioQuota::new()
        .with_max_sample_rate(96_000)
        .with_max_channels(2);
    StreamingResampler::create_with_quota(44_100, 48_000, 2, &quota)
}
```

## is_passthrough

[仕様を見る](../../docs/core/StreamingResampler.md#is_passthrough)

```rust
use dotrs_audio::{AudioError, StreamingResampler};

pub fn check_passthrough() -> Result<bool, AudioError> {
    let resampler = StreamingResampler::create(48_000, 48_000, 2)?;
    Ok(resampler.is_passthrough())
}
```

## reset

[仕様を見る](../../docs/core/StreamingResampler.md#reset)

```rust
use dotrs_audio::{AudioError, StreamingResampler};

pub fn reset_state() -> Result<(), AudioError> {
    let mut resampler = StreamingResampler::create(44_100, 48_000, 2)?;
    let mut out = [0.0f32; 2];
    let _ok = resampler.next_frame(&mut out, |dst| {
        for slot in dst.iter_mut() {
            *slot = 0.25;
        }
        true
    });
    resampler.reset();
    Ok(())
}
```

## next_frame

[仕様を見る](../../docs/core/StreamingResampler.md#next_frame)

添字を使わず `chunks_exact(2)` とイテレータで入力フレームを供給する例です。

```rust
use dotrs_audio::{AudioError, StreamingResampler};

pub fn resample_one_frame(src_interleaved: &[f32]) -> Result<(bool, [f32; 2]), AudioError> {
    let mut resampler = StreamingResampler::create(44_100, 48_000, 2)?;
    let mut frames = src_interleaved.chunks_exact(2);
    let mut out = [0.0f32; 2];
    let produced = resampler.next_frame(&mut out, |dst| {
        let Some(frame) = frames.next() else {
            return false;
        };
        for (slot, &sample) in dst.iter_mut().zip(frame.iter()) {
            *slot = sample;
        }
        true
    });
    Ok((produced, out))
}
```

## map_frame_channels

[仕様を見る](../../docs/core/StreamingResampler.md#map_frame_channels)

モノラルからステレオへの複製と、ステレオからモノラルへの平均ダウンミックスを行う例です。

```rust
use dotrs_audio::map_frame_channels;

pub fn convert_channel_layouts() -> ([f32; 2], [f32; 1]) {
    let mono = [0.6f32];
    let mut stereo = [0.0f32; 2];
    map_frame_channels(&mono, &mut stereo);

    let pair = [0.2f32, 0.8];
    let mut downmixed = [0.0f32; 1];
    map_frame_channels(&pair, &mut downmixed);
    (stereo, downmixed)
}
```
