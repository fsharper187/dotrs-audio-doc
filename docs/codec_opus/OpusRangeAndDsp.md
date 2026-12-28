[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusRangeAndDsp ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusRangeAndDsp.md)

# OpusRangeAndDsp

RFC 6716 §4.1 準拠のデュアルエンド算術レンジ復号器・符号化器（`RangeDecoder`, `OpusRangeEncoder`）と、CWRS パルス符号化・CELT IMDCT・Q7.8 ゲイン変換・Opus パケット解析の自由関数 12 件（計 14 シンボル）を収録します。`RangeDecoder` と `OpusRangeEncoder` で衝突するメソッド名（`new`, `tell`, `tell_frac`, `has_error`）があるため、両型のアンカーは `<lowercasetypename>_<method_name>` 形式を採用しています。

- **定義元：** `opus::range_coder`, `opus::range_encoder`, `opus::celt_cwrs`, `opus::celt_mdct`, `opus::header`, `opus::packet`
- **必要な Cargo Feature：** `opus`
- **関連補助型：** [OpusPacketTypes](./types/OpusPacketTypes.md)

## 型 1：`RangeDecoder<'a>`

単一スライス先頭から前方算術レンジ符号を読み進め、末尾から後方生ビットを読み進めるデュアルエンド復号器です。境界外読み出し時は RFC 6716 §4.1.1 に従い仮想 `0x00` を供給します。

```rust
pub struct RangeDecoder<'a> { /* 内部フィールド非公開 */ }
```

### rangedecoder_new

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_new)

```rust
pub fn new(buf: &'a [u8]) -> Self
```

バイトスライスから初期化します（失敗しません）。

### rangedecoder_shrink_storage

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_shrink_storage)

```rust
pub fn shrink_storage(&mut self, new_storage: usize)
```

内部ストレージ長を縮小します（Hybrid / 5 ms CELT 冗長フレーム切分用）。現在長より大きい値は無視されます。

### rangedecoder_storage

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_storage)

```rust
pub const fn storage(&self) -> usize
```

現在のストレージ長（バイト）を返します。

### rangedecoder_forward_offset

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_forward_offset)

```rust
pub const fn forward_offset(&self) -> usize
```

前方読み出しオフセット（バイト）を返します。

### rangedecoder_end_offset

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_end_offset)

```rust
pub const fn end_offset(&self) -> usize
```

後方生ビット読み出しで消費したバイト数を返します。

### rangedecoder_has_error

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_has_error)

```rust
pub const fn has_error(&self) -> bool
```

オーバーリードまたは内部エラー状態かを返します。

### rangedecoder_rng

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_rng)

```rust
pub const fn rng(&self) -> u32
```

現在の `rng` 内部値を返します。

### rangedecoder_tell

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_tell)

```rust
pub const fn tell(&self) -> i32
```

消費済み整数ビット数上限 `tell()` を返します。

### rangedecoder_tell_frac

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_tell_frac)

```rust
pub fn tell_frac(&self) -> i32
```

消費済みビット数上限を 1/8 ビット単位で返します。

### rangedecoder_decode

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode)

```rust
pub fn decode(&mut self, ft: u32) -> u32
```

総周波数 `ft` に対する現在シンボル累積頻度を返します。必ず `update` と対で使用します。

### rangedecoder_decode_bin

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_bin)

```rust
pub fn decode_bin(&mut self, bits: u32) -> u32
```

総周波数 `2^bits` に対する現在シンボル累積頻度を返します。

### rangedecoder_update

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_update)

```rust
pub fn update(&mut self, fl: u32, fh: u32, ft: u32)
```

シンボル区間 `[fl, fh) / ft` でレンジ状態を更新・正規化します。

### rangedecoder_decode_bit_logp

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_bit_logp)

```rust
pub fn decode_bit_logp(&mut self, logp: u32) -> u32
```

確率 `P(1) = 2^(-logp)` の 1 ビットシンボル（`0` または `1`）を復号します。

### rangedecoder_decode_icdf

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_icdf)

```rust
pub fn decode_icdf(&mut self, icdf: &[u8], ftb: u32) -> usize
```

8-bit 逆 CDF 表 `icdf`（末尾 `0`、総周波数 `2^ftb`）を用いてシンボルインデックスを復号します。

### rangedecoder_decode_icdf16

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_icdf16)

```rust
pub fn decode_icdf16(&mut self, icdf: &[u16], ftb: u32) -> usize
```

16-bit 逆 CDF 表 `icdf`（末尾 `0`、総周波数 `2^ftb`）を用いてシンボルインデックスを復号します。

### rangedecoder_decode_raw_bits

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_raw_bits)

```rust
pub fn decode_raw_bits(&mut self, bits: u32) -> u32
```

