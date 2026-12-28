[サンプル集トップ](../../index.md) > [mixer](../index.md) > VoiceHandle ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/VoiceHandle.md)

# VoiceHandle コード例

## slot

[仕様を見る](../../../docs/mixer/types/VoiceHandle.md#slot)

```rust
use dotrs_audio::VoiceHandle;

pub const fn voice_slot(handle: VoiceHandle) -> u16 {
    handle.slot()
}
```

## generation

[仕様を見る](../../../docs/mixer/types/VoiceHandle.md#generation)

```rust
use dotrs_audio::VoiceHandle;

pub const fn voice_generation(handle: VoiceHandle) -> u32 {
    handle.generation()
}
```

## is_synth

[仕様を見る](../../../docs/mixer/types/VoiceHandle.md#is_synth)

```rust
use dotrs_audio::VoiceHandle;

pub const fn check_is_synth(handle: VoiceHandle) -> bool {
    handle.is_synth()
}
```

## is_clip

[仕様を見る](../../../docs/mixer/types/VoiceHandle.md#is_clip)

```rust
use dotrs_audio::VoiceHandle;

pub const fn check_is_clip(handle: VoiceHandle) -> bool {
    handle.is_clip()
}
```
