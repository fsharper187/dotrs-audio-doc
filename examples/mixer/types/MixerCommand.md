[サンプル集トップ](../../index.md) > [mixer](../index.md) > MixerCommand ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/MixerCommand.md)

# MixerCommand コード例

## basic_usage

[仕様を見る](../../../docs/mixer/types/MixerCommand.md)

`MixerCommand` の各バリアントを組み立てて [`MixerCommandSender`](../../../docs/mixer/MixerCommandQueue.md) 経由で送出する例です。

```rust
use dotrs_audio::{
    AudioError, ClipId, MixerBus, MixerCommand, MixerCommandSender, PatchId, SfxArchetype,
    SoftClipMode, VoicePlayParams,
};

pub fn send_sample_commands(
    sender: &mut MixerCommandSender,
    patch_id: PatchId,
    clip_id: ClipId,
) -> Result<(), AudioError> {
    let params = VoicePlayParams::new().with_bus(MixerBus::Sfx).with_gain(0.8f32);
    sender.send(MixerCommand::PlayPatch { patch_id, params })?;
    sender.send(MixerCommand::PlayArchetypeSfx {
        archetype: SfxArchetype::Chime,
        seed: 7,
        params,
    })?;
    sender.send(MixerCommand::PlayClip { clip_id, params })?;
    sender.send(MixerCommand::SetBusGain {
        bus: MixerBus::Bgm,
        gain: 0.65f32,
    })?;
    sender.send(MixerCommand::SetSoftClipMode {
        mode: SoftClipMode::PolynomialCubic,
    })?;
    sender.send(MixerCommand::SetBgmTempoScale { scale: 1.1f32 })?;
    Ok(())
}
```
