[サンプル集トップ](../index.md) > [sequencer](./index.md) > SequencerBridgeAndWav ｜ [仕様リファレンスへ戻る](../../docs/sequencer/SequencerBridgeAndWav.md)

# SequencerBridgeAndWav コード例

## render_chiptune_sequencer_to_stream

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#render_chiptune_sequencer_to_stream)

```rust
use dotrs_audio::{
    AudioError, AudioOutputStream, ChiptuneSequencer, render_chiptune_sequencer_to_stream,
};

pub fn push_chiptune(
    seq: &mut ChiptuneSequencer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    render_chiptune_sequencer_to_stream(seq, stream, 512)
}
```

## fill_stream_from_chiptune_sequencer

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#fill_stream_from_chiptune_sequencer)

```rust
use dotrs_audio::{
    AudioError, AudioOutputStream, ChiptuneSequencer, fill_stream_from_chiptune_sequencer,
};

pub fn fill_chiptune(
    seq: &mut ChiptuneSequencer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    fill_stream_from_chiptune_sequencer(seq, stream)
}
```

## render_synth_sequencer_to_stream

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#render_synth_sequencer_to_stream)

```rust
use dotrs_audio::{
    AudioError, AudioOutputStream, SynthSequencer, render_synth_sequencer_to_stream,
};

pub fn push_synth(
    seq: &mut SynthSequencer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    render_synth_sequencer_to_stream(seq, stream, 512)
}
```

## fill_stream_from_synth_sequencer

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#fill_stream_from_synth_sequencer)

```rust
use dotrs_audio::{
    AudioError, AudioOutputStream, SynthSequencer, fill_stream_from_synth_sequencer,
};

pub fn fill_synth(
    seq: &mut SynthSequencer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    fill_stream_from_synth_sequencer(seq, stream)
}
```

## encode_mml_wav_pcm16

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#encode_mml_wav_pcm16)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioQuota, encode_mml_wav_pcm16};

pub fn render_pcm16_wav() -> Result<Vec<u8>, AudioError> {
    let quota = AudioQuota::new();
    encode_mml_wav_pcm16("P1: t120 o4 l4 ceg>c", 48_000, 2, 48_000, &quota)
}
```

## encode_mml_wav_f32

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#encode_mml_wav_f32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioQuota, encode_mml_wav_f32};

pub fn render_f32_wav() -> Result<Vec<u8>, AudioError> {
    let quota = AudioQuota::new();
    encode_mml_wav_f32("S1: @w4 t120 o4 l4 ceg>c", 48_000, 2, 48_000, &quota)
}
```

## write_mml_wav_pcm16_file

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#write_mml_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
pub fn save_pcm16_wav() -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::write_mml_wav_pcm16_file(
        "bgm_pcm16.wav",
        "P1: t120 o4 l4 ceg>c",
        48_000,
        2,
        48_000,
        &quota,
    )
}
```

## write_mml_wav_f32_file

[仕様を見る](../../docs/sequencer/SequencerBridgeAndWav.md#write_mml_wav_f32_file)

```rust
#[cfg(feature = "fs")]
pub fn save_f32_wav() -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::write_mml_wav_f32_file(
        "bgm_f32.wav",
        "S1: @w4 t120 o4 l4 ceg>c",
        48_000,
        2,
        48_000,
        &quota,
    )
}
```
