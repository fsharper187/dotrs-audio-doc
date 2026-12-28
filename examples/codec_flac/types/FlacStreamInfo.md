[サンプル集トップ](../../index.md) > [codec_flac](../index.md) > FlacStreamInfo ｜ [仕様リファレンスへ戻る](../../../docs/codec_flac/types/FlacStreamInfo.md)

# FlacStreamInfo コード例

全コード例は外部クレート依存ゼロ・`unsafe` ゼロ・Panic-Free・添字ゼロ規約に準拠しています。

## parse_bytes

[仕様を見る](../../../docs/codec_flac/types/FlacStreamInfo.md#parse_bytes)

```rust
use dotrs_audio_codec::{CodecQuota, CodecResult, FLAC_STREAMINFO_BYTES, FlacStreamInfo};

pub fn parse_streaminfo(raw: &[u8; FLAC_STREAMINFO_BYTES]) -> CodecResult<FlacStreamInfo> {
    let quota = CodecQuota::new();
    FlacStreamInfo::parse_bytes(raw, &quota)
}
```

## encode_bytes

[仕様を見る](../../../docs/codec_flac/types/FlacStreamInfo.md#encode_bytes)

```rust
use dotrs_audio_codec::{FLAC_STREAMINFO_BYTES, FlacStreamInfo};

pub const fn roundtrip_bytes(info: &FlacStreamInfo) -> [u8; FLAC_STREAMINFO_BYTES] {
    info.encode_bytes()
}
```

## has_md5

[仕様を見る](../../../docs/codec_flac/types/FlacStreamInfo.md#has_md5)

```rust
use dotrs_audio_codec::FlacStreamInfo;

pub const fn check_md5_present(info: &FlacStreamInfo) -> bool {
    info.has_md5()
}
```
