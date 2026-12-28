[仕様トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisIdentAndSetup ｜ [この型のコード例一覧へ](../../../examples/codec_vorbis/types/VorbisIdentAndSetup.md)

# VorbisIdentAndSetup

Vorbis I の Identification ヘッダ（Packet 1）、Setup ヘッダ（Packet 3）、およびモード定義構造体（計 3 シンボル: `VorbisIdentHeader`, `VorbisSetup`, `VorbisMode`）を定義するページです。

- **収録公開シンボル（3 件）**: `VorbisIdentHeader`, `VorbisSetup`, `VorbisMode`
- **公開パス**: `dotrs_audio_codec::{VorbisIdentHeader, VorbisSetup, VorbisMode}` / `dotrs_audio::codec::{VorbisIdentHeader, VorbisSetup, VorbisMode}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis` / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisCodebook`](./VorbisCodebook.md) / [`VorbisFloor`](./VorbisFloorTypes.md) / [`VorbisResidue`](./VorbisResidueTypes.md) / [`VorbisMapping`](./VorbisMappingTypes.md)

## 型定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct VorbisIdentHeader {
    pub version: u32,
    pub channels: u8,
    pub sample_rate: u32,
    pub bitrate_maximum: i32,
    pub bitrate_nominal: i32,
    pub bitrate_minimum: i32,
    pub blocksize_0: u16,
    pub blocksize_1: u16,
}

#[derive(Clone, Debug)]
pub struct VorbisSetup {
    pub codebooks: Vec<VorbisCodebook>,
    pub floors: Vec<VorbisFloor>,
    pub residues: Vec<VorbisResidue>,
    pub mappings: Vec<VorbisMapping>,
    pub modes: Vec<VorbisMode>,
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct VorbisMode {
    pub blockflag: bool,
    pub mapping: u8,
}
```

## API 詳細

### vorbisidentheader_parse_packet

[コード例を見る](../../../examples/codec_vorbis/types/VorbisIdentAndSetup.md#vorbisidentheader_parse_packet)

```rust
pub fn parse_packet(packet: &[u8], quota: &CodecQuota) -> CodecResult<Self>
```

Packet 1（固定 30 バイト）を解析・検証します。先頭 7 バイトが `VORBIS_PACKET_IDENTIFICATION`、`version == 0`、ブロックサイズ指数が `6 <= exp0 <= exp1 <= 13`、末尾バイトの `framing_flag & 1 != 0` であること、およびチャネル数・サンプルレートのクォータを検証します。

### vorbissetup_parse_packet

[コード例を見る](../../../examples/codec_vorbis/types/VorbisIdentAndSetup.md#vorbissetup_parse_packet)

```rust
pub fn parse_packet(
    packet: &[u8],
    ident: &VorbisIdentHeader,
    quota: &CodecQuota,
) -> CodecResult<Self>
```

Packet 3 を単一の連続 LSB-first ビットリーダで解析します。`VORBIS_PACKET_SETUP` 識別子、コードブック、time_domain_transform（全 `0`）、Floor 0/1、Residue 0/1/2、Mapping 0、Mode、終端 `framing_bit == 1` を厳密に検証します。

## VorbisMode

`VorbisMode` はメソッドを持たない純粋データ構造体です。`blockflag` が `true` の場合は長ブロックモード（`blocksize_1`）、`false` の場合は短ブロックモード（`blocksize_0`）を表し、`mapping` は `VorbisSetup::mappings` のインデックスを示します。利用例は [コード例ページ](../../../examples/codec_vorbis/types/VorbisIdentAndSetup.md) を参照してください。
