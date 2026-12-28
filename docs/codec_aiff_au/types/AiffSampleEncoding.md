[仕様トップ](../../index.md) > [codec_aiff_au](../index.md) > AiffSampleEncoding ｜ [この型のコード例一覧へ](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md)

# AiffSampleEncoding

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::types`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec"`（個別コーデック Feature 不要・常時公開） / `dotrs_audio_codec` 側は常時公開
- **概要**: AIFF / AIFF-C が扱う全 13 種類のサンプル符号化形式と、標準 `AIFF` 格納可否・既定 `AIFC` FourCC・`COMM.sampleSize`・`compressionName` および共通 `WaveSampleEncoding` との相互変換を提供する列挙型です。

## 定義・トレイト実装・関連定数

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum AiffSampleEncoding {
    G711ALaw,
    G711MuLaw,
    IeeeFloat32Be,
    IeeeFloat64Be,
    Ima4Adpcm,
    LpcmI8,
    LpcmI16Be,
    LpcmI16Le,
    LpcmI24Be,
    LpcmI24Le,
    LpcmI32Be,
    LpcmI32Le,
    LpcmU8,
}
```

| バリアント（全 13 種） | 標準 AIFF 可否 | 既定 FourCC | `COMM.sampleSize` | 既定 `compressionName` |
| :--- | :---: | :---: | :---: | :--- |
| `G711ALaw` | 不可 | `*b"alaw"` | `8` | `b"A-Law 2:1"` |
| `G711MuLaw` | 不可 | `*b"ulaw"` | `8` | `b"mu-Law 2:1"` |
| `IeeeFloat32Be` | 不可 | `*b"fl32"` | `32` | `b"32-bit floating point"` |
| `IeeeFloat64Be` | 不可 | `*b"fl64"` | `64` | `b"64-bit floating point"` |
| `Ima4Adpcm` | 不可 | `*b"ima4"` | `16` | `b"IMA 4:1"` |
| `LpcmI8` | 可 | `*b"NONE"` | `8` | `b"not compressed"` |
| `LpcmI16Be` | 可 | `*b"NONE"` | `16` | `b"not compressed"` |
| `LpcmI16Le` | 不可 | `*b"sowt"` | `16` | `b"Signed LE PCM"` |
| `LpcmI24Be` | 可 | `*b"NONE"` | `24` | `b"not compressed"` |
| `LpcmI24Le` | 不可 | `*b"sowt"` | `24` | `b"Signed LE PCM"` |
| `LpcmI32Be` | 可 | `*b"NONE"` | `32` | `b"not compressed"` |
| `LpcmI32Le` | 不可 | `*b"sowt"` | `32` | `b"Signed LE PCM"` |
| `LpcmU8` | 不可 | `*b"raw "` | `8` | `b"Unsigned 8-bit PCM"` |

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `to_wave_encoding` | メソッド（`const fn`） | `codec` / 常時 | 共通 `WaveSampleEncoding` へ変換 |
| `from_wave_encoding` | 関連関数（`const fn`） | `codec` / 常時 | 共通 `WaveSampleEncoding` から変換（非対応は `None`） |
| `is_uncompressed_be_lpcm` | メソッド（`const fn`） | `codec` / 常時 | 標準 `AIFF` に格納可能な非圧縮 BE LPCM か判定 |
| `default_aifc_fourcc` | メソッド（`const fn`） | `codec` / 常時 | `AIFC` 既定 FourCC を返す |
| `comm_sample_size` | メソッド（`const fn`） | `codec` / 常時 | `COMM.sampleSize` のビット深度値を返す |
| `default_compression_name` | メソッド（`const fn`） | `codec` / 常時 | `AIFC` の既定 `compressionName` 本文バイト列を返す |

## 詳細リファレンス

### to_wave_encoding

- **シグネチャ**: `pub const fn to_wave_encoding(self) -> WaveSampleEncoding`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: 対応する共通 [`WaveSampleEncoding`](../../codec/types/WaveSampleEncoding.md) を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffSampleEncoding.md#to_wave_encoding`](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md#to_wave_encoding)

### from_wave_encoding

- **シグネチャ**: `pub const fn from_wave_encoding(enc: WaveSampleEncoding) -> Option<Self>`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: 共通 [`WaveSampleEncoding`](../../codec/types/WaveSampleEncoding.md) に対応する `AiffSampleEncoding` を返します。非対応の符号化形式では `None` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffSampleEncoding.md#from_wave_encoding`](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md#from_wave_encoding)

### is_uncompressed_be_lpcm

- **シグネチャ**: `pub const fn is_uncompressed_be_lpcm(self) -> bool`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: `LpcmI8` / `LpcmI16Be` / `LpcmI24Be` / `LpcmI32Be` のいずれかであれば `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffSampleEncoding.md#is_uncompressed_be_lpcm`](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md#is_uncompressed_be_lpcm)

### default_aifc_fourcc

- **シグネチャ**: `pub const fn default_aifc_fourcc(self) -> [u8; 4]`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: `FORM/AIFC` の `COMM.compressionType` 既定 FourCC 4 バイト配列を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffSampleEncoding.md#default_aifc_fourcc`](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md#default_aifc_fourcc)

### comm_sample_size

- **シグネチャ**: `pub const fn comm_sample_size(self) -> i16`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: `COMM` チャンクに記録する `sampleSize`（ビット深度値）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffSampleEncoding.md#comm_sample_size`](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md#comm_sample_size)

### default_compression_name

- **シグネチャ**: `pub const fn default_compression_name(self) -> &'static [u8]`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: `FORM/AIFC` の既定 `compressionName`（Pascal 文字列の長さバイトを除いた本文）バイト列を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffSampleEncoding.md#default_compression_name`](../../../examples/codec_aiff_au/types/AiffSampleEncoding.md#default_compression_name)

## 関連型・クロスリファレンス

- [`AiffDecoder`](../AiffDecoder.md) — `aiff_encoding`
- [`AiffEncoder`](../AiffEncoder.md) — エンコーダ本体
- [`AiffEncodeOptions`](./AiffEncodeOptions.md) — エンコードオプション
- [`WaveSampleEncoding`](../../codec/types/WaveSampleEncoding.md) — 共通サンプル符号化列挙型
