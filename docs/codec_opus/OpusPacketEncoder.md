[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusPacketEncoder ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusPacketEncoder.md)

# OpusPacketEncoder

生の Opus パケットを直接生成するパケットレベル符号化器 `OpusPacketEncoder` および `OpusMultistreamEncoder` のリファレンスです。2 型間でメソッド名が衝突するため、アンカーには `<lowercasetypename>_<method_name>` 形式を採用しています。

- **クレート／モジュール：** `dotrs_audio_codec::OpusPacketEncoder`, `dotrs_audio_codec::OpusMultistreamEncoder`
- **定義元：** `opus::packet_encoder`, `opus::multistream_enc`
- **必要な Cargo Feature：** `opus`
- **関連補助型：** [OpusEncodeOptions](./types/OpusEncodeOptions.md), [OpusEncoderEnums](./types/OpusEncoderEnums.md), [OpusModeEnums](./types/OpusModeEnums.md)

## 型 1：`OpusPacketEncoder`

単一 Opus 要素ストリーム（1ch または 2ch）のパケットレベル符号化器です。SILK / CELT / Hybrid、CBR / CVBR / VBR、DTX、In-band FEC（LBRR）に対応します。

```rust
pub struct OpusPacketEncoder { /* 内部フィールド非公開 */ }
```

### opuspacketencoder_create

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_create)

```rust
pub fn create(
    sample_rate: u32,
    channels: u8,
    options: OpusEncodeOptions,
    quota: CodecQuota,
) -> CodecResult<Self>
```

サンプルレート（8,000 / 12,000 / 16,000 / 24,000 / 48,000 Hz）・チャネル数（`1` または `2`）・[OpusEncodeOptions](./types/OpusEncodeOptions.md)・`CodecQuota` を検証して符号化器を構築します。

### opuspacketencoder_create_default

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_create_default)

```rust
pub fn create_default(
    sample_rate: u32,
    channels: u8,
    options: OpusEncodeOptions,
) -> CodecResult<Self>
```

既定の `CodecQuota::new()` を使用して `create` に委譲します。

### opuspacketencoder_sample_rate

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

入力サンプルレート（Hz）を返します。

### opuspacketencoder_channels

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_channels)

```rust
pub const fn channels(&self) -> u8
```

入力チャネル数（`1` または `2`）を返します。

### opuspacketencoder_frame_samples

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_frame_samples)

```rust
pub const fn frame_samples(&self) -> usize
```

1 回の符号化呼び出しに必要な入力サンプルフレーム数を返します。

### opuspacketencoder_effective_bitrate_bps

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_effective_bitrate_bps)

```rust
pub const fn effective_bitrate_bps(&self) -> u32
```

設定から解決された実効ターゲットビットレート（bps）を返します。

### opuspacketencoder_last_mode

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_last_mode)

```rust
pub const fn last_mode(&self) -> OpusMode
```

直近フレームで選択された動作モードを返します。

### opuspacketencoder_last_bandwidth

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_last_bandwidth)

```rust
pub const fn last_bandwidth(&self) -> OpusBandwidth
```

直近フレームで選択された帯域幅を返します。

### opuspacketencoder_frames_encoded

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_frames_encoded)

```rust
pub const fn frames_encoded(&self) -> u64
```

これまでに符号化したフレーム総数を返します。

### opuspacketencoder_reset

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_reset)

```rust
pub fn reset(&mut self)
```

全内部エンコーダ状態・ビットリザーバ・無音カウンタを初期化します。

### opuspacketencoder_encode_frame_f32

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_encode_frame_f32)

```rust
pub fn encode_frame_f32(
    &mut self,
    pcm_interleaved: &[f32],
    out_packet: &mut Vec<u8>,
) -> CodecResult<usize>
```

1 フレーム分（厳密に `frame_samples * channels` サンプル）のインターリーブ `f32` PCM を符号化して `out_packet` へ書き込み、生成されたパケットのバイト長を返します。

### opuspacketencoder_encode_frame_i16

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opuspacketencoder_encode_frame_i16)

