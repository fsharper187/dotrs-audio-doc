[仕様トップ](../../index.md) > [codec_aiff_au](../index.md) > AuEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_aiff_au/types/AuEncodeOptions.md)

# AuEncodeOptions

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::au::encoder`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-au"` / `dotrs_audio_codec` 側は `feature = "au"`
- **概要**: Sun Microsystems / NeXT `.au` / `.snd` エンコード時のサンプルレート・チャンネル数・符号化形式・任意アノテーション（UTF-8 または生バイト列）・クォータを保持するビルダー型オプション構造体です。

## 定義・トレイト実装・関連定数

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct AuEncodeOptions { /* 内部フィールド非公開 */ }
```

- **注意**: 内部に `annotation: Vec<u8>` を保持するため `Copy` は非実装です。
- **アノテーション扱い**: 非空の場合はエンコーダ `create` 時に最低 1 バイトの NUL 終端を付与したうえで 8 バイト境界へ切り上げパディングし、`quota.validate_metadata_bytes` で検証します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `new` | 関連関数（`const fn`） | `codec-au` / `au` | 既定設定（アノテーション空・既定クォータ）を構築 |
| `with_annotation` | メソッド | `codec-au` / `au` | UTF-8 アノテーション文字列を設定 |
| `with_annotation_bytes` | メソッド | `codec-au` / `au` | 任意バイト列のアノテーションを設定 |
| `with_encoding` | メソッド（`const fn`） | `codec-au` / `au` | サンプル符号化形式を設定 |
| `with_sample_rate` | メソッド（`const fn`） | `codec-au` / `au` | サンプルレート（Hz）を設定 |
| `with_channels` | メソッド（`const fn`） | `codec-au` / `au` | チャンネル数を設定 |
| `with_quota` | メソッド（`const fn`） | `codec-au` / `au` | 検証・メモリ上限クォータを設定 |
| `encoding` | メソッド（`const fn`） | `codec-au` / `au` | サンプル符号化形式を取得 |
| `sample_rate` | メソッド（`const fn`） | `codec-au` / `au` | サンプルレート（Hz）を取得 |
| `channels` | メソッド（`const fn`） | `codec-au` / `au` | チャンネル数を取得 |
| `annotation_bytes` | メソッド | `codec-au` / `au` | アノテーションバイト列を取得 |
| `quota` | メソッド（`const fn`） | `codec-au` / `au` | 適用中クォータを取得 |

## 詳細リファレンス

### new

- **シグネチャ**: `pub const fn new(sample_rate: u32, channels: u16, encoding: AuSampleEncoding) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: サンプルレート（Hz）・チャンネル数・[`AuSampleEncoding`](./AuSampleEncoding.md) を指定して既定設定（アノテーション空・既定クォータ）を返します。
- **エラー条件**: なし（値域検証は `AuEncoder::create` 時に実施されます）。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#new`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#new)

### with_annotation

- **シグネチャ**: `pub fn with_annotation(mut self, annotation: &str) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: UTF-8 文字列のアノテーションを設定した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#with_annotation`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#with_annotation)

### with_annotation_bytes

- **シグネチャ**: `pub fn with_annotation_bytes(mut self, annotation: &[u8]) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 任意バイト列のアノテーションを設定した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#with_annotation_bytes`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#with_annotation_bytes)

### with_encoding

- **シグネチャ**: `pub const fn with_encoding(mut self, encoding: AuSampleEncoding) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: サンプル符号化形式を変更した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#with_encoding`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#with_encoding)

### with_sample_rate

- **シグネチャ**: `pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: サンプルレート（Hz）を変更した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#with_sample_rate`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#with_sample_rate)

### with_channels

- **シグネチャ**: `pub const fn with_channels(mut self, channels: u16) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: チャンネル数を変更した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#with_channels`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#with_channels)

### with_quota

- **シグネチャ**: `pub const fn with_quota(mut self, quota: CodecQuota) -> Self`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 適用する [`CodecQuota`](../../codec/CodecQuota.md) を設定します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#with_quota`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#with_quota)

### encoding

- **シグネチャ**: `pub const fn encoding(&self) -> AuSampleEncoding`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 設定中のサンプル符号化形式を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#encoding`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#encoding)

### sample_rate

- **シグネチャ**: `pub const fn sample_rate(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 設定中のサンプルレート（Hz）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#sample_rate`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#sample_rate)

### channels

- **シグネチャ**: `pub const fn channels(&self) -> u16`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 設定中のチャンネル数を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#channels`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#channels)

### annotation_bytes

- **シグネチャ**: `pub fn annotation_bytes(&self) -> &[u8]`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 設定されているアノテーションのバイトスライスを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#annotation_bytes`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#annotation_bytes)

### quota

- **シグネチャ**: `pub const fn quota(&self) -> CodecQuota`
- **Feature**: `dotrs_audio`: `codec-au` / `dotrs_audio_codec`: `au`
- **引数 / 戻り値**: 適用中の [`CodecQuota`](../../codec/CodecQuota.md) のコピーを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AuEncodeOptions.md#quota`](../../../examples/codec_aiff_au/types/AuEncodeOptions.md#quota)

## 関連型・クロスリファレンス

- [`AuEncoderAndHelpers`](../AuEncoderAndHelpers.md) — エンコーダ・一括ヘルパー
- [`AuSampleEncoding`](./AuSampleEncoding.md) — サンプル符号化形式
- [`CodecQuota`](../../codec/CodecQuota.md) — 検証クォータ
