[サンプル集トップ](../index.md) > [codec_smf](./index.md) > SmfParserAndWriter ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/SmfParserAndWriter.md)

# `SmfParserAndWriter` コード例

## parse_smf_bytes

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#parse_smf_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, SmfFile, parse_smf_bytes};

pub fn load_smf(bytes: &[u8]) -> Option<SmfFile> {
    let quota = CodecQuota::new();
    parse_smf_bytes(bytes, &quota).ok()
}
```

## parse_smf_reader

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#parse_smf_reader)

```rust
use dotrs_audio::codec::{CodecQuota, SliceReader, SmfFile, parse_smf_reader};

pub fn load_smf_from_reader(bytes: &[u8]) -> Option<SmfFile> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    parse_smf_reader(&mut reader, &quota).ok()
}
```

## parse_smf_file

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#parse_smf_file)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn load_smf_file(path: &str) -> Option<usize> {
    let quota = dotrs_audio::codec::CodecQuota::new();
    let smf = dotrs_audio::codec::parse_smf_file(path, &quota).ok()?;
    Some(smf.tracks.len())
}
```

## encode_smf_bytes

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#encode_smf_bytes)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecQuota, SmfFile, encode_smf_bytes};

pub fn save_smf_to_vec(smf: &SmfFile) -> Option<Vec<u8>> {
    let quota = CodecQuota::new();
    encode_smf_bytes(smf, &quota).ok()
}
```

## write_smf_to_writer

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#write_smf_to_writer)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{CodecQuota, SmfFile, VecWriter, write_smf_to_writer};

pub fn write_smf_with_vec_writer(smf: &SmfFile) -> Option<Vec<u8>> {
    let quota = CodecQuota::new();
    let mut writer = VecWriter::new(quota.max_memory_encode_bytes());
    write_smf_to_writer(&mut writer, smf, &quota).ok()?;
    Some(writer.into_vec())
}
```

## write_smf_file

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#write_smf_file)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn save_smf_file(path: &str, smf: &dotrs_audio::codec::SmfFile) -> bool {
    let quota = dotrs_audio::codec::CodecQuota::new();
    dotrs_audio::codec::write_smf_file(path, smf, &quota).is_ok()
}
```

## parse_smf_bytes_with_quota

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#parse_smf_bytes_with_quota)

```rust
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{SmfFile, parse_smf_bytes_with_quota};

pub fn facade_parse_smf(bytes: &[u8]) -> Option<SmfFile> {
    let quota = AudioQuota::default();
    parse_smf_bytes_with_quota(bytes, &quota).ok()
}
```

## parse_smf_file_with_quota

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#parse_smf_file_with_quota)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn facade_parse_smf_file(path: &str) -> Option<usize> {
    let quota = dotrs_audio::AudioQuota::default();
    let smf = dotrs_audio::codec::parse_smf_file_with_quota(path, &quota).ok()?;
    Some(smf.tracks.len())
}
```

## encode_smf_bytes_with_quota

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#encode_smf_bytes_with_quota)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{SmfFile, encode_smf_bytes_with_quota};

pub fn facade_encode_smf(smf: &SmfFile) -> Option<Vec<u8>> {
    let quota = AudioQuota::default();
    encode_smf_bytes_with_quota(smf, &quota).ok()
}
```

## write_smf_file_with_quota

[仕様へ戻る](../../docs/codec_smf/SmfParserAndWriter.md#write_smf_file_with_quota)

```rust
#[cfg(all(feature = "codec-smf", feature = "fs"))]
pub fn facade_write_smf_file(path: &str, smf: &dotrs_audio::codec::SmfFile) -> bool {
    let quota = dotrs_audio::AudioQuota::default();
    dotrs_audio::codec::write_smf_file_with_quota(path, smf, &quota).is_ok()
}
```
