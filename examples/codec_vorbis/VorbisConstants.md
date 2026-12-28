[サンプル集トップ](../index.md) > [codec_vorbis](./index.md) > VorbisConstants ｜ [仕様リファレンスへ戻る](../../docs/codec_vorbis/VorbisConstants.md)

# VorbisConstants コード例

## basic_usage

[仕様を見る](../../docs/codec_vorbis/VorbisConstants.md)

```rust
use dotrs_audio::codec::{
    CB_FLOOR1_DELTA, CB_RESIDUE_CLASS, CB_RESIDUE_COARSE, CB_RESIDUE_FINE, CB_RESIDUE_MEDIUM,
    LATTICE_BASE, LATTICE_ENTRIES, RESIDUE_ENC_PARTITION_SIZE, VORBIS_CODEBOOK_SYNC,
    VORBIS_DEFAULT_BLOCKSIZE_0, VORBIS_DEFAULT_BLOCKSIZE_1, VORBIS_DEFAULT_QUALITY,
    VORBIS_DEFAULT_VENDOR_STRING, VORBIS_ENC_CODEBOOK_COUNT, VORBIS_FLOOR1_MAX_POSTS,
    VORBIS_MAX_ENCODE_CHANNELS, VORBIS_MAX_ENCODE_SAMPLE_RATE, VORBIS_MAX_QUALITY,
    VORBIS_MIN_QUALITY, VORBIS_PACKET_COMMENT, VORBIS_PACKET_IDENTIFICATION, VORBIS_PACKET_SETUP,
};

pub fn verify_constants_summary() -> (usize, u32, usize, u16, u16, f32, bool) {
    let cb_ids_ok = CB_FLOOR1_DELTA == 0
        && CB_RESIDUE_CLASS == 1
        && CB_RESIDUE_COARSE == 2
        && CB_RESIDUE_MEDIUM == 3
        && CB_RESIDUE_FINE == 4
        && VORBIS_ENC_CODEBOOK_COUNT == 5;
    let lattice_ok = (LATTICE_BASE as usize).saturating_mul(LATTICE_BASE as usize) == LATTICE_ENTRIES
        && RESIDUE_ENC_PARTITION_SIZE == 16
        && VORBIS_FLOOR1_MAX_POSTS == 65;
    let packets_ok = VORBIS_PACKET_IDENTIFICATION.first().copied() == Some(0x01)
        && VORBIS_PACKET_COMMENT.first().copied() == Some(0x03)
        && VORBIS_PACKET_SETUP.first().copied() == Some(0x05);
    let limits_ok = VORBIS_MAX_ENCODE_CHANNELS == 8
        && VORBIS_MAX_ENCODE_SAMPLE_RATE == 200_000
        && VORBIS_MIN_QUALITY < VORBIS_DEFAULT_QUALITY
        && VORBIS_DEFAULT_QUALITY < VORBIS_MAX_QUALITY
        && !VORBIS_DEFAULT_VENDOR_STRING.is_empty();
    (
        VORBIS_ENC_CODEBOOK_COUNT,
        VORBIS_CODEBOOK_SYNC,
        LATTICE_ENTRIES,
        VORBIS_DEFAULT_BLOCKSIZE_0,
        VORBIS_DEFAULT_BLOCKSIZE_1,
        VORBIS_DEFAULT_QUALITY,
        cb_ids_ok && lattice_ok && packets_ok && limits_ok,
    )
}
```
