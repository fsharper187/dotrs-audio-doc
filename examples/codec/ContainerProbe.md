[サンプル集トップ](../index.md) > [codec](./index.md) > ContainerProbe ｜ [仕様リファレンスへ戻る](../../docs/codec/ContainerProbe.md)

# ContainerProbe コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## probe_container

[仕様を見る](../../docs/codec/ContainerProbe.md#probe_container)

```rust
use dotrs_audio::codec::{ContainerFormat, probe_container};

fn detect_format(header: &[u8]) -> ContainerFormat {
    probe_container(header)
}
```

## probe_stream

[仕様を見る](../../docs/codec/ContainerProbe.md#probe_stream)

```rust
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecReadSeek, CodecResult, probe_stream};

fn inspect_stream(reader: &mut dyn CodecReadSeek) -> CodecResult<AudioStreamInfo> {
    let quota = CodecQuota::new();
    probe_stream(reader, &quota)
}
```

## probe_bytes

[仕様を見る](../../docs/codec/ContainerProbe.md#probe_bytes)

```rust
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, probe_bytes};

fn inspect_bytes(data: &[u8]) -> CodecResult<AudioStreamInfo> {
    probe_bytes(data, &CodecQuota::new())
}
```

## probe_file

[仕様を見る](../../docs/codec/ContainerProbe.md#probe_file)

```rust
#[cfg(feature = "fs")]
fn inspect_file(path: &str) -> dotrs_audio::codec::CodecResult<dotrs_audio::codec::AudioStreamInfo> {
    dotrs_audio::codec::probe_file(path, &dotrs_audio::codec::CodecQuota::new())
}
```

## open_decoder

[仕様を見る](../../docs/codec/ContainerProbe.md#open_decoder)

```rust
use alloc::boxed::Box;
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecReadSeek, CodecResult, open_decoder};

fn open_any<'a>(reader: Box<dyn CodecReadSeek + 'a>) -> CodecResult<Box<dyn AudioDecoder + 'a>> {
    open_decoder(reader, &CodecQuota::new())
}
```

## open_decoder_from_bytes

[仕様を見る](../../docs/codec/ContainerProbe.md#open_decoder_from_bytes)

```rust
use alloc::boxed::Box;
use dotrs_audio::codec::{AudioDecoder, CodecQuota, CodecResult, open_decoder_from_bytes};

fn open_from_slice<'a>(data: &'a [u8]) -> CodecResult<Box<dyn AudioDecoder + 'a>> {
    open_decoder_from_bytes(data, &CodecQuota::new())
}
```

## open_decoder_from_file

[仕様を見る](../../docs/codec/ContainerProbe.md#open_decoder_from_file)

```rust
#[cfg(feature = "fs")]
fn open_from_path(
    path: &str,
) -> dotrs_audio::codec::CodecResult<alloc::boxed::Box<dyn dotrs_audio::codec::AudioDecoder>> {
    dotrs_audio::codec::open_decoder_from_file(path, &dotrs_audio::codec::CodecQuota::new())
}
```

## decode_bytes_to_f32

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_bytes_to_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_bytes_to_f32};

fn load_f32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f32>)> {
    decode_bytes_to_f32(data, &CodecQuota::new())
}
```

## decode_bytes_to_f64

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_bytes_to_f64)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_bytes_to_f64};

fn load_f64(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<f64>)> {
    decode_bytes_to_f64(data, &CodecQuota::new())
}
```

## decode_bytes_to_i16

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_bytes_to_i16)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_bytes_to_i16};

fn load_i16(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i16>)> {
    decode_bytes_to_i16(data, &CodecQuota::new())
}
```

## decode_bytes_to_i32

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_bytes_to_i32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, CodecQuota, CodecResult, decode_bytes_to_i32};

fn load_i32(data: &[u8]) -> CodecResult<(AudioStreamInfo, Vec<i32>)> {
    decode_bytes_to_i32(data, &CodecQuota::new())
}
```

## decode_file_to_f32

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_file_to_f32)

```rust
#[cfg(feature = "fs")]
fn load_file_f32(
    path: &str,
) -> dotrs_audio::codec::CodecResult<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<f32>)> {
    dotrs_audio::codec::decode_file_to_f32(path, &dotrs_audio::codec::CodecQuota::new())
}
```

## decode_audio_bytes_to_f32

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_audio_bytes_to_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioStreamInfo, decode_audio_bytes_to_f32};
use dotrs_audio::{AudioError, AudioQuota};

fn load_with_core_quota(data: &[u8]) -> Result<(AudioStreamInfo, Vec<f32>), AudioError> {
    let quota = AudioQuota::default();
    decode_audio_bytes_to_f32(data, &quota)
}
```

## decode_audio_file_to_f32

[仕様を見る](../../docs/codec/ContainerProbe.md#decode_audio_file_to_f32)

```rust
#[cfg(feature = "fs")]
fn load_file_with_core_quota(
    path: &str,
) -> Result<(dotrs_audio::codec::AudioStreamInfo, alloc::vec::Vec<f32>), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::default();
    dotrs_audio::codec::decode_audio_file_to_f32(path, &quota)
}
```
