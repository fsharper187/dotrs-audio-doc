[サンプル集トップ](../../index.md) > [codec_ogg](../index.md) > OggMuxOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_ogg/types/OggMuxOptions.md)

# OggMuxOptions コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#new)

```rust
use dotrs_audio_codec::OggMuxOptions;

pub const fn default_mux_options() -> OggMuxOptions {
    OggMuxOptions::new()
}
```

## with_stream_serial

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#with_stream_serial)

```rust
use dotrs_audio_codec::OggMuxOptions;

pub const fn mux_with_serial(serial: u32) -> OggMuxOptions {
    OggMuxOptions::new().with_stream_serial(serial)
}
```

## with_max_page_payload_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#with_max_page_payload_bytes)

```rust
use dotrs_audio_codec::OggMuxOptions;

pub const fn mux_with_payload_limit(limit: usize) -> OggMuxOptions {
    OggMuxOptions::new().with_max_page_payload_bytes(limit)
}
```

## with_quota

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#with_quota)

```rust
use dotrs_audio_codec::{CodecQuota, OggMuxOptions};

pub const fn mux_with_quota(quota: CodecQuota) -> OggMuxOptions {
    OggMuxOptions::new().with_quota(quota)
}
```

## stream_serial

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#stream_serial)

```rust
use dotrs_audio_codec::OggMuxOptions;

pub const fn get_stream_serial(options: &OggMuxOptions) -> u32 {
    options.stream_serial()
}
```

## max_page_payload_bytes

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#max_page_payload_bytes)

```rust
use dotrs_audio_codec::OggMuxOptions;

pub const fn get_max_payload_bytes(options: &OggMuxOptions) -> usize {
    options.max_page_payload_bytes()
}
```

## quota

[仕様を見る](../../../docs/codec_ogg/types/OggMuxOptions.md#quota)

```rust
use dotrs_audio_codec::{CodecQuota, OggMuxOptions};

pub const fn get_mux_quota(options: &OggMuxOptions) -> CodecQuota {
    options.quota()
}
```
