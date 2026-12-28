[サンプル集トップ](../../index.md) > [core](../index.md) > SampleFormat ｜ [仕様リファレンスへ戻る](../../../docs/core/types/SampleFormat.md)

# SampleFormat コード例

## bytes_per_sample

[仕様を見る](../../../docs/core/types/SampleFormat.md#bytes_per_sample)

```rust
use dotrs_audio::SampleFormat;

pub const fn sample_widths() -> (usize, usize) {
    (
        SampleFormat::F32.bytes_per_sample(),
        SampleFormat::I16.bytes_per_sample(),
    )
}
```
