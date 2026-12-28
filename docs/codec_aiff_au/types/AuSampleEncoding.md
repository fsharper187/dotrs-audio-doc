[仕様トップ](../../index.md) > [codec_aiff_au](../index.md) > AuSampleEncoding ｜ [この型のコード例一覧へ](../../../examples/codec_aiff_au/types/AuSampleEncoding.md)

# AuSampleEncoding

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::types`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec"`（個別コーデック Feature 不要・常時公開） / `dotrs_audio_codec` 側は常時公開
- **概要**: Sun Microsystems / NeXT `.au` / `.snd` ヘッダの `encoding` コード値に対応する全 8 種類のサンプル符号化形式と、バイト数・ビット深度・共通 `WaveSampleEncoding` との相互変換を提供する列挙型です。

## 定義・トレイト実装・関連定数

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum AuSampleEncoding {
    G711ALaw,
    G711MuLaw,
    IeeeFloat32Be,
    IeeeFloat64Be,
    LpcmI8,
    LpcmI16Be,
    LpcmI24Be,
    LpcmI32Be,
}
```

| バリアント（全 8 種） | AU コード値 | バイト数／サンプル | ビット深度 |
| :--- | :---: | :---: | :---: |
| `G711MuLaw` | `1` | `1` | `8` |
| `LpcmI8` | `2` | `1` | `8` |
| `LpcmI16Be` | `3` | `2` | `16` |
| `LpcmI24Be` | `4` | `3` | `24` |
| `LpcmI32Be` | `5` | `4` | `32` |
| `IeeeFloat32Be` | `6` | `4` | `32` |
| `IeeeFloat64Be` | `7` | `8` | `64` |
| `G711ALaw` | `27` | `1` | `8` |

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `code` | メソッド（`const fn`） | `codec` / 常時 | AU ヘッダの `encoding` コード値を返す |
| `from_code` | 関連関数（`const fn`） | `codec` / 常時 | コード値から列挙値へ変換（未対応は `None`） |
| `bytes_per_sample` | メソッド（`const fn`） | `codec` / 常時 | 1 サンプルあたりのバイト数を返す |
| `bits_per_sample` | メソッド（`const fn`） | `codec` / 常時 | 1 サンプルあたりのビット深度を返す |
| `to_wave_encoding` | メソッド（`const fn`） | `codec` / 常時 | 共通 `WaveSampleEncoding` へ変換 |
| `from_wave_encoding` | 関連関数（`const fn`） | `codec` / 常時 | 共通 `WaveSampleEncoding` から変換（非対応は `None`） |

## 詳細リファレンス

### code

- **シグネチャ**: `pub const fn code(self) -> u32`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: AU ヘッダに格納される 32-bit 符号化コード値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuSampleEncoding.md#code`](../../../examples/codec_aiff_au/types/AuSampleEncoding.md#code)

### from_code

- **シグネチャ**: `pub const fn from_code(code: u32) -> Option<Self>`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: AU ヘッダの符号化コード値から `AuSampleEncoding` へ変換します。未対応コードの場合は `None` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuSampleEncoding.md#from_code`](../../../examples/codec_aiff_au/types/AuSampleEncoding.md#from_code)

### bytes_per_sample

- **シグネチャ**: `pub const fn bytes_per_sample(self) -> u32`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: 1 サンプルあたりの格納バイト数（`1`〜`8`）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuSampleEncoding.md#bytes_per_sample`](../../../examples/codec_aiff_au/types/AuSampleEncoding.md#bytes_per_sample)

### bits_per_sample

- **シグネチャ**: `pub const fn bits_per_sample(self) -> u16`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: 1 サンプルあたりのビット深度（`8`〜`64`）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuSampleEncoding.md#bits_per_sample`](../../../examples/codec_aiff_au/types/AuSampleEncoding.md#bits_per_sample)

### to_wave_encoding

- **シグネチャ**: `pub const fn to_wave_encoding(self) -> WaveSampleEncoding`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: 対応する共通 [`WaveSampleEncoding`](../../codec/types/WaveSampleEncoding.md) を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuSampleEncoding.md#to_wave_encoding`](../../../examples/codec_aiff_au/types/AuSampleEncoding.md#to_wave_encoding)

### from_wave_encoding

- **シグネチャ**: `pub const fn from_wave_encoding(enc: WaveSampleEncoding) -> Option<Self>`
- **Feature**: `dotrs_audio`: `codec` / `dotrs_audio_codec`: 常時公開
- **引数 / 戻り値**: 共通 [`WaveSampleEncoding`](../../codec/types/WaveSampleEncoding.md) から `AuSampleEncoding` へ変換します。非対応の形式では `None` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuSampleEncoding.md#from_wave_encoding`](../../../examples/codec_aiff_au/types/AuSampleEncoding.md#from_wave_encoding)

## 関連型・クロスリファレンス

- [`AuDecoder`](../AuDecoder.md) — `au_encoding`
- [`AuEncoderAndHelpers`](../AuEncoderAndHelpers.md) — エンコーダ本体
- [`AuEncodeOptions`](./AuEncodeOptions.md) — エンコードオプション
- [`WaveSampleEncoding`](../../codec/types/WaveSampleEncoding.md) — 共通サンプル符号化列挙型
