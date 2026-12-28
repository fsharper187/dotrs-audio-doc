[仕様トップ](../../index.md) > [codec](../index.md) > WaveSampleEncoding ｜ [この型のコード例一覧へ](../../../examples/codec/types/WaveSampleEncoding.md)

# WaveSampleEncoding

`AudioStreamInfo` および各コーデックエンコーダ／デコーダが共通で扱うサンプル符号化形式列挙型（全 25 バリアント）です。

* **ファサード公開パス：** `dotrs_audio::codec::WaveSampleEncoding`
* **基盤クレート公開パス：** `dotrs_audio_codec::WaveSampleEncoding`
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`dotrs-audio-codec` は常時公開）
* **関連参照：** [AudioStreamInfo](./AudioStreamInfo.md) / [WavEncodeOptions](../../codec_wav/WavEncodeOptions.md) / `AiffSampleEncoding`（[codec_aiff ドメイン](../../codec_aiff_au/index.md)） / `AuSampleEncoding`（[codec_au ドメイン](../../codec_aiff_au/index.md)）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・全 25 バリアント一覧

`#[derive(Clone, Copy, Debug, Eq, PartialEq)]` が導出されています。全 7 メソッドは `pub const fn` です。

| # | バリアント | `is_wav_supported` | `format_tag` | `bits_per_sample` | `is_lpcm` | `is_adpcm` | `requires_fact_chunk` | `fixed_bytes_per_sample` |
| ---: | :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| 1 | `Alac` | `false` | `0x0000` | 16 | `false` | `false` | `true` | `None` |
| 2 | `Flac` | `false` | `0x0000` | 16 | `false` | `false` | `true` | `None` |
| 3 | `G711ALaw` | `true` | `0x0006` | 8 | `false` | `false` | `true` | `Some(1)` |
| 4 | `G711MuLaw` | `true` | `0x0007` | 8 | `false` | `false` | `true` | `Some(1)` |
| 5 | `IeeeFloat32Be` | `false` | `0x0000` | 32 | `false` | `false` | `true` | `Some(4)` |
| 6 | `IeeeFloat32Le` | `true` | `0x0003` | 32 | `false` | `false` | `true` | `Some(4)` |
| 7 | `IeeeFloat64Be` | `false` | `0x0000` | 64 | `false` | `false` | `true` | `Some(8)` |
| 8 | `IeeeFloat64Le` | `true` | `0x0003` | 64 | `false` | `false` | `true` | `Some(8)` |
| 9 | `Ima4Adpcm` | `false` | `0x0000` | 4 | `false` | `true` | `true` | `None` |
| 10 | `ImaAdpcm` | `true` | `0x0011` | 4 | `false` | `true` | `true` | `None` |
| 11 | `LpcmI8` | `false` | `0x0000` | 8 | `true` | `false` | `false` | `Some(1)` |
| 12 | `LpcmI16Be` | `false` | `0x0000` | 16 | `true` | `false` | `false` | `Some(2)` |
| 13 | `LpcmI16Le` | `true` | `0x0001` | 16 | `true` | `false` | `false` | `Some(2)` |
| 14 | `LpcmI24Be` | `false` | `0x0000` | 24 | `true` | `false` | `false` | `Some(3)` |
| 15 | `LpcmI24Le` | `true` | `0x0001` | 24 | `true` | `false` | `false` | `Some(3)` |
| 16 | `LpcmI32Be` | `false` | `0x0000` | 32 | `true` | `false` | `false` | `Some(4)` |
| 17 | `LpcmI32Le` | `true` | `0x0001` | 32 | `true` | `false` | `false` | `Some(4)` |
| 18 | `LpcmU8` | `true` | `0x0001` | 8 | `true` | `false` | `false` | `Some(1)` |
| 19 | `Mp3` | `false` | `0x0000` | 32 | `false` | `false` | `true` | `None` |
| 20 | `MsAdpcm` | `true` | `0x0002` | 4 | `false` | `true` | `true` | `None` |
| 21 | `Opus` | `false` | `0x0000` | 32 | `false` | `false` | `true` | `None` |
| 22 | `Qoa` | `false` | `0x0000` | 16 | `false` | `false` | `true` | `None` |
| 23 | `Smf` | `false` | `0x0000` | 32 | `false` | `false` | `true` | `None` |
| 24 | `Vorbis` | `false` | `0x0000` | 32 | `false` | `false` | `true` | `None` |
| 25 | `WavPack` | `false` | `0x0000` | 16 | `false` | `false` | `true` | `None` |

---

## メソッド

### is_wav_supported

```rust
pub const fn is_wav_supported(self) -> bool
```

WAV / RF64 / Wave64 コンテナでサポートされる符号化形式であれば `true` を返します。

### format_tag

```rust
pub const fn format_tag(self) -> u16
```

WAVE `wFormatTag` 値を返します（非 WAV 固有形式は `0`）。

### bits_per_sample

```rust
pub const fn bits_per_sample(self) -> u16
```

既定の 1 サンプルあたりビット深度を返します。

### is_lpcm

```rust
pub const fn is_lpcm(self) -> bool
```

非圧縮 LPCM 形式であれば `true` を返します。

### is_adpcm

```rust
pub const fn is_adpcm(self) -> bool
```

ブロック圧縮 ADPCM 形式（`ImaAdpcm` / `Ima4Adpcm` / `MsAdpcm`）であれば `true` を返します。

### requires_fact_chunk

```rust
pub const fn requires_fact_chunk(self) -> bool
```

標準で `fact` チャンクを付与すべき形式（`!self.is_lpcm()`）であれば `true` を返します。

### fixed_bytes_per_sample

```rust
pub const fn fixed_bytes_per_sample(self) -> Option<usize>
```

固定長サンプル形式の 1 サンプルあたりバイト数を返します（ADPCM や圧縮パケット形式は `None`）。