パケット末尾から後方生ビット `bits`（`0..=25`）を復号します。

### rangedecoder_decode_uint

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_uint)

```rust
pub fn decode_uint(&mut self, ft: u32) -> CodecResult<u32>
```

`[0, ft)` の一様分布整数を復号します。`ft == 0` の場合は `CodecErrorKind::InvalidParameter` を返します。

### rangedecoder_decode_laplace

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#rangedecoder_decode_laplace)

```rust
pub fn decode_laplace(&mut self, fs: u32, decay: u32) -> i32
```

ラプラス分布シンボルを復号します（`LAPLACE_MINP = 1`, `LAPLACE_NMIN = 16`）。

---

## 型 2：`OpusRangeEncoder`

`RangeDecoder` と確率区間分割式・整数除算・`nbits_total` 初期値・`tell()` / `tell_frac()` 精度において 1 ビット誤差なく完全鏡像一致するデュアルエンド算術レンジ符号化器です。`Default` を実装します（`Self::new()`）。

```rust
pub struct OpusRangeEncoder { /* 内部フィールド非公開 */ }
```

### opusrangeencoder_new

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_new)

```rust
pub fn new() -> Self
```

既定容量（256 バイト）で初期化します（失敗しません）。

### opusrangeencoder_with_capacity

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_with_capacity)

```rust
pub fn with_capacity(capacity: usize) -> Self
```

初期バッファ容量ヒント付きで初期化します。

### opusrangeencoder_reset

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_reset)

```rust
pub fn reset(&mut self)
```

内部バッファとレンジ状態をクリアして再利用可能にします。

### opusrangeencoder_tell

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_tell)

```rust
pub const fn tell(&self) -> u32
```

書き込み済み概算ビット数上限を返します。

### opusrangeencoder_tell_frac

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_tell_frac)

```rust
pub fn tell_frac(&self) -> u32
```

消費ビット数上限を 1/8 ビット単位で返します。

### opusrangeencoder_has_error

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_has_error)

```rust
pub const fn has_error(&self) -> bool
```

内部エラーフラグの状態を返します。

### opusrangeencoder_approx_bytes

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_approx_bytes)

```rust
pub fn approx_bytes(&self) -> usize
```

前方・後方の合計確定済み目安バイト長を返します。

### opusrangeencoder_snapshot

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_snapshot)

```rust
pub fn snapshot(&self) -> Self
```

レート制御バックトラック用のディープコピースナップショットを生成します。

### opusrangeencoder_encode_symbol

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_symbol)

```rust
pub fn encode_symbol(&mut self, fl: u32, fh: u32, ft: u32)
```

区間 `[fl, fh) / ft` のシンボルを前方レンジ符号化します。

### opusrangeencoder_encode_bin

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_bin)

```rust
pub fn encode_bin(&mut self, fl: u32, fh: u32, bits: u32)
```

総周波数 `2^bits` の区間 `[fl, fh)` を前方レンジ符号化します。

### opusrangeencoder_encode_logp

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_logp)

```rust
pub fn encode_logp(&mut self, val: bool, logp: u32)
```

確率 `P(1) = 2^(-logp)` の `bool` シンボルを符号化します。

### opusrangeencoder_encode_bit_logp

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_bit_logp)

```rust
pub fn encode_bit_logp(&mut self, val: u32, logp: u32)
```

確率 `P(1) = 2^(-logp)` の 1 ビット整数（`0` または非 `0`）を符号化します。

### opusrangeencoder_encode_icdf

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_icdf)

```rust
pub fn encode_icdf(&mut self, s: usize, icdf: &[u8], ftb: u32)
```

8-bit 逆 CDF 表 `icdf` を用いてシンボル `s` を符号化します。

### opusrangeencoder_encode_icdf16

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_icdf16)

```rust
pub fn encode_icdf16(&mut self, s: usize, icdf: &[u16], ftb: u32)
```

16-bit 逆 CDF 表 `icdf` を用いてシンボル `s` を符号化します。

### opusrangeencoder_encode_raw_bits

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_raw_bits)

```rust
pub fn encode_raw_bits(&mut self, val: u32, bits: u32)
```

後方生ビット列 `bits`（`0..=25`、LSB-first）を追記します。

### opusrangeencoder_encode_uint

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_uint)

```rust
pub fn encode_uint(&mut self, val: u32, ft: u32) -> CodecResult<()>
```

`[0, ft)` の一様分布整数を符号化します。

### opusrangeencoder_encode_laplace

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_encode_laplace)

```rust
pub fn encode_laplace(&mut self, raw_val: i32, fs: u32, decay: u32) -> i32
```

ラプラス分布シンボルを符号化し、クランプ後の符号化値を返します。

### opusrangeencoder_finish_vbr

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_finish_vbr)

