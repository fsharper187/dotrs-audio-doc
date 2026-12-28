[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusPacketDecoder ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusPacketDecoder.md)

# OpusPacketDecoder

Ogg コンテナを介さず生の Opus パケットを直接復号するパケットレベル復号器 `OpusPacketDecoder` および `OpusMultistreamDecoder` のリファレンスです。2 型間でメソッド名が衝突するため、アンカーには `<lowercasetypename>_<method_name>` 形式を採用しています。

- **クレート／モジュール：** `dotrs_audio_codec::OpusPacketDecoder`, `dotrs_audio_codec::OpusMultistreamDecoder`
- **定義元：** `opus::packet_decoder`, `opus::multistream`
- **必要な Cargo Feature：** `opus`
- **関連補助型：** [OpusModeEnums](./types/OpusModeEnums.md), [OpusPacketTypes](./types/OpusPacketTypes.md)

## 型 1：`OpusPacketDecoder`

単一 Opus 要素ストリーム（1ch または 2ch）のパケットレベル復号器です。SILK / CELT / Hybrid 統合、5 ms 冗長遷移、PLC（パケット欠落隠蔽）、In-band FEC（LBRR）に対応します。

```rust
pub struct OpusPacketDecoder { /* 内部フィールド非公開 */ }
```

### opuspacketdecoder_create

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_create)

```rust
pub fn create(sample_rate: u32, channels: u8) -> CodecResult<Self>
```

出力サンプルレート（8,000 / 12,000 / 16,000 / 24,000 / 48,000 Hz）とチャネル数（`1` または `2`）を検証して復号器を構築します。

### opuspacketdecoder_create_48k

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_create_48k)

```rust
pub fn create_48k(channels: u8) -> CodecResult<Self>
```

RFC 7845 標準の 48 kHz 出力で復号器を構築します。

### opuspacketdecoder_sample_rate

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

設定されている出力サンプルレート（Hz）を返します。

### opuspacketdecoder_channels

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_channels)

```rust
pub const fn channels(&self) -> u8
```

出力チャネル数（`1` または `2`）を返します。

### opuspacketdecoder_last_mode

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_last_mode)

```rust
pub const fn last_mode(&self) -> OpusMode
```

直前の復号処理で使用された動作モード（`SilkOnly` / `Hybrid` / `CeltOnly`）を返します。

### opuspacketdecoder_last_bandwidth

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_last_bandwidth)

```rust
pub const fn last_bandwidth(&self) -> OpusBandwidth
```

直前の復号処理で使用された音声帯域幅（[OpusBandwidth](./types/OpusModeEnums.md)）を返します。

### opuspacketdecoder_reset

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_reset)

```rust
pub fn reset(&mut self)
```

SILK / CELT / リサンプラ / ステレオ / PLC の全内部状態を初期化します。

### opuspacketdecoder_decode_packet_f32

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_packet_f32)

```rust
pub fn decode_packet_f32(&mut self, packet: &[u8], out: &mut [f32]) -> CodecResult<usize>
```

1 個の Opus パケットをインターリーブ `f32`（サニタイズ済み）へ復号し、出力フレーム数を返します。

### opuspacketdecoder_decode_packet_i16

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_packet_i16)

```rust
pub fn decode_packet_i16(&mut self, packet: &[u8], out: &mut [i16]) -> CodecResult<usize>
```

1 個の Opus パケットをインターリーブ `i16` へ復号し、出力フレーム数を返します。

### opuspacketdecoder_conceal_packet_f32

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_conceal_packet_f32)

```rust
pub fn conceal_packet_f32(&mut self, frame_samples: usize, out: &mut [f32]) -> CodecResult<usize>
```

パケット欠落時の PLC 隠蔽波形（`f32`）を生成します。`frame_samples` は出力レート基準で 2.5〜120 ms に相当する有効長である必要があります。

### opuspacketdecoder_conceal_packet_i16

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_conceal_packet_i16)

```rust
pub fn conceal_packet_i16(&mut self, frame_samples: usize, out: &mut [i16]) -> CodecResult<usize>
```

パケット欠落時の PLC 隠蔽波形（`i16`）を生成して `out` へ書き込みます。

