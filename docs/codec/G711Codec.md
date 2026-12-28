[仕様トップ](../index.md) > [codec](./index.md) > G711Codec ｜ [この型のコード例一覧へ](../../examples/codec/G711Codec.md)

# G711Codec

ITU-T G.711 A-law（`0x0006`）および μ-law（`0x0007`）と 16-bit 線形 PCM の相互変換を行う、ルックアップテーブル不要・純粋ビット演算の `pub const fn` 関数群です。

* **ファサード公開パス：** `dotrs_audio::codec::{alaw_decode_i16, alaw_encode_i16, mulaw_decode_i16, mulaw_encode_i16}`
* **基盤クレート公開パス：** `dotrs_audio_codec::{alaw_decode_i16, alaw_encode_i16, mulaw_decode_i16, mulaw_encode_i16}`
* **必要な Cargo Feature：** `dotrs-audio` は `any(feature = "codec-aiff", feature = "codec-au", feature = "codec-wav")`、`dotrs-audio-codec` は `any(feature = "aiff", feature = "au", feature = "wav")`
* **主な利用先：** [WavEncoder](../codec_wav/WavEncoder.md) / `AiffEncoder`（[codec_aiff ドメイン](../codec_aiff_au/index.md)） / `AuEncoder`（[codec_au ドメイン](../codec_aiff_au/index.md)）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## API リファレンス

### alaw_decode_i16

[コード例を見る](../../examples/codec/G711Codec.md#alaw_decode_i16)

```rust
pub const fn alaw_decode_i16(code: u8) -> i16
```

* **引数：** `code: u8` — ITU-T G.711 A-law 符号語（8-bit）
* **戻り値：** 16-bit 相当の線形 PCM サンプル
* **仕様：** `code ^ 0x55` の符号ビット・3-bit セグメント・4-bit 仮数を純粋ビット演算で展開します。

### alaw_encode_i16

[コード例を見る](../../examples/codec/G711Codec.md#alaw_encode_i16)

```rust
pub const fn alaw_encode_i16(sample: i16) -> u8
```

* **引数：** `sample: i16` — 16-bit 線形 PCM サンプル
* **戻り値：** ITU-T G.711 A-law 符号語（8-bit）
* **往復不変条件：** 全 256 コード `b` について `alaw_encode_i16(alaw_decode_i16(b)) == b` が成立します。

### mulaw_decode_i16

[コード例を見る](../../examples/codec/G711Codec.md#mulaw_decode_i16)

```rust
pub const fn mulaw_decode_i16(code: u8) -> i16
```

* **引数：** `code: u8` — ITU-T G.711 μ-law 符号語（8-bit）
* **戻り値：** 16-bit 相当の線形 PCM サンプル
* **仕様：** ビット反転 `!code` からバイアス `0x84` を用いて復元します。

### mulaw_encode_i16

[コード例を見る](../../examples/codec/G711Codec.md#mulaw_encode_i16)

```rust
pub const fn mulaw_encode_i16(sample: i16) -> u8
```

* **引数：** `sample: i16` — 16-bit 線形 PCM サンプル
* **戻り値：** ITU-T G.711 μ-law 符号語（8-bit）
* **往復不変条件：** クリップ上限 `32_635`、バイアス `0x84` で符号化します。負のゼロ `0x7F -> 0xFF` の正規化を除く全 255 コードで恒等往復が成立します。
