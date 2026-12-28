[サンプル集トップ](../../index.md) > [codec](../index.md) > CodecIoTraits ｜ [仕様リファレンスへ戻る](../../../docs/codec/types/CodecIoTraits.md)

# CodecIoTraits コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec/types/CodecIoTraits.md)

```rust
use dotrs_audio::codec::{CodecRead, CodecReadSeek, CodecResult, CodecSeek, CodecWrite, SliceReader, VecWriter};

fn copy_fourcc(reader: &mut dyn CodecReadSeek, writer: &mut dyn CodecWrite) -> CodecResult<[u8; 4]> {
    let start = reader.position()?;
    let mut tag = [0u8; 4];
    reader.read_exact_bytes(&mut tag)?;
    writer.write_all_bytes(&tag)?;
    writer.write_zero_bytes(4)?;
    writer.flush_bytes()?;
    let _ = reader.seek_abs(start)?;
    Ok(tag)
}

fn demo(input: &[u8]) -> CodecResult<(Option<u64>, [u8; 4])> {
    let mut reader = SliceReader::new(input);
    let mut writer = VecWriter::new(64);
    let total = reader.stream_len()?;
    let tag = copy_fourcc(&mut reader, &mut writer)?;
    Ok((total, tag))
}
```
