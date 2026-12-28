[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacCompressionLevel ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacCompressionLevel.md)

# FlacCompressionLevel コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## from_u8

[仕様を見る](../../../docs/codec_flac/types/FlacCompressionLevel.md#from_u8)

```rust
use dotrs_audio_codec::FlacCompressionLevel;

pub const fn parse_level(level: u8) -> Option<FlacCompressionLevel> {
    FlacCompressionLevel::from_u8(level)
}
```

## as_u8

[仕様を見る](../../../docs/codec_flac/types/FlacCompressionLevel.md#as_u8)

```rust
use dotrs_audio_codec::FlacCompressionLevel;

pub const fn level_number(level: FlacCompressionLevel) -> u8 {
    level.as_u8()
}
```

## default_block_size

[仕様を見る](../../../docs/codec_flac/types/FlacCompressionLevel.md#default_block_size)

```rust
use dotrs_audio_codec::FlacCompressionLevel;

pub const fn block_size_for(level: FlacCompressionLevel) -> u16 {
    level.default_block_size()
}
```

## default_max_lpc_order

[仕様を見る](../../../docs/codec_flac/types/FlacCompressionLevel.md#default_max_lpc_order)

```rust
use dotrs_audio_codec::FlacCompressionLevel;

pub const fn lpc_order_for(level: FlacCompressionLevel) -> u8 {
    level.default_max_lpc_order()
}
```

## default_max_partition_order

[仕様を見る](../../../docs/codec_flac/types/FlacCompressionLevel.md#default_max_partition_order)

```rust
use dotrs_audio_codec::FlacCompressionLevel;

pub const fn partition_order_for(level: FlacCompressionLevel) -> u8 {
    level.default_max_partition_order()
}
```

## default_stereo_mode

[仕様を見る](../../../docs/codec_flac/types/FlacCompressionLevel.md#default_stereo_mode)

```rust
use dotrs_audio_codec::{FlacCompressionLevel, FlacStereoMode};

pub const fn stereo_mode_for(level: FlacCompressionLevel) -> FlacStereoMode {
    level.default_stereo_mode()
}
```
