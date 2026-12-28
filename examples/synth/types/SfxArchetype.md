[サンプル集トップ](../../index.md) > [synth](../index.md) > SfxArchetype ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/SfxArchetype.md)

# SfxArchetype コード例

## basic_usage

[仕様を見る](../../../docs/synth/types/SfxArchetype.md)

```rust
use dotrs_audio::synth::{SfxArchetype, SfxGenerator};

fn demo() -> usize {
    let mut count = 0usize;
    for archetype in SfxArchetype::ALL {
        let patch = SfxGenerator::generate(archetype, 0x1020_3040);
        if patch.base_freq_hz() > 0.0 {
            count += 1;
        }
    }
    count
}
```
