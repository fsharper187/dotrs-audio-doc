[サンプル集トップ](../../index.md) > [codec_ogg](../index.md) > OggBosInfo ｜ [仕様リファレンスへ戻る](../../../docs/codec_ogg/types/OggBosInfo.md)

# OggBosInfo コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## unknown

[仕様を見る](../../../docs/codec_ogg/types/OggBosInfo.md#unknown)

```rust
use dotrs_audio_codec::{OggBosInfo, OggStreamCodec};

pub const fn empty_bos_info(serial: u32) -> OggBosInfo {
    OggBosInfo::unknown(serial, OggStreamCodec::Unknown)
}
```

## as_str

[仕様を見る](../../../docs/codec_ogg/types/OggBosInfo.md#as_str)

```rust
use dotrs_audio_codec::OggStreamCodec;

pub const fn codec_label(codec: OggStreamCodec) -> &'static str {
    codec.as_str()
}
```

## is_audio_codec

[仕様を見る](../../../docs/codec_ogg/types/OggBosInfo.md#is_audio_codec)

```rust
use dotrs_audio_codec::OggStreamCodec;

pub const fn should_select_for_audio(codec: OggStreamCodec) -> bool {
    codec.is_audio_codec()
}
```
