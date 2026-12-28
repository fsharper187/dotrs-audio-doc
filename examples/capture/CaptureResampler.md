[サンプル集トップ](../index.md) > [capture](./index.md) > CaptureResampler ｜ [仕様リファレンスへ戻る](../../docs/capture/CaptureResampler.md)

# `CaptureResampler` コード例

## create

[仕様を見る](../../docs/capture/CaptureResampler.md#create)

44.1 kHz ステレオ入力を 48 kHz ステレオ出力へ変換する Push 型リサンプラを構築する例です。

```rust
use dotrs_audio::{AudioError, CaptureResampler};

fn create_resampler() -> Result<CaptureResampler, AudioError> {
    CaptureResampler::create(44_100, 48_000, 2)
}
```

## create_with_quota

[仕様を見る](../../docs/capture/CaptureResampler.md#create_with_quota)

```rust
use dotrs_audio::{AudioError, AudioQuota, CaptureResampler};

fn create_with_custom_quota() -> Result<CaptureResampler, AudioError> {
    let quota = AudioQuota::new();
    CaptureResampler::create_with_quota(48_000, 16_000, 1, &quota)
}
```

## is_passthrough

[仕様を見る](../../docs/capture/CaptureResampler.md#is_passthrough)

```rust
use dotrs_audio::{AudioError, CaptureResampler};

fn check_passthrough() -> Result<bool, AudioError> {
    let resampler = CaptureResampler::create(48_000, 48_000, 2)?;
    Ok(resampler.is_passthrough())
}
```

## reset

[仕様を見る](../../docs/capture/CaptureResampler.md#reset)

```rust
use dotrs_audio::{AudioError, CaptureResampler};

fn reset_state() -> Result<(), AudioError> {
    let mut resampler = CaptureResampler::create(44_100, 48_000, 1)?;
    resampler.push_frame(&[0.5_f32], |_frame| {});
    resampler.reset();
    Ok(())
}
```

## push_frame

[仕様を見る](../../docs/capture/CaptureResampler.md#push_frame)

1 フレームずつ Push し、補間された出力フレーム数を数える例です。

```rust
use dotrs_audio::{AudioError, CaptureResampler};

fn push_frames_example() -> Result<usize, AudioError> {
    let mut resampler = CaptureResampler::create(44_100, 48_000, 2)?;
    let input = [0.25_f32, -0.25_f32, 0.5_f32, -0.5_f32, 0.75_f32, -0.75_f32];
    let mut emitted_frames = 0usize;

    for frame in input.chunks_exact(2) {
        resampler.push_frame(frame, |out_frame| {
            if let Some(first) = out_frame.first() {
                let _ = *first;
            }
            emitted_frames = emitted_frames.saturating_add(1);
        });
    }
    Ok(emitted_frames)
}
```
