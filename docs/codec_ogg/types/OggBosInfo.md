[仕様トップ](../../index.md) > [codec_ogg](../index.md) > OggBosInfo ｜ [この型のコード例一覧へ](../../../examples/codec_ogg/types/OggBosInfo.md)

# OggBosInfo

BOS（Beginning of Stream）パケットの解析結果を格納する `OggBosInfo` と、識別されるコーデック種別列挙型 `OggStreamCodec` を定義します。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::page`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## `OggBosInfo`

**型定義・トレイト実装**

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OggBosInfo {
    pub stream_serial: u32,
    pub codec: OggStreamCodec,
    pub codec_version: Option<u32>,
    pub channels: Option<u8>,
    pub sample_rate: Option<u32>,
    pub bits_per_sample: Option<u8>,
    pub total_samples: Option<u64>,
    pub pre_skip: Option<u16>,
    pub input_sample_rate: Option<u32>,
    pub output_gain: Option<i16>,
    pub mapping_family: Option<u8>,
    pub flac_header_packets: Option<u16>,
}
```

**公開フィールド（12 件）**

| フィールド | 型 | 主に設定されるコーデック | 概要 |
| :--- | :--- | :--- | :--- |
| `stream_serial` | `u32` | すべて | 論理ビットストリームシリアル番号 |
| `codec` | `OggStreamCodec` | すべて | 識別された格納コーデック種別 |
| `codec_version` | `Option<u32>` | Vorbis / Opus / Flac | コーデックヘッダバージョン（Flac は `(major << 8) \| minor`） |
| `channels` | `Option<u8>` | Vorbis / Opus / Flac | チャンネル数 |
| `sample_rate` | `Option<u32>` | Vorbis / Opus / Flac | サンプリングレート（Hz。Opus は常に `Some(48_000)`） |
| `bits_per_sample` | `Option<u8>` | Flac | 1 サンプルあたりビット深度 |
| `total_samples` | `Option<u64>` | Flac | `STREAMINFO` に記録された総サンプル数 |
| `pre_skip` | `Option<u16>` | Opus | 48 kHz 基準の初期破棄サンプル数 |
| `input_sample_rate` | `Option<u32>` | Opus | 符号化前の元入力サンプリングレート（Hz） |
| `output_gain` | `Option<i16>` | Opus | Q7.8 形式の出力ゲイン |
| `mapping_family` | `Option<u8>` | Opus | チャンネルマッピングファミリー |
| `flac_header_packets` | `Option<u16>` | Flac | Ogg FLAC ヘッダパケット数 |

### unknown

[コード例を見る](../../../examples/codec_ogg/types/OggBosInfo.md#unknown)

```rust
pub const fn unknown(stream_serial: u32, codec: OggStreamCodec) -> Self
```

`stream_serial` と `codec` のみを設定し、残り 10 個の任意属性をすべて `None` にした最小の `OggBosInfo` を構築します。

---

## `OggStreamCodec`

**型定義・トレイト実装**

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum OggStreamCodec {
    Flac,
    Opus,
    Skeleton,
    Speex,
    Theora,
    Unknown,
    Vorbis,
}
```

**バリアント一覧（7 件）**

| バリアント | `as_str()` | `is_audio_codec()` | 概要 |
| :--- | :--- | :---: | :--- |
| `Flac` | `"FLAC"` | `true` | Ogg FLAC（`\x7FFLAC`） |
| `Opus` | `"Opus"` | `true` | Ogg Opus（`OpusHead`） |
| `Skeleton` | `"Skeleton"` | `false` | Ogg Skeleton メタデータ（`fishead\0`） |
| `Speex` | `"Speex"` | `true` | Ogg Speex（`Speex   `） |
| `Theora` | `"Theora"` | `false` | Ogg Theora 映像（`\x80theora`） |
| `Unknown` | `"Unknown"` | `false` | 未識別・非対応マジック |
| `Vorbis` | `"Vorbis"` | `true` | Ogg Vorbis（`\x01vorbis`） |

### as_str

[コード例を見る](../../../examples/codec_ogg/types/OggBosInfo.md#as_str)

```rust
pub const fn as_str(self) -> &'static str
```

コーデック識別名の静的文字列スライスを返します。

### is_audio_codec

[コード例を見る](../../../examples/codec_ogg/types/OggBosInfo.md#is_audio_codec)

```rust
pub const fn is_audio_codec(self) -> bool
```

`Flac` / `Opus` / `Speex` / `Vorbis` のいずれかである場合のみ `true` を返します。

関連：[OggDemuxer](../OggDemuxer.md)、[OggProbeAndHelpers](../OggProbeAndHelpers.md)
