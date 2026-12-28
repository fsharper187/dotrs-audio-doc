[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > Mp3ChannelMode ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/Mp3ChannelMode.md)

# Mp3ChannelMode コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## from_bits

[仕様を見る](../../../docs/codec_mp3/types/Mp3ChannelMode.md#from_bits)

```rust
use dotrs_audio_codec::Mp3ChannelMode;

fn decode_mode_id(raw_bits: u8) -> Mp3ChannelMode {
    Mp3ChannelMode::from_bits(raw_bits)
}
```

## channels

[仕様を見る](../../../docs/codec_mp3/types/Mp3ChannelMode.md#channels)

```rust
use dotrs_audio_codec::Mp3ChannelMode;

fn channel_count(mode: Mp3ChannelMode) -> u16 {
    mode.channels()
}
```

## side_info_bytes

[仕様を見る](../../../docs/codec_mp3/types/Mp3ChannelMode.md#side_info_bytes)

```rust
use dotrs_audio_codec::{Mp3ChannelMode, MpegVersion};

fn mpeg1_stereo_side_info_len() -> usize {
    Mp3ChannelMode::Stereo.side_info_bytes(MpegVersion::Mpeg1)
}
```
