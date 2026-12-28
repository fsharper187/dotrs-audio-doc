[仕様トップ](../../index.md) > [codec_qoa](../index.md) > QoaEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_qoa/types/QoaEncodeOptions.md)

# QoaEncodeOptions

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa::encoder`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-qoa"` / `dotrs_audio_codec` 側は `feature = "qoa"`
- **概要**: QOA エンコード時のサンプルレート・チャンネル数・ストリーミングヘッダモード・クォータを保持する `Copy` 可能なビルダー型オプション構造体です。全メソッドが `pub const fn` です。

## 定義・トレイト実装・関連定数

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct QoaEncodeOptions { /* 内部フィールド非公開 */ }
```

- **既定値**: `streaming = false`（静的ファイルモード）、`quota = CodecQuota::new()`。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `new` | 関連関数（`const fn`） | `codec-qoa` / `qoa` | 既定エンコード設定（静的ファイルモード）を構築 |
| `with_sample_rate` | メソッド（`const fn`） | `codec-qoa` / `qoa` | サンプルレート（Hz）を設定 |
| `with_channels` | メソッド（`const fn`） | `codec-qoa` / `qoa` | チャンネル数を設定 |
| `with_streaming` | メソッド（`const fn`） | `codec-qoa` / `qoa` | ストリーミングヘッダモードを設定 |
| `with_quota` | メソッド（`const fn`） | `codec-qoa` / `qoa` | 検証・メモリ上限クォータを設定 |
| `sample_rate` | メソッド（`const fn`） | `codec-qoa` / `qoa` | サンプルレート（Hz）を取得 |
| `channels` | メソッド（`const fn`） | `codec-qoa` / `qoa` | チャンネル数を取得 |
| `is_streaming` | メソッド（`const fn`） | `codec-qoa` / `qoa` | ストリーミングヘッダモード有効判定を返す |
| `quota` | メソッド（`const fn`） | `codec-qoa` / `qoa` | 適用中クォータを取得 |

## 詳細リファレンス

### new

- **シグネチャ**: `pub const fn new(sample_rate: u32, channels: u16) -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: サンプルレート（Hz）とチャンネル数を受け取り、静的ファイルモード（`streaming = false`）・既定クォータの設定を返します。
- **エラー条件**: なし（値域検証は `QoaEncoder::create` 時に実施されます）。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#new`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#new)

### with_sample_rate

- **シグネチャ**: `pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: サンプルレート（Hz）を変更した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#with_sample_rate`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#with_sample_rate)

### with_channels

- **シグネチャ**: `pub const fn with_channels(mut self, channels: u16) -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: チャンネル数を変更した値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#with_channels`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#with_channels)

### with_streaming

- **シグネチャ**: `pub const fn with_streaming(mut self, streaming: bool) -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `true` にすると `file_header.samples = 0` を維持し、`finalize` 時のシークバック更新を行いません。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#with_streaming`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#with_streaming)

### with_quota

- **シグネチャ**: `pub const fn with_quota(mut self, quota: CodecQuota) -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 適用する [`CodecQuota`](../../codec/CodecQuota.md) を設定します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#with_quota`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#with_quota)

### sample_rate

- **シグネチャ**: `pub const fn sample_rate(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 設定中のサンプルレート（Hz）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#sample_rate`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#sample_rate)

### channels

- **シグネチャ**: `pub const fn channels(&self) -> u16`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 設定中のチャンネル数を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#channels`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#channels)

### is_streaming

- **シグネチャ**: `pub const fn is_streaming(&self) -> bool`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: ストリーミングヘッダモードが有効であれば `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#is_streaming`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#is_streaming)

### quota

- **シグネチャ**: `pub const fn quota(&self) -> CodecQuota`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 適用中の [`CodecQuota`](../../codec/CodecQuota.md) のコピーを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaEncodeOptions.md#quota`](../../../examples/codec_qoa/types/QoaEncodeOptions.md#quota)

## 関連型・クロスリファレンス

- [`QoaEncoder`](../QoaEncoder.md) — エンコーダ本体
- [`QoaHelpers`](../QoaHelpers.md) — 一括ヘルパー関数群
- [`CodecQuota`](../../codec/CodecQuota.md) — 検証クォータ
