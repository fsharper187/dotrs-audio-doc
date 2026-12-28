[サンプル集トップ](../../index.md) > [codec_ogg](../index.md) > OggPacket ｜ [仕様リファレンスへ戻る](../../../docs/codec_ogg/types/OggPacket.md)

# OggPacket コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## has_known_granule

[仕様を見る](../../../docs/codec_ogg/types/OggPacket.md#has_known_granule)

```rust
use dotrs_audio_codec::OggPacket;

pub const fn packet_has_granule(packet: &OggPacket) -> bool {
    packet.has_known_granule()
}
```

## granule_position_raw

[仕様を見る](../../../docs/codec_ogg/types/OggPacket.md#granule_position_raw)

```rust
use dotrs_audio_codec::OggPacket;

pub const fn packet_raw_granule(packet: &OggPacket) -> u64 {
    packet.granule_position_raw()
}
```
