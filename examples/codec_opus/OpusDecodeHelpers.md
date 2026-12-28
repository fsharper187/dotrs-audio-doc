[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusDecodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusDecodeHelpers.md)

# OpusDecodeHelpers コード例

各セクションは [OpusDecodeHelpers 仕様](../../docs/codec_opus/OpusDecodeHelpers.md) の同名アンカーに対応します。

## decode_opus_bytes_f32

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f32)

```rust
use dotrs_audio_codec::{decode_opus_bytes_f32, CodecQuota};

fn example_decode_bytes_f32(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok((info, samples)) = decode_opus_bytes_f32(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.sample_rate, samples.len());
}
```

## decode_opus_bytes_f32_with_loop

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f32_with_loop)

```rust
use dotrs_audio_codec::{decode_opus_bytes_f32_with_loop, CodecQuota};

fn example_decode_bytes_f32_with_loop(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok((info, loop_info, samples)) = decode_opus_bytes_f32_with_loop(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.sample_rate, loop_info, samples.len());
}
```

## decode_opus_bytes_f64

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_f64)

```rust
use dotrs_audio_codec::{decode_opus_bytes_f64, CodecQuota};

fn example_decode_bytes_f64(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok((info, samples)) = decode_opus_bytes_f64(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.channels, samples.len());
}
```

## decode_opus_bytes_i16

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_i16)

```rust
use dotrs_audio_codec::{decode_opus_bytes_i16, CodecQuota};

fn example_decode_bytes_i16(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok((info, samples)) = decode_opus_bytes_i16(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.channels, samples.len());
}
```

## decode_opus_bytes_i32

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_i32)

```rust
use dotrs_audio_codec::{decode_opus_bytes_i32, CodecQuota};

fn example_decode_bytes_i32(ogg_bytes: &[u8]) {
    let quota = CodecQuota::new();
    let Ok((info, samples)) = decode_opus_bytes_i32(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.channels, samples.len());
}
```

## decode_opus_file_f32

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_file_f32)

```rust
#[cfg(all(feature = "opus", feature = "fs"))]
fn example_decode_file_f32(path: &str) {
    use dotrs_audio_codec::{decode_opus_file_f32, CodecQuota};
    let quota = CodecQuota::new();
    let Ok((info, samples)) = decode_opus_file_f32(path, &quota) else {
        return;
    };
    let _ = (info.sample_rate, samples.len());
}
```

## decode_opus_file_f32_with_loop

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_file_f32_with_loop)

```rust
#[cfg(all(feature = "opus", feature = "fs"))]
fn example_decode_file_f32_with_loop(path: &str) {
    use dotrs_audio_codec::{decode_opus_file_f32_with_loop, CodecQuota};
    let quota = CodecQuota::new();
    let Ok((info, loop_info, samples)) = decode_opus_file_f32_with_loop(path, &quota) else {
        return;
    };
    let _ = (info.sample_rate, loop_info, samples.len());
}
```

## decode_opus_bytes_to_f32

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_to_f32)

```rust
#[cfg(feature = "codec-opus")]
fn example_bridge_decode_bytes(ogg_bytes: &[u8]) {
    use dotrs_audio::codec_bridge::decode_opus_bytes_to_f32;
    use dotrs_audio_core::AudioQuota;
    let quota = AudioQuota::new();
    let Ok((info, samples)) = decode_opus_bytes_to_f32(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.sample_rate, samples.len());
}
```

## decode_opus_bytes_with_loop

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_bytes_with_loop)

```rust
#[cfg(feature = "codec-opus")]
fn example_bridge_decode_bytes_with_loop(ogg_bytes: &[u8]) {
    use dotrs_audio::codec_bridge::decode_opus_bytes_with_loop;
    use dotrs_audio_core::AudioQuota;
    let quota = AudioQuota::new();
    let Ok((info, loop_info, samples)) = decode_opus_bytes_with_loop(ogg_bytes, &quota) else {
        return;
    };
    let _ = (info.sample_rate, loop_info, samples.len());
}
```

## decode_opus_file_to_f32

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_file_to_f32)

```rust
#[cfg(all(feature = "codec-opus", feature = "fs"))]
fn example_bridge_decode_file(path: &str) {
    use dotrs_audio::codec_bridge::decode_opus_file_to_f32;
    use dotrs_audio_core::AudioQuota;
    let quota = AudioQuota::new();
    let Ok((info, samples)) = decode_opus_file_to_f32(path, &quota) else {
        return;
    };
    let _ = (info.sample_rate, samples.len());
}
```

## decode_opus_file_with_loop

[仕様を見る](../../docs/codec_opus/OpusDecodeHelpers.md#decode_opus_file_with_loop)

```rust
#[cfg(all(feature = "codec-opus", feature = "fs"))]
fn example_bridge_decode_file_with_loop(path: &str) {
    use dotrs_audio::codec_bridge::decode_opus_file_with_loop;
    use dotrs_audio_core::AudioQuota;
    let quota = AudioQuota::new();
    let Ok((info, loop_info, samples)) = decode_opus_file_with_loop(path, &quota) else {
        return;
    };
    let _ = (info.sample_rate, loop_info, samples.len());
}
```
