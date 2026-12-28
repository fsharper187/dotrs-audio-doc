[サンプル集トップ](../../index.md) > [core](../index.md) > IntoAudioError ｜ [仕様リファレンスへ戻る](../../../docs/core/types/IntoAudioError.md)

# IntoAudioError コード例

## into_audio_error

[仕様を見る](../../../docs/core/types/IntoAudioError.md#into_audio_error)

`AudioError`・`SynthError`・`MmlParseError` を共通のエラー変換関数で `AudioError` に統一する例です。

```rust
use dotrs_audio::{AudioError, IntoAudioError, MmlParseError, SynthError};

pub fn normalize_error<E: IntoAudioError>(err: E) -> AudioError {
    err.into_audio_error()
}

pub fn convert_all(
    audio_err: AudioError,
    synth_err: SynthError,
    mml_err: MmlParseError,
) -> (AudioError, AudioError, AudioError) {
    (
        normalize_error(audio_err),
        normalize_error(synth_err),
        normalize_error(mml_err),
    )
}
```
