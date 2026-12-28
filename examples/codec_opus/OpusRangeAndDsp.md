[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OpusRangeAndDsp ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OpusRangeAndDsp.md)

# OpusRangeAndDsp コード例

各セクションは [OpusRangeAndDsp 仕様](../../docs/codec_opus/OpusRangeAndDsp.md) の同名アンカーに対応します。

## rangedecoder_new

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_new)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_new(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _len = dec.storage();
}
```

## rangedecoder_shrink_storage

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_shrink_storage)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_shrink_storage(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    dec.shrink_storage(dec.storage().saturating_sub(2));
}
```

## rangedecoder_storage

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_storage)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_storage(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _bytes = dec.storage();
}
```

## rangedecoder_forward_offset

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_forward_offset)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_forward_offset(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _off = dec.forward_offset();
}
```

## rangedecoder_end_offset

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_end_offset)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_end_offset(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let _ = dec.decode_raw_bits(8);
    let _end_off = dec.end_offset();
}
```

## rangedecoder_has_error

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_has_error)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_has_error(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _err = dec.has_error();
}
```

## rangedecoder_rng

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_rng)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_rng(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _rng = dec.rng();
}
```

## rangedecoder_tell

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_tell)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_tell(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _bits = dec.tell();
}
```

## rangedecoder_tell_frac

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_tell_frac)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_tell_frac(data: &[u8]) {
    let dec = RangeDecoder::new(data);
    let _bits_q3 = dec.tell_frac();
}
```

## rangedecoder_decode

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let ft = 10u32;
    let freq = dec.decode(ft);
    if freq < 4 {
        dec.update(0, 4, ft);
    } else {
        dec.update(4, 10, ft);
    }
}
```

## rangedecoder_decode_bin

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_bin)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_bin(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let freq = dec.decode_bin(4);
    if freq < 8 {
        dec.update(0, 8, 16);
    } else {
        dec.update(8, 16, 16);
    }
}
```

## rangedecoder_update

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_update)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_update(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let _freq = dec.decode(8);
    dec.update(0, 4, 8);
}
```

## rangedecoder_decode_bit_logp

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_bit_logp)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_bit_logp(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let _bit = dec.decode_bit_logp(1);
}
```

## rangedecoder_decode_icdf

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_icdf)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_icdf(data: &[u8]) {
    let icdf = [192u8, 64u8, 0u8];
    let mut dec = RangeDecoder::new(data);
    let _sym = dec.decode_icdf(&icdf, 8);
}
```

## rangedecoder_decode_icdf16

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_icdf16)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_icdf16(data: &[u8]) {
    let icdf = [4096u16, 1024u16, 0u16];
    let mut dec = RangeDecoder::new(data);
    let _sym = dec.decode_icdf16(&icdf, 13);
}
```

## rangedecoder_decode_raw_bits

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_raw_bits)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_raw_bits(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let _raw = dec.decode_raw_bits(5);
}
```

## rangedecoder_decode_uint

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_uint)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_uint(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let Ok(val) = dec.decode_uint(100) else {
        return;
    };
    let _ = val;
}
```

## rangedecoder_decode_laplace

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_laplace)

```rust
use dotrs_audio_codec::RangeDecoder;

fn example_rd_decode_laplace(data: &[u8]) {
    let mut dec = RangeDecoder::new(data);
    let _sym = dec.decode_laplace(16_384, 8_192);
}
```

## opusrangeencoder_new

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_new)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_new() {
    let enc = OpusRangeEncoder::new();
    let _bits = enc.tell();
}
```

## opusrangeencoder_with_capacity

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_with_capacity)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_with_capacity() {
    let enc = OpusRangeEncoder::with_capacity(512);
    let _err = enc.has_error();
}
```

## opusrangeencoder_reset

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_reset)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_reset() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_logp(true, 1);
    enc.reset();
}
```

## opusrangeencoder_tell

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_tell)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_tell() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_bit_logp(1, 2);
    let _bits = enc.tell();
}
```

## opusrangeencoder_tell_frac

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_tell_frac)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_tell_frac() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_bit_logp(0, 1);
    let _bits_q3 = enc.tell_frac();
}
```

## opusrangeencoder_has_error

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_has_error)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_has_error() {
    let enc = OpusRangeEncoder::new();
    let _err = enc.has_error();
}
```

## opusrangeencoder_approx_bytes

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_approx_bytes)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_approx_bytes() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_raw_bits(0x1F, 5);
    let _approx = enc.approx_bytes();
}
```

## opusrangeencoder_snapshot

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_snapshot)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_snapshot() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_logp(false, 1);
    let saved = enc.snapshot();
    enc.encode_logp(true, 1);
    let _ = saved.tell();
}
```

## opusrangeencoder_encode_symbol

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_symbol)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_symbol() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_symbol(0, 4, 10);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_bin

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_bin)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_bin() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_bin(0, 8, 4);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_logp

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_logp)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_logp() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_logp(true, 2);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_bit_logp

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_bit_logp)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_bit_logp() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_bit_logp(1, 2);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_icdf

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_icdf)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_icdf() {
    let icdf = [192u8, 64u8, 0u8];
    let mut enc = OpusRangeEncoder::new();
    enc.encode_icdf(1, &icdf, 8);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_icdf16

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_icdf16)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_icdf16() {
    let icdf = [4096u16, 1024u16, 0u16];
    let mut enc = OpusRangeEncoder::new();
    enc.encode_icdf16(0, &icdf, 13);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_raw_bits

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_raw_bits)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_raw_bits() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_raw_bits(0b10110, 5);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_encode_uint

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_uint)

```rust
use dotrs_audio_codec::{OpusRangeEncoder, RangeDecoder};

