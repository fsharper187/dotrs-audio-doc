[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > AlacConfig ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/AlacConfig.md)

# `AlacConfig` コード例

[仕様を見る](../../../docs/codec_alac/types/AlacConfig.md)

## new

```rust
use dotrs_audio_codec::AlacConfig;

pub const fn stereo_48k_24bit() -> AlacConfig {
    AlacConfig::new(48_000, 2, 24)
}
```

## with_frame_length

```rust
use dotrs_audio_codec::AlacConfig;

pub const fn custom_frame_len() -> AlacConfig {
    AlacConfig::new(48_000, 2, 16).with_frame_length(1_024)
}
```

## with_max_frame_bytes

```rust
use dotrs_audio_codec::AlacConfig;

pub const fn with_packet_limit() -> AlacConfig {
    AlacConfig::new(48_000, 2, 16).with_max_frame_bytes(16_384)
}
```

## with_avg_bit_rate

```rust
use dotrs_audio_codec::AlacConfig;

pub const fn with_bitrate_hint() -> AlacConfig {
    AlacConfig::new(48_000, 2, 16).with_avg_bit_rate(900_000)
}
```

## with_channel_layout_tag

```rust
use dotrs_audio_codec::{AlacChannelLayoutTag, AlacConfig};

pub const fn surround_51_config() -> AlacConfig {
    AlacConfig::new(48_000, 6, 24).with_channel_layout_tag(Some(AlacChannelLayoutTag::MPEG_5_1_D))
}
```

## max_uncompressed_bytes

```rust
use dotrs_audio_codec::AlacConfig;

pub const fn estimate_escape_upper_bound() -> usize {
    AlacConfig::new(48_000, 2, 24).max_uncompressed_bytes()
}
```

## parse_magic_cookie

```rust
use dotrs_audio_codec::{AlacConfig, CodecQuota, CodecResult};

pub fn parse_cookie(cookie: &[u8]) -> CodecResult<AlacConfig> {
    let quota = CodecQuota::new();
    AlacConfig::parse_magic_cookie(cookie, &quota)
}
```

## encode_specific_config

```rust
use dotrs_audio_codec::{ALAC_SPECIFIC_CONFIG_BYTES, AlacConfig};

pub fn build_specific_config() -> [u8; ALAC_SPECIFIC_CONFIG_BYTES] {
    AlacConfig::new(48_000, 2, 16).encode_specific_config()
}
```

## encode_channel_layout_info

```rust
use dotrs_audio_codec::{ALAC_CHANNEL_LAYOUT_INFO_BYTES, AlacChannelLayoutTag, AlacConfig};

pub fn build_stereo_chan_chunk() -> [u8; ALAC_CHANNEL_LAYOUT_INFO_BYTES] {
    AlacConfig::encode_channel_layout_info(AlacChannelLayoutTag::STEREO)
}
```

## encode_caf_kuki

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio_codec::AlacConfig;

pub fn build_caf_kuki_with_chan() -> Vec<u8> {
    AlacConfig::new(48_000, 2, 24).encode_caf_kuki(true)
}
```

## encode_mp4_alac_box

```rust
use dotrs_audio_codec::AlacConfig;

pub fn build_mp4_alac_fullbox() -> [u8; 36] {
    AlacConfig::new(48_000, 2, 16).encode_mp4_alac_box()
}
```
