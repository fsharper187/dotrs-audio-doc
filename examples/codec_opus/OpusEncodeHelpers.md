[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusEncodeHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusEncodeHelpers.md)

# OpusEncodeHelpers コード例

各セクションは [OpusEncodeHelpers 仕様](../../docs/codec_opus/OpusEncodeHelpers.md) の同名アンカーに対応します。

## encode_opus_bytes_f32

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_f32)

```rust
use dotrs_audio_codec::{encode_opus_bytes_f32, CodecQuota, OggOpusEncodeOptions};

fn example_encode_bytes_f32() {
    let pcm = [0.0f32; 960];
    let opts = OggOpusEncodeOptions::new();
    let quota = CodecQuota::new();
    let Ok(ogg_bytes) = encode_opus_bytes_f32(&pcm, 48_000, 1, &opts, &quota) else {
        return;
    };
    let _len = ogg_bytes.len();
}
```

## encode_opus_bytes_f64

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_f64)

```rust
use dotrs_audio_codec::{encode_opus_bytes_f64, CodecQuota, OggOpusEncodeOptions};

fn example_encode_bytes_f64() {
    let pcm = [0.0f64; 960];
    let opts = OggOpusEncodeOptions::new();
    let quota = CodecQuota::new();
    let Ok(ogg_bytes) = encode_opus_bytes_f64(&pcm, 48_000, 1, &opts, &quota) else {
        return;
    };
    let _len = ogg_bytes.len();
}
```

## encode_opus_bytes_i16

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_i16)

```rust
use dotrs_audio_codec::{encode_opus_bytes_i16, CodecQuota, OggOpusEncodeOptions};

fn example_encode_bytes_i16() {
    let pcm = [0i16; 960];
    let opts = OggOpusEncodeOptions::new();
    let quota = CodecQuota::new();
    let Ok(ogg_bytes) = encode_opus_bytes_i16(&pcm, 48_000, 1, &opts, &quota) else {
        return;
    };
    let _len = ogg_bytes.len();
}
```

## encode_opus_bytes_i32

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_i32)

```rust
use dotrs_audio_codec::{encode_opus_bytes_i32, CodecQuota, OggOpusEncodeOptions};

fn example_encode_bytes_i32() {
    let pcm = [0i32; 960];
    let opts = OggOpusEncodeOptions::new();
    let quota = CodecQuota::new();
    let Ok(ogg_bytes) = encode_opus_bytes_i32(&pcm, 48_000, 1, &opts, &quota) else {
        return;
    };
    let _len = ogg_bytes.len();
}
```

## write_opus_file_f32

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#write_opus_file_f32)

```rust
#[cfg(all(feature = "opus", feature = "fs"))]
fn example_write_file_f32(path: &str) {
    use dotrs_audio_codec::{write_opus_file_f32, CodecQuota, OggOpusEncodeOptions};
    let pcm = [0.0f32; 960];
    let opts = OggOpusEncodeOptions::new();
    let quota = CodecQuota::new();
    let _ = write_opus_file_f32(path, &pcm, 48_000, 1, &opts, &quota);
}
```

## write_opus_file_i16

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#write_opus_file_i16)

```rust
#[cfg(all(feature = "opus", feature = "fs"))]
fn example_write_file_i16(path: &str) {
    use dotrs_audio_codec::{write_opus_file_i16, CodecQuota, OggOpusEncodeOptions};
    let pcm = [0i16; 960];
    let opts = OggOpusEncodeOptions::new();
    let quota = CodecQuota::new();
    let _ = write_opus_file_i16(path, &pcm, 48_000, 1, &opts, &quota);
}
```

## encode_opus_bytes

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes)

```rust
#[cfg(feature = "codec-opus")]
fn example_bridge_encode_bytes() {
    use dotrs_audio::codec_bridge::encode_opus_bytes;
    use dotrs_audio_core::AudioQuota;
    let pcm = [0.0f32; 960];
    let quota = AudioQuota::new();
    let Ok(ogg_bytes) = encode_opus_bytes(&pcm, 48_000, 1, &quota) else {
        return;
    };
    let _len = ogg_bytes.len();
}
```

## encode_opus_bytes_with_options

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_bytes_with_options)

```rust
#[cfg(feature = "codec-opus")]
fn example_bridge_encode_bytes_with_options() {
    use dotrs_audio::codec::OggOpusEncodeOptions;
    use dotrs_audio::codec_bridge::encode_opus_bytes_with_options;
    use dotrs_audio_core::AudioQuota;
    let pcm = [0.0f32; 960];
    let opts = OggOpusEncodeOptions::new().with_vendor("dotrs-demo");
    let quota = AudioQuota::new();
    let Ok(ogg_bytes) = encode_opus_bytes_with_options(&pcm, 48_000, 1, &opts, &quota) else {
        return;
    };
    let _len = ogg_bytes.len();
}
```

## encode_opus_file

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#encode_opus_file)

```rust
#[cfg(all(feature = "codec-opus", feature = "fs"))]
fn example_bridge_encode_file(path: &str) {
    use dotrs_audio::codec_bridge::encode_opus_file;
    use dotrs_audio_core::AudioQuota;
    let pcm = [0.0f32; 960];
    let quota = AudioQuota::new();
    let _ = encode_opus_file(path, &pcm, 48_000, 1, &quota);
}
```

## write_opus_file_with_options

[仕様を見る](../../docs/codec_opus/OpusEncodeHelpers.md#write_opus_file_with_options)

```rust
#[cfg(all(feature = "codec-opus", feature = "fs"))]
fn example_bridge_write_file_with_options(path: &str) {
    use dotrs_audio::codec::OggOpusEncodeOptions;
    use dotrs_audio::codec_bridge::write_opus_file_with_options;
    use dotrs_audio_core::AudioQuota;
    let pcm = [0.0f32; 960];
    let opts = OggOpusEncodeOptions::new().with_vendor("dotrs-demo");
    let quota = AudioQuota::new();
    let _ = write_opus_file_with_options(path, &pcm, 48_000, 1, &opts, &quota);
}
```
