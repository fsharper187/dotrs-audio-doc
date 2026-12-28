[サンプル集トップ](../../index.md) > [codec_wav](../index.md) > Wave64Guids ｜ [仕様リファレンスへ戻る](../../../docs/codec_wav/types/Wave64Guids.md)

# Wave64Guids コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec_wav/types/Wave64Guids.md)

```rust
use dotrs_audio::codec::{GUID_W64_RIFF, GUID_W64_WAVE};

fn looks_like_wave64_header(header: &[u8]) -> bool {
    header.len() >= 40
        && header.get(0..16) == Some(GUID_W64_RIFF.as_slice())
        && header.get(24..40) == Some(GUID_W64_WAVE.as_slice())
}
```