fn example_re_encode_uint() {
    let mut enc = OpusRangeEncoder::new();
    if enc.encode_uint(42, 100).is_err() {
        return;
    }
    let bytes = enc.finish_vbr();
    let mut dec = RangeDecoder::new(&bytes);
    let _decoded = dec.decode_uint(100);
}
```

## opusrangeencoder_encode_laplace

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_laplace)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_encode_laplace() {
    let mut enc = OpusRangeEncoder::new();
    let _clamped = enc.encode_laplace(-3, 16_384, 8_192);
    let _bytes = enc.finish_vbr();
}
```

## opusrangeencoder_finish_vbr

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_finish_vbr)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_finish_vbr() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_logp(true, 1);
    let _vbr_bytes = enc.finish_vbr();
}
```

## opusrangeencoder_finish_cbr

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_finish_cbr)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_finish_cbr() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_logp(true, 1);
    let Ok(_cbr_bytes) = enc.finish_cbr(16) else {
        return;
    };
}
```

## opusrangeencoder_finish

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_finish)

```rust
use dotrs_audio_codec::OpusRangeEncoder;

fn example_re_finish() {
    let mut enc = OpusRangeEncoder::new();
    enc.encode_logp(false, 1);
    let Ok(_bytes) = enc.finish(Some(8)) else {
        return;
    };
}
```

## cwrs_encode_pulses

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#cwrs_encode_pulses)

```rust
use dotrs_audio_codec::cwrs_encode_pulses;

fn example_cwrs_encode() {
    let pulses = [1i32, 0, -2, 0];
    let (_k, _idx) = cwrs_encode_pulses(&pulses);
}
```

## cwrs_ncwrs_v

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#cwrs_ncwrs_v)

```rust
use dotrs_audio_codec::cwrs_ncwrs_v;

fn example_cwrs_ncwrs_v() {
    let _total = cwrs_ncwrs_v(4, 3);
}
```

## cwrs_unrank_pulses

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#cwrs_unrank_pulses)

```rust
use dotrs_audio_codec::{cwrs_encode_pulses, cwrs_unrank_pulses};

fn example_cwrs_unrank() {
    let src = [1i32, 0, -2, 0];
    let (k, idx) = cwrs_encode_pulses(&src);
    let mut dst = [0i32; 4];
    cwrs_unrank_pulses(4, k, idx, &mut dst);
}
```

## ec_ilog

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#ec_ilog)

```rust
use dotrs_audio_codec::ec_ilog;

fn example_ec_ilog() {
    let _zero = ec_ilog(0);
    let _eight = ec_ilog(8);
}
```

## imdct_celt_fast_f32

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#imdct_celt_fast_f32)

```rust
use dotrs_audio_codec::imdct_celt_fast_f32;

fn example_imdct_fast() {
    let spectrum = [0.0f32; 16];
    let mut out_time = [0.0f32; 32];
    imdct_celt_fast_f32(&spectrum, &mut out_time);
}
```

## imdct_celt_reference_f32

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#imdct_celt_reference_f32)

```rust
use dotrs_audio_codec::imdct_celt_reference_f32;

fn example_imdct_ref() {
    let spectrum = [0.0f32; 8];
    let mut out_time = [0.0f32; 16];
    imdct_celt_reference_f32(&spectrum, &mut out_time);
}
```

## normalize_pvq_pulses

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#normalize_pvq_pulses)

```rust
use dotrs_audio_codec::normalize_pvq_pulses;

fn example_normalize_pvq() {
    let pulses = [3i32, 4, 0, 0];
    let mut unit = [0.0f32; 4];
    let _norm = normalize_pvq_pulses(&pulses, &mut unit);
}
```

## opus_q8_gain_to_linear

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#opus_q8_gain_to_linear)

```rust
use dotrs_audio_codec::opus_q8_gain_to_linear;

fn example_q8_gain() {
    let _unity = opus_q8_gain_to_linear(0);
    let _plus_6db = opus_q8_gain_to_linear(6 * 256);
}
```

## parse_opus_frame_length

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#parse_opus_frame_length)

```rust
use dotrs_audio_codec::parse_opus_frame_length;

fn example_parse_frame_len(data: &[u8]) {
    let mut cursor = 0usize;
    let Ok(frame_len) = parse_opus_frame_length(data, &mut cursor) else {
        return;
    };
    let _ = (frame_len, cursor);
}
```

## parse_opus_packet

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#parse_opus_packet)

```rust
use dotrs_audio_codec::parse_opus_packet;

fn example_parse_packet(packet: &[u8]) {
    let Ok(parsed) = parse_opus_packet(packet) else {
        return;
    };
    let _ = (parsed.frame_count(), parsed.total_samples_at_48k());
}
```

## parse_opus_packet_self_delimiting

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#parse_opus_packet_self_delimiting)

```rust
use dotrs_audio_codec::parse_opus_packet_self_delimiting;

fn example_parse_self_delimiting(packet: &[u8]) {
    let Ok(parsed) = parse_opus_packet_self_delimiting(packet) else {
        return;
    };
    let _consumed = parsed.packet_bytes_consumed;
}
```

## split_multistream_packet

[仕様を見る](../../docs/codec_opus/OpusRangeAndDsp.md#split_multistream_packet)

```rust
use dotrs_audio_codec::split_multistream_packet;

fn example_split_ms(packet: &[u8]) {
    let Ok(streams) = split_multistream_packet(packet, 2) else {
        return;
    };
    let _count = streams.len();
}
```
