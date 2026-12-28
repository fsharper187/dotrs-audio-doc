[サンプル集トップ](../../index.md) > [synth](../index.md) > SynthWaveform ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/SynthWaveform.md)

# SynthWaveform コード例

## basic_usage

[仕様を見る](../../../docs/synth/types/SynthWaveform.md)

```rust
use dotrs_audio::synth::{SynthOscillator, SynthWaveform};

fn demo() -> f32 {
    let mut osc = SynthOscillator::new(48_000).with_waveform(SynthWaveform::Saw);
    osc.next_sample()
}
```