### opuspacketdecoder_decode_fec_f32

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_fec_f32)

```rust
pub fn decode_fec_f32(
    &mut self,
    next_packet: &[u8],
    frame_samples: usize,
    out: &mut [f32],
) -> CodecResult<usize>
```

後続パケットに含まれる SILK In-band FEC（LBRR）を用いて欠落フレームを `f32` で復元します。LBRR が存在しない場合は自動的に PLC 隠蔽へフォールバックします。

### opuspacketdecoder_decode_fec_i16

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opuspacketdecoder_decode_fec_i16)

```rust
pub fn decode_fec_i16(
    &mut self,
    next_packet: &[u8],
    frame_samples: usize,
    out: &mut [i16],
) -> CodecResult<usize>
```

後続パケットの LBRR を用いて欠落フレームを `i16` で復元します。LBRR 不在時は PLC へ自動フォールバックします。

---

## 型 2：`OpusMultistreamDecoder`

複数の結合（2ch）／非結合（1ch）要素ストリームを統括するマルチストリーム Opus デコーダです。Channel Mapping Family `0` / `1` / `255` に対応し、`mapping == 255` が指定された出力チャネルには無音（`0.0`）を出力します。

```rust
pub struct OpusMultistreamDecoder { /* 内部フィールド非公開 */ }
```

### opusmultistreamdecoder_create

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_create)

```rust
pub fn create(
    sample_rate: u32,
    channels: u8,
    stream_count: u8,
    coupled_count: u8,
    mapping: &[u8],
) -> CodecResult<Self>
```

RFC 7845 §5.1.1 マッピング仕様（`stream_count >= 1`、`coupled_count <= stream_count`、`stream_count + coupled_count <= 255`、`mapping.len() == channels`）を検証してマルチストリーム復号器を構築します。

### opusmultistreamdecoder_sample_rate

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

出力サンプルレート（Hz）を返します。

### opusmultistreamdecoder_channels

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_channels)

```rust
pub const fn channels(&self) -> u8
```

出力チャネル数を返します。

### opusmultistreamdecoder_stream_count

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_stream_count)

```rust
pub const fn stream_count(&self) -> u8
```

内部の要素ストリーム総数を返します。

### opusmultistreamdecoder_coupled_count

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_coupled_count)

```rust
pub const fn coupled_count(&self) -> u8
```

結合（2ch ステレオ）要素ストリーム数を返します。

### opusmultistreamdecoder_reset

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_reset)

```rust
pub fn reset(&mut self)
```

保持しているすべての要素デコーダの内部状態をリセットします。

### opusmultistreamdecoder_decode_packet_f32

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_decode_packet_f32)

```rust
pub fn decode_packet_f32(&mut self, packet: &[u8], out: &mut [f32]) -> CodecResult<usize>
```

マルチストリームパケットを各要素ストリームへ分割・復号し、チャネルマッピングに従ってインターリーブ `f32` へ書き込んでフレーム数を返します。

### opusmultistreamdecoder_decode_packet_i16

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_decode_packet_i16)

```rust
pub fn decode_packet_i16(&mut self, packet: &[u8], out: &mut [i16]) -> CodecResult<usize>
```

マルチストリームパケットをインターリーブ `i16` へ復号し、フレーム数を返します。

### opusmultistreamdecoder_conceal_packet_f32

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_conceal_packet_f32)

```rust
pub fn conceal_packet_f32(&mut self, frame_samples: usize, out: &mut [f32]) -> CodecResult<usize>
```

全要素ストリームの PLC 隠蔽波形（`f32`）を生成し、マッピング表に従って出力バッファへ配置します。

### opusmultistreamdecoder_decode_fec_f32

[コード例を見る](../../examples/codec_opus/OpusPacketDecoder.md#opusmultistreamdecoder_decode_fec_f32)

```rust
pub fn decode_fec_f32(
    &mut self,
    next_packet: &[u8],
    frame_samples: usize,
    out: &mut [f32],
) -> CodecResult<usize>
```

単一ストリームの標準配置時は LBRR 復元を実行し、複数要素ストリームまたは非標準マッピングの場合は PLC 隠蔽へ委譲します。