```rust
pub fn finish_vbr(self) -> Vec<u8>
```

最小の VBR バイト長で終端を確定し、符号化済みバイト列を返します（`self` 消費）。

### opusrangeencoder_finish_cbr

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_finish_cbr)

```rust
pub fn finish_cbr(self, target_bytes: usize) -> CodecResult<Vec<u8>>
```

指定された `target_bytes` 長へ正確にパディング確定します。`target_bytes == 0` または前方・後方バッファ衝突時はエラーを返します。

### opusrangeencoder_finish

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opusrangeencoder_finish)

```rust
pub fn finish(self, target_bytes: Option<usize>) -> CodecResult<Vec<u8>>
```

`Some(n)` で CBR 確定（`finish_cbr`）、`None` で VBR 確定（`finish_vbr`）を行います。

---

## 自由関数（12 件）

### cwrs_encode_pulses

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#cwrs_encode_pulses)

```rust
pub fn cwrs_encode_pulses(pulses: &[i32]) -> (usize, u64)
```

整数パルスベクトルを CWRS 組合せインデックスへ順変換し、`(K, idx)`（L1 ノルムとインデックス）を返します。

### cwrs_ncwrs_v

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#cwrs_ncwrs_v)

```rust
pub fn cwrs_ncwrs_v(n: usize, k: usize) -> u64
```

次元 `n`・L1 ノルム `k` の符号付きパルスベクトル総数 `V(n, k)` を飽和演算で計算します。

### cwrs_unrank_pulses

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#cwrs_unrank_pulses)

```rust
pub fn cwrs_unrank_pulses(n: usize, k: usize, idx: u64, out: &mut [i32])
```

CWRS インデックス `idx` から整数パルス列を逆変換し、`out` の先頭 `n` 要素へ書き込みます。

### ec_ilog

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#ec_ilog)

```rust
pub const fn ec_ilog(v: u32) -> i32
```

`floor(log2(v)) + 1` を返します（`v == 0` の場合は `0`）。

### imdct_celt_fast_f32

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#imdct_celt_fast_f32)

```rust
pub fn imdct_celt_fast_f32(spectrum: &[f32], out_time: &mut [f32])
```

混合基数（2 / 3 / 5）FFT ベースの高速 CELT IMDCT です。奇数長および `n < 4` の場合は参照実装へフォールバックします。

### imdct_celt_reference_f32

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#imdct_celt_reference_f32)

```rust
pub fn imdct_celt_reference_f32(spectrum: &[f32], out_time: &mut [f32])
```

定義式を直接計算する CELT 参照 IMDCT です（入力長 `N` に対して出力長 `2 * N`）。

### normalize_pvq_pulses

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#normalize_pvq_pulses)

```rust
pub fn normalize_pvq_pulses(pulses: &[i32], out: &mut [f32]) -> f32
```

整数パルス列を単位 L2 ノルムへ正規化して `out` へ書き込み、元の L2 ノルムを返します。

### opus_q8_gain_to_linear

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#opus_q8_gain_to_linear)

```rust
pub fn opus_q8_gain_to_linear(gain_q8: i16) -> f32
```

Q7.8 dB ゲインを線形振幅倍率 `10^(gain_q8 / 5120.0)` へ変換します。`gain_q8 == 0` は厳密に `1.0` を返します。

### parse_opus_frame_length

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#parse_opus_frame_length)

```rust
pub fn parse_opus_frame_length(data: &[u8], cursor: &mut usize) -> CodecResult<usize>
```

RFC 6716 §3.2.1 の 1 バイトまたは 2 バイト符号化フレーム長を読み取り、`cursor` を進めます。

### parse_opus_packet

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#parse_opus_packet)

```rust
pub fn parse_opus_packet(packet: &[u8]) -> CodecResult<OpusParsedPacket<'_>>
```

標準 Opus パケット（Code 0 / 1 / 2 / 3 および RFC 8251 §4 パディング検証）を解析し、[OpusParsedPacket](./types/OpusPacketTypes.md) を返します。

### parse_opus_packet_self_delimiting

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#parse_opus_packet_self_delimiting)

```rust
pub fn parse_opus_packet_self_delimiting(packet: &[u8]) -> CodecResult<OpusParsedPacket<'_>>
```

RFC 6716 Appendix B 準拠の自己区切り Opus パケットを解析します。

### split_multistream_packet

[コード例を見る](../../examples/codec_opus/OpusRangeAndDsp.md#split_multistream_packet)

```rust
pub fn split_multistream_packet<'a>(
    packet: &'a [u8],
    stream_count: usize,
) -> CodecResult<Vec<OpusParsedPacket<'a>>>
```

マルチストリームパケットを `stream_count`（`1..=255`）個の要素パケットへ分割し、全要素の再生長一致を検証します。
