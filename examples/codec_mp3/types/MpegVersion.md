[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > MpegVersion ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/MpegVersion.md)

# MpegVersion コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## is_lsf

[仕様を見る](../../../docs/codec_mp3/types/MpegVersion.md#is_lsf)

```rust
use dotrs_audio_codec::MpegVersion;

fn check_lsf(version: MpegVersion) -> bool {
    version.is_lsf()
}
```

## granules_per_frame

[仕様を見る](../../../docs/codec_mp3/types/MpegVersion.md#granules_per_frame)

```rust
use dotrs_audio_codec::MpegVersion;

fn count_granules(version: MpegVersion) -> usize {
    version.granules_per_frame()
}
```

## samples_per_frame

[仕様を見る](../../../docs/codec_mp3/types/MpegVersion.md#samples_per_frame)

```rust
use dotrs_audio_codec::MpegVersion;

fn count_frame_samples(version: MpegVersion) -> u32 {
    version.samples_per_frame()
}
```

## main_data_begin_bits

[仕様を見る](../../../docs/codec_mp3/types/MpegVersion.md#main_data_begin_bits)

```rust
use dotrs_audio_codec::MpegVersion;

fn main_data_width(version: MpegVersion) -> usize {
    version.main_data_begin_bits()
}
```

## from_bits

[仕様を見る](../../../docs/codec_mp3/types/MpegVersion.md#from_bits)

```rust
use dotrs_audio_codec::MpegVersion;

fn decode_version_id(raw_bits: u8) -> Option<MpegVersion> {
    MpegVersion::from_bits(raw_bits)
}
```
