[サンプル集トップ](../../index.md) > [synth](../index.md) > ChiptuneChannelMask ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/ChiptuneChannelMask.md)

# ChiptuneChannelMask コード例

## new

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#new)

```rust
use dotrs_audio::synth::ChiptuneChannelMask;

fn demo() -> u8 {
    ChiptuneChannelMask::new(0x03).bits()
}
```

## bits

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#bits)

```rust
use dotrs_audio::synth::ChiptuneChannelMask;

fn demo() -> u8 {
    (ChiptuneChannelMask::PULSE1 | ChiptuneChannelMask::NOISE).bits()
}
```

## is_empty

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#is_empty)

```rust
use dotrs_audio::synth::ChiptuneChannelMask;

fn demo() -> bool {
    ChiptuneChannelMask::NONE.is_empty()
}
```

## contains

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#contains)

```rust
use dotrs_audio::synth::ChiptuneChannelMask;

fn demo() -> bool {
    ChiptuneChannelMask::ALL.contains(ChiptuneChannelMask::TRIANGLE)
}
```

## union

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#union)

```rust
use dotrs_audio::synth::ChiptuneChannelMask;

fn demo() -> ChiptuneChannelMask {
    ChiptuneChannelMask::PULSE1.union(ChiptuneChannelMask::PULSE2)
}
```

## without

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#without)

```rust
use dotrs_audio::synth::ChiptuneChannelMask;

fn demo() -> ChiptuneChannelMask {
    ChiptuneChannelMask::ALL.without(ChiptuneChannelMask::DPCM)
}
```

## from_channel

[仕様を見る](../../../docs/synth/types/ChiptuneChannelMask.md#from_channel)

```rust
use dotrs_audio::synth::{ChiptuneChannelMask, SynthChannel};

fn demo() -> ChiptuneChannelMask {
    ChiptuneChannelMask::from_channel(SynthChannel::Noise)
}
```
