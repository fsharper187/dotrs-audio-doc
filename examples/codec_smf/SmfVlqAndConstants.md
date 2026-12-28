[サンプル集トップ](../index.md) > [codec_smf](./index.md) > SmfVlqAndConstants ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/SmfVlqAndConstants.md)

# `SmfVlqAndConstants` コード例

## read_vlq_u32

[仕様へ戻る](../../docs/codec_smf/SmfVlqAndConstants.md#read_vlq_u32)

```rust
use dotrs_audio::codec::{
    SMF_DEFAULT_TEMPO_US_PER_QN, SMF_HEADER_MAGIC, SMF_TRACK_MAGIC, read_vlq_u32,
};

pub fn decode_delta_time(raw: &[u8]) -> Option<(u32, usize, [u8; 4], [u8; 4], u32)> {
    let mut pos = 0usize;
    let delta = read_vlq_u32(raw, &mut pos).ok()?;
    Some((
        delta,
        pos,
        SMF_HEADER_MAGIC,
        SMF_TRACK_MAGIC,
        SMF_DEFAULT_TEMPO_US_PER_QN,
    ))
}
```

## write_vlq_u32

[仕様へ戻る](../../docs/codec_smf/SmfVlqAndConstants.md#write_vlq_u32)

```rust
extern crate alloc;
use alloc::vec::Vec;
use dotrs_audio::codec::{SMF_VLQ_MAX, write_vlq_u32};

pub fn encode_delta_time(val: u32) -> Option<Vec<u8>> {
    if val > SMF_VLQ_MAX {
        return None;
    }
    let mut out = Vec::new();
    write_vlq_u32(val, &mut out).ok()?;
    Some(out)
}
```
