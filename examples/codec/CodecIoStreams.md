[サンプル集トップ](../index.md) > [codec](./index.md) > CodecIoStreams ｜ [仕様リファレンスへ戻る](../../docs/codec/CodecIoStreams.md)

# CodecIoStreams コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## slicereader_new

[仕様を見る](../../docs/codec/CodecIoStreams.md#slicereader_new)

```rust
use dotrs_audio::codec::SliceReader;

fn create_reader(bytes: &[u8]) -> SliceReader<'_> {
    SliceReader::new(bytes)
}
```

## slicereader_remaining_len

[仕様を見る](../../docs/codec/CodecIoStreams.md#slicereader_remaining_len)

```rust
use dotrs_audio::codec::SliceReader;

fn unread_bytes(reader: &SliceReader<'_>) -> usize {
    reader.remaining_len()
}
```

## slicereader_as_slice

[仕様を見る](../../docs/codec/CodecIoStreams.md#slicereader_as_slice)

```rust
use dotrs_audio::codec::SliceReader;

fn raw_slice<'a>(reader: &SliceReader<'a>) -> &'a [u8] {
    reader.as_slice()
}
```

## vecwriter_new

[仕様を見る](../../docs/codec/CodecIoStreams.md#vecwriter_new)

```rust
use dotrs_audio::codec::VecWriter;

fn create_writer() -> VecWriter {
    VecWriter::new(1024 * 1024)
}
```

## vecwriter_with_capacity_capped

[仕様を見る](../../docs/codec/CodecIoStreams.md#vecwriter_with_capacity_capped)

```rust
use dotrs_audio::codec::VecWriter;

fn create_preallocated(hint: usize) -> VecWriter {
    VecWriter::with_capacity_capped(hint, 16 * 1024 * 1024)
}
```

## vecwriter_len

[仕様を見る](../../docs/codec/CodecIoStreams.md#vecwriter_len)

```rust
use dotrs_audio::codec::VecWriter;

fn written_len(writer: &VecWriter) -> usize {
    writer.len()
}
```

## vecwriter_is_empty

[仕様を見る](../../docs/codec/CodecIoStreams.md#vecwriter_is_empty)

```rust
use dotrs_audio::codec::VecWriter;

fn empty(writer: &VecWriter) -> bool {
    writer.is_empty()
}
```

## vecwriter_as_slice

[仕様を見る](../../docs/codec/CodecIoStreams.md#vecwriter_as_slice)

```rust
use dotrs_audio::codec::VecWriter;

fn borrow_output(writer: &VecWriter) -> &[u8] {
    writer.as_slice()
}
```

## vecwriter_into_vec

[仕様を見る](../../docs/codec/CodecIoStreams.md#vecwriter_into_vec)

```rust
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecResult, CodecWrite, VecWriter};

fn build_header() -> CodecResult<Vec<u8>> {
    let mut writer = VecWriter::new(64);
    writer.write_all_bytes(b"RIFF")?;
    Ok(writer.into_vec())
}
```

## filereader_open

[仕様を見る](../../docs/codec/CodecIoStreams.md#filereader_open)

```rust
#[cfg(feature = "fs")]
fn open_input(path: &str) -> dotrs_audio::codec::CodecResult<dotrs_audio::codec::FileReader> {
    dotrs_audio::codec::FileReader::open(path)
}
```

## filereader_from_file

[仕様を見る](../../docs/codec/CodecIoStreams.md#filereader_from_file)

```rust
#[cfg(feature = "fs")]
fn wrap_reader(file: dotrs::System::IO::File) -> dotrs_audio::codec::FileReader {
    dotrs_audio::codec::FileReader::from_file(file)
}
```

## filewriter_create

[仕様を見る](../../docs/codec/CodecIoStreams.md#filewriter_create)

```rust
#[cfg(feature = "fs")]
fn create_output(path: &str) -> dotrs_audio::codec::CodecResult<dotrs_audio::codec::FileWriter> {
    dotrs_audio::codec::FileWriter::create(path)
}
```

## filewriter_from_file

[仕様を見る](../../docs/codec/CodecIoStreams.md#filewriter_from_file)

```rust
#[cfg(feature = "fs")]
fn wrap_writer(file: dotrs::System::IO::File) -> dotrs_audio::codec::FileWriter {
    dotrs_audio::codec::FileWriter::from_file(file)
}
```
