[サンプル集トップ](../index.md) > [codec_aiff_au](./index.md) > Ieee80Conversion ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/Ieee80Conversion.md)

# Ieee80Conversion コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## decode_ieee80_f64

[仕様を見る](../../docs/codec_aiff_au/Ieee80Conversion.md#decode_ieee80_f64)

```rust
use dotrs_audio::codec::{decode_ieee80_f64, encode_ieee80_f64};

// 80-bit IEEE 754 BE 10 バイトを f64 へ復号する
pub const fn roundtrip_f64(value: f64) -> f64 {
    let raw: [u8; 10] = encode_ieee80_f64(value);
    decode_ieee80_f64(&raw)
}
```

## decode_ieee80_sample_rate

[仕様を見る](../../docs/codec_aiff_au/Ieee80Conversion.md#decode_ieee80_sample_rate)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, decode_ieee80_sample_rate};

// COMM.sampleRate フィールドを検証付きで u32 Hz へ復号する
pub const fn parse_rate(raw: &[u8; 10]) -> CodecResult<u32> {
    let quota = CodecQuota::new();
    decode_ieee80_sample_rate(raw, &quota)
}
```

## encode_ieee80_f64

[仕様を見る](../../docs/codec_aiff_au/Ieee80Conversion.md#encode_ieee80_f64)

```rust
use dotrs_audio::codec::encode_ieee80_f64;

// f64 値を const コンテキストで 80-bit IEEE 754 BE 10 バイトへ変換する
pub const RATE_44100_BYTES: [u8; 10] = encode_ieee80_f64(44_100.0);
```

## encode_ieee80_u32

[仕様を見る](../../docs/codec_aiff_au/Ieee80Conversion.md#encode_ieee80_u32)

```rust
use dotrs_audio::codec::encode_ieee80_u32;

// u32 サンプルレートを 80-bit IEEE 754 BE 10 バイトへ変換する
pub const RATE_48000_BYTES: [u8; 10] = encode_ieee80_u32(48_000);
```
