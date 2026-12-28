[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusEncoderEnums ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusEncoderEnums.md)

# OpusEncoderEnums コード例

各列挙型は固有メソッドを持たない純粋列挙型のため、`OpusEncodeOptions` と組み合わせた基本利用例を掲載します。

## basic_usage

[仕様を見る](../../../docs/codec_opus/types/OpusEncoderEnums.md)

```rust
use dotrs_audio_codec::{
    OpusApplication, OpusBitrateMode, OpusEncodeOptions, OpusModePolicy,
};

fn example_encoder_enums() {
    let voice_opts = OpusEncodeOptions::new()
        .with_application(OpusApplication::Voip)
        .with_mode_policy(OpusModePolicy::ForceSilk)
        .with_bitrate_mode(OpusBitrateMode::Vbr);

    let music_opts = OpusEncodeOptions::new()
        .with_application(OpusApplication::Audio)
        .with_mode_policy(OpusModePolicy::Auto)
        .with_bitrate_mode(OpusBitrateMode::Cvbr);

    let low_delay_opts = OpusEncodeOptions::new()
        .with_application(OpusApplication::LowDelay)
        .with_mode_policy(OpusModePolicy::ForceCelt)
        .with_bitrate_mode(OpusBitrateMode::Cbr);

    let _ = (
        voice_opts.recommended_pre_skip_48k(),
        music_opts.recommended_pre_skip_48k(),
        low_delay_opts.recommended_pre_skip_48k(),
    );
}
```
