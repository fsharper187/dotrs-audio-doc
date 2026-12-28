[サンプル集トップ](../../index.md) > [codec_aiff_au](../index.md) > AuSampleEncoding ｜ [仕様リファレンスへ戻る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md)

# AuSampleEncoding コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## code

[仕様を見る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md#code)

```rust
use dotrs_audio::codec::AuSampleEncoding;

// AU ヘッダの encoding コード値を取得する
pub const ALAW_CODE: u32 = AuSampleEncoding::G711ALaw.code();
```

## from_code

[仕様を見る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md#from_code)

```rust
use dotrs_audio::codec::AuSampleEncoding;

// AU ヘッダのコード値から列挙値へ変換する
pub const fn decode_code(code: u32) -> Option<AuSampleEncoding> {
    AuSampleEncoding::from_code(code)
}
```

## bytes_per_sample

[仕様を見る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md#bytes_per_sample)

```rust
use dotrs_audio::codec::AuSampleEncoding;

// 1 サンプルあたりの格納バイト数を取得する
pub const PCM24_BYTES: u32 = AuSampleEncoding::LpcmI24Be.bytes_per_sample();
```

## bits_per_sample

[仕様を見る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md#bits_per_sample)

```rust
use dotrs_audio::codec::AuSampleEncoding;

// 1 サンプルあたりのビット深度を取得する
pub const FLOAT64_BITS: u16 = AuSampleEncoding::IeeeFloat64Be.bits_per_sample();
```

## to_wave_encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md#to_wave_encoding)

```rust
use dotrs_audio::codec::{AuSampleEncoding, WaveSampleEncoding};

// 共通 WaveSampleEncoding へ変換する
pub const fn to_common(enc: AuSampleEncoding) -> WaveSampleEncoding {
    enc.to_wave_encoding()
}
```

## from_wave_encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AuSampleEncoding.md#from_wave_encoding)

```rust
use dotrs_audio::codec::{AuSampleEncoding, WaveSampleEncoding};

// 共通 WaveSampleEncoding から AU 固有形式へ変換する
pub const fn from_common(enc: WaveSampleEncoding) -> Option<AuSampleEncoding> {
    AuSampleEncoding::from_wave_encoding(enc)
}
```
