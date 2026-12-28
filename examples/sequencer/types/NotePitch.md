[サンプル集トップ](../../index.md) > [sequencer](../index.md) > NotePitch ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/NotePitch.md)

# NotePitch コード例

## basic_usage

[仕様を見る](../../../docs/sequencer/types/NotePitch.md)

```rust
use dotrs_audio::NotePitch;

pub const fn sample_pitches() -> [NotePitch; 4] {
    [
        NotePitch::Midi(69),
        NotePitch::FreqHz(440.0f32),
        NotePitch::NoisePeriod {
            period_index: 4,
            short_mode: true,
        },
        NotePitch::DpcmTrigger {
            preset_id: 0,
            rate_index: 12,
            delta_start: 64,
        },
    ]
}
```
