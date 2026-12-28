[サンプル集トップ](../../index.md) > [mixer](../index.md) > PanLaw ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/PanLaw.md)

# PanLaw コード例

## stereo_pan_gains

[仕様を見る](../../../docs/mixer/types/PanLaw.md#stereo_pan_gains)

定電力パンと線形パンの左右ゲインを比較し、モノラルサンプルをステレオへ定位する例です。

```rust
use dotrs_audio::{PanLaw, stereo_pan_gains};

pub fn pan_mono_sample(sample: f32, pan: f32, linear: bool) -> (f32, f32) {
    let law = if linear {
        PanLaw::Linear
    } else {
        PanLaw::ConstantPower
    };
    let (left_gain, right_gain) = stereo_pan_gains(pan, law);
    (sample * left_gain, sample * right_gain)
}

pub fn center_comparison() -> ((f32, f32), (f32, f32)) {
    let cp = stereo_pan_gains(0.0f32, PanLaw::ConstantPower);
    let lin = stereo_pan_gains(0.0f32, PanLaw::Linear);
    (cp, lin)
}
```