```rust
pub fn encode_frame_i16(
    &mut self,
    pcm_interleaved: &[i16],
    out_packet: &mut Vec<u8>,
) -> CodecResult<usize>
```

1 フレーム分のインターリーブ `i16` PCM を `f32` へ変換して符号化し、生成バイト長を返します。

---

## 型 2：`OpusMultistreamEncoder`

複数の要素ストリーム（1ch / 2ch）を結合して、RFC 6716 Appendix B 自己区切りマルチストリームパケットを生成するエンコーダです。

```rust
pub struct OpusMultistreamEncoder { /* 内部フィールド非公開 */ }
```

### opusmultistreamencoder_create

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_create)

```rust
pub fn create(
    sample_rate: u32,
    channels: u8,
    mapping_family: u8,
    options: OpusEncodeOptions,
    quota: CodecQuota,
) -> CodecResult<Self>
```

`mapping_family` に応じて標準配置で構築します（Family `0` は `1..=2` ch、Family `1` は `1..=8` ch Vorbis 配置、Family `255` は独立チャネル群）。

### opusmultistreamencoder_create_with_mapping

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_create_with_mapping)

```rust
pub fn create_with_mapping(
    sample_rate: u32,
    channels: u8,
    mapping_family: u8,
    stream_count: u8,
    coupled_count: u8,
    mapping: &[u8],
    options: OpusEncodeOptions,
    quota: CodecQuota,
) -> CodecResult<Self>
```

明示的なストリーム数・結合数・チャネルマッピングを指定して構築します。`options.bitrate_bps > 0` の場合、各要素ストリームへ比例配分して `6_000..=510_000` bps にクランプします。

### opusmultistreamencoder_sample_rate

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

入力サンプルレート（Hz）を返します。

### opusmultistreamencoder_channels

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_channels)

```rust
pub const fn channels(&self) -> u8
```

入力チャネル数を返します。

### opusmultistreamencoder_mapping_family

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_mapping_family)

```rust
pub const fn mapping_family(&self) -> u8
```

チャネルマッピングファミリ（`0` / `1` / `255`）を返します。

### opusmultistreamencoder_stream_count

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_stream_count)

```rust
pub const fn stream_count(&self) -> u8
```

要素ストリーム総数を返します。

### opusmultistreamencoder_coupled_count

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_coupled_count)

```rust
pub const fn coupled_count(&self) -> u8
```

結合（2ch ステレオ）要素ストリーム数を返します。

### opusmultistreamencoder_channel_mapping

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_channel_mapping)

```rust
pub fn channel_mapping(&self) -> &[u8]
```

チャネルマッピング配列スライスへの参照を返します。

### opusmultistreamencoder_frame_samples

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_frame_samples)

```rust
pub const fn frame_samples(&self) -> usize
```

1 回の符号化に必要な入力サンプルフレーム数を返します。

### opusmultistreamencoder_reset

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_reset)

```rust
pub fn reset(&mut self)
```

保持しているすべての要素エンコーダの内部状態をリセットします。

### opusmultistreamencoder_encode_frame_f32

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_encode_frame_f32)

```rust
pub fn encode_frame_f32(
    &mut self,
    pcm_interleaved: &[f32],
    out_packet: &mut Vec<u8>,
) -> CodecResult<usize>
```

1 フレーム分のインターリーブ `f32` PCM をマルチストリームパケットへ符号化して `out_packet` へ書き込み、バイト長を返します。

### opusmultistreamencoder_encode_frame_i16

[コード例を見る](../../examples/codec_opus/OpusPacketEncoder.md#opusmultistreamencoder_encode_frame_i16)

```rust
pub fn encode_frame_i16(
    &mut self,
    pcm_interleaved: &[i16],
    out_packet: &mut Vec<u8>,
) -> CodecResult<usize>
```

1 フレーム分のインターリーブ `i16` PCM をマルチストリームパケットへ符号化して `out_packet` へ書き込み、バイト長を返します。
