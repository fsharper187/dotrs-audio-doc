[サンプル集トップ](../../index.md) > [codec_alac](../index.md) > CafContainerTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_alac/types/CafContainerTypes.md)

# `CafContainerTypes` コード例

[仕様を見る](../../../docs/codec_alac/types/CafContainerTypes.md)

## basic_usage

```rust
use dotrs_audio_codec::{
    CafAudioDescription, CodecQuota, CodecResult, ParsedCafContainer, SliceReader,
    parse_caf_container,
};

pub fn inspect_caf_summary(bytes: &[u8]) -> CodecResult<(CafAudioDescription, usize, Option<u32>)> {
    let mut reader = SliceReader::new(bytes);
    let quota = CodecQuota::new();
    let parsed: ParsedCafContainer = parse_caf_container(&mut reader, &quota)?;
    let packet_count = parsed
        .pakt
        .as_ref()
        .map(|table| table.packet_sizes.len())
        .unwrap_or(0);
    Ok((parsed.desc, packet_count, parsed.channel_layout_tag))
}
```
