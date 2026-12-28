[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > Mp3TagTypes ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/Mp3TagTypes.md)

# Mp3TagTypes コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## basic_usage

[仕様を見る](../../../docs/codec_mp3/types/Mp3TagTypes.md)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, Id3v2SkipResult, SliceReader, skip_leading_id3v2};

fn inspect_leading_tags(mp3_bytes: &[u8]) -> CodecResult<(u64, Option<u16>)> {
    let mut reader = SliceReader::new(mp3_bytes);
    let quota = CodecQuota::new();
    let res: Id3v2SkipResult = skip_leading_id3v2(&mut reader, mp3_bytes.len() as u64, &quota)?;
    let delay = res.itun_smpb.map(|itun| itun.encoder_delay);
    Ok((res.audio_start_offset, delay))
}
```
