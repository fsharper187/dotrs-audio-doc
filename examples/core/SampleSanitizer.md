[サンプル集トップ](../index.md) > [core](./index.md) > SampleSanitizer ｜ [仕様リファレンスへ戻る](../../docs/core/SampleSanitizer.md)

# SampleSanitizer コード例

## sanitize_sample_f32

[仕様を見る](../../docs/core/SampleSanitizer.md#sanitize_sample_f32)

`NaN`・`±Inf`・`-0.0` を `+0.0` へ正規化し、`[-1.0, 1.0]` へクランプする例です。

```rust
use dotrs_audio::sanitize_sample_f32;

pub const fn clean_examples() -> (f32, f32, f32, f32, f32) {
    (
        sanitize_sample_f32(f32::NAN),
        sanitize_sample_f32(f32::INFINITY),
        sanitize_sample_f32(-0.0),
        sanitize_sample_f32(1.5),
        sanitize_sample_f32(-2.0),
    )
}
```

## sanitize_samples_f32

[仕様を見る](../../docs/core/SampleSanitizer.md#sanitize_samples_f32)

スライス全体をインプレースでサニタイズする例です。

```rust
use dotrs_audio::sanitize_samples_f32;

pub fn clean_slice(samples: &mut [f32]) {
    sanitize_samples_f32(samples);
}
```
