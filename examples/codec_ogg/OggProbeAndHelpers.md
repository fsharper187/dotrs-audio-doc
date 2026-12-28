[サンプル集トップ](../index.md) > [codec_ogg](./index.md) > OggProbeAndHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/OggProbeAndHelpers.md)

# OggProbeAndHelpers コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## probe_ogg_header_codec

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#probe_ogg_header_codec)

```rust
use dotrs_audio_codec::{OggStreamCodec, probe_ogg_header_codec};

pub fn detect_codec_from_prefix(prefix: &[u8]) -> OggStreamCodec {
    probe_ogg_header_codec(prefix)
}
```

## probe_ogg_stream

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#probe_ogg_stream)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, OggBosInfo, SliceReader, probe_ogg_stream};

pub fn probe_from_reader(bytes: &[u8]) -> CodecResult<OggBosInfo> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    probe_ogg_stream(&mut reader, &quota)
}
```

## probe_ogg_bytes

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#probe_ogg_bytes)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, OggBosInfo, probe_ogg_bytes};

pub fn inspect_ogg_memory(bytes: &[u8]) -> CodecResult<OggBosInfo> {
    let quota = CodecQuota::new();
    probe_ogg_bytes(bytes, &quota)
}
```

## probe_ogg_file

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#probe_ogg_file)

```rust
#[cfg(all(feature = "ogg", feature = "fs"))]
pub fn inspect_ogg_path(path: &str) -> dotrs_audio_codec::CodecResult<dotrs_audio_codec::OggBosInfo> {
    let quota = dotrs_audio_codec::CodecQuota::new();
    dotrs_audio_codec::probe_ogg_file(path, &quota)
}
```

## probe_ogg_bytes_with_quota

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#probe_ogg_bytes_with_quota)

```rust
#[cfg(feature = "codec-ogg")]
pub fn bridge_probe_bytes(
    data: &[u8],
) -> Result<dotrs_audio::codec::OggBosInfo, dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::probe_ogg_bytes_with_quota(data, &quota)
}
```

## probe_ogg_file_with_quota

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#probe_ogg_file_with_quota)

```rust
#[cfg(all(feature = "codec-ogg", feature = "fs"))]
pub fn bridge_probe_file(
    path: &str,
) -> Result<dotrs_audio::codec::OggBosInfo, dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::probe_ogg_file_with_quota(path, &quota)
}
```

## demux_ogg_bytes

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#demux_ogg_bytes)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggBosInfo, OggDemuxOptions, OggPacket, demux_ogg_bytes};

pub fn extract_packets_from_bytes(data: &[u8]) -> CodecResult<(OggBosInfo, Vec<OggPacket>)> {
    let options = OggDemuxOptions::new();
    demux_ogg_bytes(data, &options)
}
```

## demux_ogg_file

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#demux_ogg_file)

```rust
#[cfg(all(feature = "ogg", feature = "fs"))]
pub fn extract_packets_from_file(
    path: &str,
) -> dotrs_audio_codec::CodecResult<(
    dotrs_audio_codec::OggBosInfo,
    alloc::vec::Vec<dotrs_audio_codec::OggPacket>,
)> {
    let options = dotrs_audio_codec::OggDemuxOptions::new();
    dotrs_audio_codec::demux_ogg_file(path, &options)
}
```

## demux_ogg_bytes_with_quota

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#demux_ogg_bytes_with_quota)

```rust
#[cfg(feature = "codec-ogg")]
pub fn bridge_demux_bytes(
    data: &[u8],
) -> Result<
    (
        dotrs_audio::codec::OggBosInfo,
        alloc::vec::Vec<dotrs_audio::codec::OggPacket>,
    ),
    dotrs_audio::AudioError,
> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::demux_ogg_bytes_with_quota(data, &quota)
}
```

## demux_ogg_file_with_quota

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#demux_ogg_file_with_quota)

```rust
#[cfg(all(feature = "codec-ogg", feature = "fs"))]
pub fn bridge_demux_file(
    path: &str,
) -> Result<
    (
        dotrs_audio::codec::OggBosInfo,
        alloc::vec::Vec<dotrs_audio::codec::OggPacket>,
    ),
    dotrs_audio::AudioError,
> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::codec::demux_ogg_file_with_quota(path, &quota)
}
```

## mux_ogg_bytes

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#mux_ogg_bytes)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxOptions, mux_ogg_bytes};

pub fn build_minimal_ogg(bos: &[u8], header: &[u8], audio: &[u8]) -> CodecResult<Vec<u8>> {
    let options = OggMuxOptions::new().with_stream_serial(1);
    let headers = [header];
    let data = [(audio, 960i64)];
    mux_ogg_bytes(bos, &headers, &data, &options)
}
```

## write_ogg_file

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#write_ogg_file)

```rust
#[cfg(all(feature = "ogg", feature = "fs"))]
pub fn save_minimal_ogg(
    path: &str,
    bos: &[u8],
    header: &[u8],
    audio: &[u8],
) -> dotrs_audio_codec::CodecResult<()> {
    let options = dotrs_audio_codec::OggMuxOptions::new().with_stream_serial(1);
    let headers = [header];
    let data = [(audio, 960i64)];
    dotrs_audio_codec::write_ogg_file(path, bos, &headers, &data, &options)
}
```

## mux_ogg_bytes_with_options

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#mux_ogg_bytes_with_options)

```rust
#[cfg(feature = "codec-ogg")]
pub fn bridge_mux_bytes(
    bos: &[u8],
    header: &[u8],
    audio: &[u8],
) -> Result<alloc::vec::Vec<u8>, dotrs_audio::AudioError> {
    let options = dotrs_audio::codec::OggMuxOptions::new().with_stream_serial(1);
    let headers = [header];
    let data = [(audio, 960i64)];
    dotrs_audio::codec::mux_ogg_bytes_with_options(bos, &headers, &data, &options)
}
```

## write_ogg_file_with_options

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#write_ogg_file_with_options)

```rust
#[cfg(all(feature = "codec-ogg", feature = "fs"))]
pub fn bridge_write_file(
    path: &str,
    bos: &[u8],
    header: &[u8],
    audio: &[u8],
) -> Result<(), dotrs_audio::AudioError> {
    let options = dotrs_audio::codec::OggMuxOptions::new().with_stream_serial(1);
    let headers = [header];
    let data = [(audio, 960i64)];
    dotrs_audio::codec::write_ogg_file_with_options(path, bos, &headers, &data, &options)
}
```

## identify_ogg_bos_payload

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#identify_ogg_bos_payload)

```rust
use dotrs_audio_codec::{OggStreamCodec, identify_ogg_bos_payload};

pub fn classify_bos_payload(payload: &[u8]) -> OggStreamCodec {
    identify_ogg_bos_payload(payload)
}
```

## parse_ogg_bos_info

[仕様を見る](../../docs/codec_ogg/OggProbeAndHelpers.md#parse_ogg_bos_info)

```rust
use dotrs_audio_codec::{OggBosInfo, parse_ogg_bos_info};

pub fn decode_bos_metadata(serial: u32, payload: &[u8]) -> OggBosInfo {
    parse_ogg_bos_info(serial, payload)
}
```
