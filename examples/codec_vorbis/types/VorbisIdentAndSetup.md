[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisIdentAndSetup ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisIdentAndSetup.md)

# VorbisIdentAndSetup コード例

## vorbisidentheader_parse_packet

[仕様を見る](../../../docs/codec_vorbis/types/VorbisIdentAndSetup.md#vorbisidentheader_parse_packet)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, VorbisIdentHeader};

pub fn parse_ident(pkt: &[u8]) -> CodecResult<(u8, u32)> {
    let quota = CodecQuota::new();
    let ident = VorbisIdentHeader::parse_packet(pkt, &quota)?;
    Ok((ident.channels, ident.sample_rate))
}
```

## vorbissetup_parse_packet

[仕様を見る](../../../docs/codec_vorbis/types/VorbisIdentAndSetup.md#vorbissetup_parse_packet)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, VorbisIdentHeader, VorbisSetup};

pub fn parse_setup(ident_pkt: &[u8], setup_pkt: &[u8]) -> CodecResult<(usize, usize)> {
    let quota = CodecQuota::new();
    let ident = VorbisIdentHeader::parse_packet(ident_pkt, &quota)?;
    let setup = VorbisSetup::parse_packet(setup_pkt, &ident, &quota)?;
    Ok((setup.codebooks.len(), setup.modes.len()))
}
```

## basic_usage

[仕様を見る](../../../docs/codec_vorbis/types/VorbisIdentAndSetup.md)

```rust
use dotrs_audio::codec::VorbisMode;

pub fn inspect_mode() -> (bool, u8) {
    let mode = VorbisMode {
        blockflag: true,
        mapping: 0,
    };
    (mode.blockflag, mode.mapping)
}
```
