[サンプル集トップ](../../index.md) > [synth](../index.md) > SynthSource ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/SynthSource.md)

# SynthSource コード例

## basic_usage

[仕様を見る](../../../docs/synth/types/SynthSource.md)

```rust
use dotrs_audio::synth::{GeneralSynth, SynthError, SynthSource};

fn render_any(source: &mut impl SynthSource, out: &mut [f32]) -> Result<usize, SynthError> {
    source.render_frames_f32(out)
}

fn demo() -> Result<usize, SynthError> {
    let mut synth = GeneralSynth::create(48_000, 1)?;
    let _ = synth.note_on_hz(440.0, 0.8);
    let mut buf = [0.0f32; 64];
    render_any(&mut synth, &mut buf)
}
```
