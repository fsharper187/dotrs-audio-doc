[サンプル集トップ](../../index.md) > [synth](../index.md) > VoiceModes ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/VoiceModes.md)

# VoiceModes コード例

## basic_usage

[仕様を見る](../../../docs/synth/types/VoiceModes.md)

```rust
use dotrs_audio::synth::{NoiseMode, NoiseVoice, PulseDuty, PulseVoice, SynthError};

fn demo() -> Result<f32, SynthError> {
    let mut pulse = PulseVoice::create(48_000)?;
    pulse.set_duty(PulseDuty::Duty25);

    let mut noise = NoiseVoice::create(48_000)?;
    noise.set_mode(NoiseMode::Short);

    Ok(pulse.duty().ratio())
}
```
