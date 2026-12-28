[仕様トップ](../index.md) > [codec_aiff_au](./index.md) > Ieee80Conversion ｜ [この型のコード例一覧へ](../../examples/codec_aiff_au/Ieee80Conversion.md)

# Ieee80Conversion

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::aiff::ieee80`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-aiff"` / `dotrs_audio_codec` 側は `feature = "aiff"`
- **概要**: AIFF / AIFF-C の `COMM.sampleRate` で使用される 80-bit IEEE 754 拡張精度浮動小数（Apple SANE Big-Endian 10 バイト）と `f64` / `u32` を相互変換する純粋整数ビット演算関数群です。全 4 関数が `pub const fn` であり、非正規化数・無限大・NaN および Round-to-Nearest-Even 丸めに対応しています。

## 定義・トレイト実装・関連定数

本ページに固有の型定義・定数はありません。すべての関数が `#![no_std]` 環境で外部依存ゼロ・ヒープ確保ゼロで動作します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `decode_ieee80_f64` | 自由関数（`const fn`） | `codec-aiff` / `aiff` | 80-bit IEEE 754 BE 10 バイトを `f64` へ復号 |
| `decode_ieee80_sample_rate` | 自由関数（`const fn`） | `codec-aiff` / `aiff` | 80-bit IEEE 754 BE 10 バイトを検証付き `u32` Hz へ復号 |
| `encode_ieee80_f64` | 自由関数（`const fn`） | `codec-aiff` / `aiff` | `f64` を 80-bit IEEE 754 BE 10 バイトへ変換 |
| `encode_ieee80_u32` | 自由関数（`const fn`） | `codec-aiff` / `aiff` | `u32` サンプルレートを 80-bit IEEE 754 BE 10 バイトへ変換 |

## 詳細リファレンス

### decode_ieee80_f64

- **シグネチャ**: `pub const fn decode_ieee80_f64(bytes: &[u8; 10]) -> f64`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: Big-Endian 10 バイトの 80-bit IEEE 754 表現を Round-to-Nearest-Even 丸めで `f64` へ復号します。非正規化数・符号付きゼロ・無限大・NaN（静かな NaN へ正規化）を保持します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/Ieee80Conversion.md#decode_ieee80_f64`](../../examples/codec_aiff_au/Ieee80Conversion.md#decode_ieee80_f64)

### decode_ieee80_sample_rate

- **シグネチャ**: `pub const fn decode_ieee80_sample_rate(bytes: &[u8; 10], quota: &CodecQuota) -> CodecResult<u32>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 80-bit IEEE 754 サンプルレート表現を検証し、最近接偶数丸め後に `quota.validate_sample_rate` を通過した `u32` Hz 値を返します。
- **エラー条件**: 無限大 / NaN、仮数 0、負値、`u32::MAX` 超過、最小値未満（`norm_exp < -1` または丸め結果 `0`）のいずれも `CodecErrorKind::InvalidSampleRate`。さらに [`CodecQuota`](../codec/CodecQuota.md) の `validate_sample_rate` エラーを伝播します。
- **コード例**: [`examples/codec_aiff_au/Ieee80Conversion.md#decode_ieee80_sample_rate`](../../examples/codec_aiff_au/Ieee80Conversion.md#decode_ieee80_sample_rate)

### encode_ieee80_f64

- **シグネチャ**: `pub const fn encode_ieee80_f64(value: f64) -> [u8; 10]`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `f64` 値を純粋整数ビット演算のみで Big-Endian 10 バイトの 80-bit IEEE 754 表現へ変換します。ゼロ・非正規化数・無限大・NaN にも対応します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/Ieee80Conversion.md#encode_ieee80_f64`](../../examples/codec_aiff_au/Ieee80Conversion.md#encode_ieee80_f64)

### encode_ieee80_u32

- **シグネチャ**: `pub const fn encode_ieee80_u32(rate: u32) -> [u8; 10]`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `u32` サンプルレートを Big-Endian 10 バイトの 80-bit IEEE 754 表現へ変換します。`rate == 0` の場合は全ゼロ配列 `[0u8; 10]` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/Ieee80Conversion.md#encode_ieee80_u32`](../../examples/codec_aiff_au/Ieee80Conversion.md#encode_ieee80_u32)

## 関連型・クロスリファレンス

- [`AiffDecoder`](./AiffDecoder.md) — ヘッダ解析で `decode_ieee80_sample_rate` を使用
- [`AiffEncoder`](./AiffEncoder.md) — ヘッダ生成で `encode_ieee80_u32` を使用
- [`CodecError`](../codec/types/CodecError.md) — `CodecErrorKind::InvalidSampleRate` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — `validate_sample_rate`
