[サンプル集トップ](../../index.md) > [mixer](../index.md) > MixerBus ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/MixerBus.md)

# MixerBus コード例

## basic_usage

[仕様を見る](../../../docs/mixer/types/MixerBus.md)

全 4 バスを走査し、既定バス識別子と各バスの役割に応じた初期ゲインを決定する例です。

```rust
use dotrs_audio::{AudioMixer, MixerBus};

pub fn apply_default_bus_gains(mixer: &mut AudioMixer) {
    let default_bus = MixerBus::default();
    let _is_sfx = default_bus == MixerBus::Sfx;

    for bus in MixerBus::ALL {
        let gain = match bus {
            MixerBus::Master => 1.0f32,
            MixerBus::Bgm => 0.70f32,
            MixerBus::Sfx => 0.90f32,
            MixerBus::Ui => 0.80f32,
        };
        mixer.set_bus_gain(bus, gain);
    }
}
```
