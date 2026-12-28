[仕様トップ](../../index.md) > [codec](../index.md) > ContainerFormat ｜ [この型のコード例一覧へ](../../../examples/codec/types/ContainerFormat.md)

# ContainerFormat

`probe_container` や `AudioStreamInfo` で使用するオーディオコンテナ形式識別列挙型（全 15 バリアント）です。

* **ファサード公開パス：** `dotrs_audio::codec::ContainerFormat`
* **基盤クレート公開パス：** `dotrs_audio_codec::ContainerFormat`
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`dotrs-audio-codec` は常時公開）
* **関連参照：** [ContainerProbe](../ContainerProbe.md) / [AudioStreamInfo](./AudioStreamInfo.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・全 15 バリアント

`#[derive(Clone, Copy, Debug, Eq, PartialEq)]` が導出されています。

| # | バリアント | `as_str()` | `is_wave_family()` | `is_aiff_family()` |
| ---: | :--- | :--- | :--- | :--- |
| 1 | `Aifc` | `"AIFF-C"` | `false` | `true` |
| 2 | `Aiff` | `"AIFF"` | `false` | `true` |
| 3 | `Au` | `"AU"` | `false` | `false` |
| 4 | `Caf` | `"CAF"` | `false` | `false` |
| 5 | `Flac` | `"FLAC"` | `false` | `false` |
| 6 | `IsoBmff` | `"ISO-BMFF"` | `false` | `false` |
| 7 | `Mp3` | `"MP3"` | `false` | `false` |
| 8 | `Ogg` | `"Ogg"` | `false` | `false` |
| 9 | `Qoa` | `"QOA"` | `false` | `false` |
| 10 | `Rf64` | `"RF64"` | `true` | `false` |
| 11 | `Smf` | `"SMF"` | `false` | `false` |
| 12 | `Unknown` | `"Unknown"` | `false` | `false` |
| 13 | `Wav` | `"WAV"` | `true` | `false` |
| 14 | `WavPack` | `"WavPack"` | `false` | `false` |
| 15 | `Wave64` | `"Wave64"` | `true` | `false` |

---

## メソッド

### is_wave_family

```rust
pub const fn is_wave_family(self) -> bool
```

`Wav`、`Rf64`、`Wave64` のいずれかである場合に `true` を返します。

### is_aiff_family

```rust
pub const fn is_aiff_family(self) -> bool
```

`Aiff`、`Aifc` のいずれかである場合に `true` を返します。

### as_str

```rust
pub const fn as_str(self) -> &'static str
```

表示用の形式名文字列を返します。
