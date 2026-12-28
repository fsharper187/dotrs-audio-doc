[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > Mp3ChannelSynthState ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/Mp3ChannelSynthState.md)

# Mp3ChannelSynthState コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## new

[仕様を見る](../../../docs/codec_mp3/types/Mp3ChannelSynthState.md#new)

```rust
use dotrs_audio_codec::Mp3ChannelSynthState;

fn init_state() -> Mp3ChannelSynthState {
    Mp3ChannelSynthState::new()
}
```

## reset

[仕様を見る](../../../docs/codec_mp3/types/Mp3ChannelSynthState.md#reset)

```rust
use dotrs_audio_codec::Mp3ChannelSynthState;

fn clear_state(state: &mut Mp3ChannelSynthState) {
    state.reset();
}
```
