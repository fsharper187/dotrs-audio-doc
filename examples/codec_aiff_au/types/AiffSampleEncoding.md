[サンプル集トップ](../../index.md) > [codec_aiff_au](../index.md) > AiffSampleEncoding ｜ [仕様リファレンスへ戻る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md)

# AiffSampleEncoding コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## to_wave_encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md#to_wave_encoding)

```rust
use dotrs_audio::codec::{AiffSampleEncoding, WaveSampleEncoding};

// AIFF 固有の符号化形式を共通 WaveSampleEncoding へ変換する
pub const fn to_common(enc: AiffSampleEncoding) -> WaveSampleEncoding {
    enc.to_wave_encoding()
}
```

## from_wave_encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md#from_wave_encoding)

```rust
use dotrs_audio::codec::{AiffSampleEncoding, WaveSampleEncoding};

// 共通 WaveSampleEncoding から AIFF 固有の符号化形式へ変換する
pub const fn from_common(enc: WaveSampleEncoding) -> Option<AiffSampleEncoding> {
    AiffSampleEncoding::from_wave_encoding(enc)
}
```

## is_uncompressed_be_lpcm

[仕様を見る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md#is_uncompressed_be_lpcm)

```rust
use dotrs_audio::codec::AiffSampleEncoding;

// 標準 AIFF に格納できる非圧縮 Big-Endian LPCM か判定する
pub const fn can_use_plain_aiff(enc: AiffSampleEncoding) -> bool {
    enc.is_uncompressed_be_lpcm()
}
```

## default_aifc_fourcc

[仕様を見る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md#default_aifc_fourcc)

```rust
use dotrs_audio::codec::AiffSampleEncoding;

// AIFC 書き出し時の既定 FourCC を取得する
pub const IMA4_FOURCC: [u8; 4] = AiffSampleEncoding::Ima4Adpcm.default_aifc_fourcc();
```

## comm_sample_size

[仕様を見る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md#comm_sample_size)

```rust
use dotrs_audio::codec::AiffSampleEncoding;

// COMM.sampleSize フィールドのビット深度値を取得する
pub const PCM24_BITS: i16 = AiffSampleEncoding::LpcmI24Be.comm_sample_size();
```

## default_compression_name

[仕様を見る](../../../docs/codec_aiff_au/types/AiffSampleEncoding.md#default_compression_name)

```rust
use dotrs_audio::codec::AiffSampleEncoding;

// AIFC の既定 compressionName 本文バイト列を取得する
pub const fn comp_name(enc: AiffSampleEncoding) -> &'static [u8] {
    enc.default_compression_name()
}
```
