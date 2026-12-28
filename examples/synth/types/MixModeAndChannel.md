[サンプル集トップ](../../index.md) > [synth](../index.md) > MixModeAndChannel ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/MixModeAndChannel.md)

# MixModeAndChannel コード例

## basic_usage

[仕様を見る](../../../docs/synth/types/MixModeAndChannel.md)

```rust
use dotrs_audio::synth::{ChiptuneSynth, MixMode, SynthChannel, SynthError};

fn demo() -> Result<usize, SynthError> {
    let mut synth = ChiptuneSynth::create(48_000, 2)?;
    synth.set_mix_mode(MixMode::AuthenticNonlinear);
    for ch in SynthChannel::ALL {
        synth.set_channel_gain(ch, 0.9);
    }
    Ok(SynthChannel::ALL.len())
}
```
