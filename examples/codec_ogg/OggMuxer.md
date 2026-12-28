[サンプル集トップ](../index.md) > [codec_ogg](./index.md) > OggMuxer ｜ [仕様リファレンスへ戻る](../../docs/codec_ogg/OggMuxer.md)

# OggMuxer コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## new

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#new)

```rust
use dotrs_audio_codec::{OggMuxOptions, OggMuxer, VecWriter};

pub fn create_muxer(serial: u32, max_bytes: usize) -> OggMuxer<VecWriter> {
    let options = OggMuxOptions::new().with_stream_serial(serial);
    OggMuxer::new(VecWriter::new(max_bytes), options)
}
```

## with_default_options

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#with_default_options)

```rust
use dotrs_audio_codec::{OggMuxer, VecWriter};

pub fn create_default_muxer(max_bytes: usize) -> OggMuxer<VecWriter> {
    OggMuxer::with_default_options(VecWriter::new(max_bytes))
}
```

## pages_written

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#pages_written)

```rust
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn written_page_count(bos: &[u8]) -> CodecResult<u64> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_eos_packet(bos, 0)?;
    Ok(muxer.pages_written())
}
```

## packets_written

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#packets_written)

```rust
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn written_packet_count(bos: &[u8], data: &[u8]) -> CodecResult<u64> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_packet(bos, 0)?;
    muxer.write_packet(data, 960, true)?;
    Ok(muxer.packets_written())
}
```

## bytes_written

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#bytes_written)

```rust
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn written_byte_count(bos: &[u8]) -> CodecResult<u64> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_eos_packet(bos, 0)?;
    Ok(muxer.bytes_written())
}
```

## is_finished

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#is_finished)

```rust
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn check_finished_state(bos: &[u8]) -> CodecResult<(bool, bool)> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_packet(bos, 0)?;
    let before = muxer.is_finished();
    muxer.write_packet(&[], 0, true)?;
    let after = muxer.is_finished();
    Ok((before, after))
}
```

## stream_serial

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#stream_serial)

```rust
use dotrs_audio_codec::{OggMuxOptions, OggMuxer, VecWriter};

pub fn current_serial(serial: u32) -> u32 {
    let options = OggMuxOptions::new().with_stream_serial(serial);
    let muxer = OggMuxer::new(VecWriter::new(65_536), options);
    muxer.stream_serial()
}
```

## writer_mut

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#writer_mut)

```rust
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn inspect_current_len(bos: &[u8]) -> CodecResult<usize> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_eos_packet(bos, 0)?;
    Ok(muxer.writer_mut().as_slice().len())
}
```

## into_inner

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#into_inner)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn finish_to_bytes(bos: &[u8]) -> CodecResult<Vec<u8>> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_eos_packet(bos, 0)?;
    Ok(muxer.into_inner().into_vec())
}
```

## begin_chained_stream

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#begin_chained_stream)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxOptions, OggMuxer, VecWriter};

pub fn mux_two_chained_streams(first_bos: &[u8], second_bos: &[u8]) -> CodecResult<Vec<u8>> {
    let options = OggMuxOptions::new().with_stream_serial(10);
    let mut muxer = OggMuxer::new(VecWriter::new(65_536), options);
    muxer.write_bos_eos_packet(first_bos, 0)?;
    muxer.begin_chained_stream(11)?;
    muxer.write_bos_eos_packet(second_bos, 0)?;
    Ok(muxer.into_inner().into_vec())
}
```

## write_bos_packet

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#write_bos_packet)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn write_bos_and_data(bos: &[u8], payload: &[u8]) -> CodecResult<Vec<u8>> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_packet(bos, 0)?;
    muxer.write_packet(payload, 960, true)?;
    Ok(muxer.into_inner().into_vec())
}
```

## write_bos_eos_packet

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#write_bos_eos_packet)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn write_single_packet_stream(payload: &[u8]) -> CodecResult<Vec<u8>> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_eos_packet(payload, 0)?;
    Ok(muxer.into_inner().into_vec())
}
```

## write_header_packet

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#write_header_packet)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn write_bos_comment_and_data(
    bos: &[u8],
    comment: &[u8],
    audio: &[u8],
) -> CodecResult<Vec<u8>> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_packet(bos, 0)?;
    muxer.write_header_packet(comment)?;
    muxer.write_packet(audio, 960, true)?;
    Ok(muxer.into_inner().into_vec())
}
```

## write_packet

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#write_packet)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn write_two_audio_packets(
    bos: &[u8],
    first: &[u8],
    second: &[u8],
) -> CodecResult<Vec<u8>> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_packet(bos, 0)?;
    muxer.write_packet(first, 960, false)?;
    muxer.write_packet(second, 1_920, true)?;
    Ok(muxer.into_inner().into_vec())
}
```

## flush_page

[仕様を見る](../../docs/codec_ogg/OggMuxer.md#flush_page)

```rust
use alloc::vec::Vec;
use dotrs_audio_codec::{CodecResult, OggMuxer, VecWriter};

pub fn write_and_flush_explicitly(
    bos: &[u8],
    first: &[u8],
    second: &[u8],
) -> CodecResult<Vec<u8>> {
    let mut muxer = OggMuxer::with_default_options(VecWriter::new(65_536));
    muxer.write_bos_packet(bos, 0)?;
    muxer.write_packet(first, 960, false)?;
    muxer.flush_page()?;
    muxer.write_packet(second, 1_920, true)?;
    Ok(muxer.into_inner().into_vec())
}
```
