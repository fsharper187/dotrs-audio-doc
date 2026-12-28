[サンプル集トップ](../../index.md) > [mixer](../index.md) > VoiceStealPolicy ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/VoiceStealPolicy.md)

# VoiceStealPolicy コード例

## basic_usage

[仕様を見る](../../../docs/mixer/types/VoiceStealPolicy.md)

ボイスプール満杯時の方針を選択し、[`AudioMixerOptions`](../../../docs/mixer/AudioMixerOptions.md) へ反映する例です。

```rust
use dotrs_audio::{AudioMixerOptions, VoiceStealPolicy};

pub const fn options_with_policy(prefer_quietest: bool) -> AudioMixerOptions {
    let policy = if prefer_quietest {
        VoiceStealPolicy::StealQuietest
    } else {
        VoiceStealPolicy::StealOldest
    };
    AudioMixerOptions::new()
        .with_max_synth_voices(8)
        .with_steal_policy(policy)
}

pub const fn strict_no_steal_options() -> AudioMixerOptions {
    AudioMixerOptions::new().with_steal_policy(VoiceStealPolicy::RejectNew)
}
```
