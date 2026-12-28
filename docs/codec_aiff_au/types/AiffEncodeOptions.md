[仕様トップ](../../index.md) > [codec_aiff_au](../index.md) > AiffEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md)

# AiffEncodeOptions

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::aiff::encoder`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-aiff"` / `dotrs_audio_codec` 側は `feature = "aiff"`
- **概要**: AIFF / AIFF-C エンコード時のサンプルレート・チャンネル数・符号化形式・コンテナモード・圧縮タイプ FourCC・`ima4` パケット数記録フラグ・クォータを保持する `Copy` 可能なビルダー型オプション構造体です。

## 定義・トレイト実装・関連定数

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct AiffEncodeOptions { /* 内部フィールド非公開 */ }
```

- **既定値**: `container_mode = AiffContainerMode::Auto`、`compression_type = None`、`ima4_comm_packet_count = false`、`quota = CodecQuota::new()`。
- **全メソッドが `pub const fn`** のため、`const` コンテキストで設定を構築できます。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `new` | 関連関数（`const fn`） | `codec-aiff` / `aiff` | 既定設定を構築 |
| `with_container_mode` | メソッド（`const fn`） | `codec-aiff` / `aiff` | 出力コンテナモードを設定 |
| `with_encoding` | メソッド（`const fn`） | `codec-aiff` / `aiff` | サンプル符号化形式を設定 |
| `with_sample_rate` | メソッド（`const fn`） | `codec-aiff` / `aiff` | サンプルレート（Hz）を設定 |
| `with_channels` | メソッド（`const fn`） | `codec-aiff` / `aiff` | チャンネル数を設定 |
| `with_compression_type` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `AIFC` 書き出し時の圧縮タイプ FourCC を明示指定 |
| `with_ima4_comm_packet_count` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `ima4` で `COMM.numSampleFrames` にパケット数を記録するか設定 |
| `with_quota` | メソッド（`const fn`） | `codec-aiff` / `aiff` | 検証・メモリ上限クォータを設定 |
| `container_mode` | メソッド（`const fn`） | `codec-aiff` / `aiff` | 出力コンテナモードを取得 |
| `encoding` | メソッド（`const fn`） | `codec-aiff` / `aiff` | サンプル符号化形式を取得 |
| `sample_rate` | メソッド（`const fn`） | `codec-aiff` / `aiff` | サンプルレート（Hz）を取得 |
| `channels` | メソッド（`const fn`） | `codec-aiff` / `aiff` | チャンネル数を取得 |
| `compression_type` | メソッド（`const fn`） | `codec-aiff` / `aiff` | 明示指定 FourCC を取得 |
| `ima4_comm_packet_count` | メソッド（`const fn`） | `codec-aiff` / `aiff` | `ima4` パケット数記録フラグを取得 |
| `quota` | メソッド（`const fn`） | `codec-aiff` / `aiff` | 適用中クォータを取得 |

## 詳細リファレンス

### new

- **シグネチャ**: `pub const fn new(sample_rate: u32, channels: u16, encoding: AiffSampleEncoding) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: サンプルレート（Hz）・チャンネル数・[`AiffSampleEncoding`](./AiffSampleEncoding.md) を指定し、既定設定を返します。
- **エラー条件**: なし（実際の値域検証は `AiffEncoder::create` 時に実施されます）。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#new`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#new)

### with_container_mode

- **シグネチャ**: `pub const fn with_container_mode(mut self, container_mode: AiffContainerMode) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: [`AiffContainerMode`](./AiffContainerMode.md) を設定した新しい値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_container_mode`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_container_mode)

### with_encoding

- **シグネチャ**: `pub const fn with_encoding(mut self, encoding: AiffSampleEncoding) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: サンプル符号化形式を変更した新しい値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_encoding`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_encoding)

### with_sample_rate

- **シグネチャ**: `pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: サンプルレート（Hz）を変更した新しい値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_sample_rate`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_sample_rate)

### with_channels

- **シグネチャ**: `pub const fn with_channels(mut self, channels: u16) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: チャンネル数を変更した新しい値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_channels`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_channels)

### with_compression_type

- **シグネチャ**: `pub const fn with_compression_type(mut self, fourcc: [u8; 4]) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `AIFC` 書き出し時の `COMM.compressionType` FourCC を明示指定します（標準 `AIFF` で指定するとエンコーダ作成時にエラーとなります）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_compression_type`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_compression_type)

### with_ima4_comm_packet_count

- **シグネチャ**: `pub const fn with_ima4_comm_packet_count(mut self, use_packet_count: bool) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `true` を指定すると `ima4` 書き出し時に `COMM.numSampleFrames` へパケット数を記録します（既定は `false` でサンプルフレーム数）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_ima4_comm_packet_count`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_ima4_comm_packet_count)

### with_quota

- **シグネチャ**: `pub const fn with_quota(mut self, quota: CodecQuota) -> Self`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 適用する [`CodecQuota`](../../codec/CodecQuota.md) を設定します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#with_quota`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#with_quota)

### container_mode

- **シグネチャ**: `pub const fn container_mode(&self) -> AiffContainerMode`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 設定中の出力コンテナモードを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#container_mode`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#container_mode)

### encoding

- **シグネチャ**: `pub const fn encoding(&self) -> AiffSampleEncoding`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 設定中のサンプル符号化形式を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#encoding`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#encoding)

### sample_rate

- **シグネチャ**: `pub const fn sample_rate(&self) -> u32`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 設定中のサンプルレート（Hz）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#sample_rate`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#sample_rate)

### channels

- **シグネチャ**: `pub const fn channels(&self) -> u16`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 設定中のチャンネル数を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#channels`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#channels)

### compression_type

- **シグネチャ**: `pub const fn compression_type(&self) -> Option<[u8; 4]>`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 明示指定されている FourCC を返します（未指定時は `None`）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#compression_type`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#compression_type)

### ima4_comm_packet_count

- **シグネチャ**: `pub const fn ima4_comm_packet_count(&self) -> bool`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: `ima4` で `COMM.numSampleFrames` にパケット数を記録する場合に `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#ima4_comm_packet_count`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#ima4_comm_packet_count)

### quota

- **シグネチャ**: `pub const fn quota(&self) -> CodecQuota`
- **Feature**: `dotrs_audio`: `codec-aiff` / `dotrs_audio_codec`: `aiff`
- **引数 / 戻り値**: 適用中の [`CodecQuota`](../../codec/CodecQuota.md) のコピーを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_aiff_au/types/AiffEncodeOptions.md#quota`](../../../examples/codec_aiff_au/types/AiffEncodeOptions.md#quota)

## 関連型・クロスリファレンス

- [`AiffEncoder`](../AiffEncoder.md) — エンコーダ本体
- [`AiffHelpers`](../AiffHelpers.md) — 一括エンコードヘルパー
- [`AiffContainerMode`](./AiffContainerMode.md) — コンテナ出力モード
- [`AiffSampleEncoding`](./AiffSampleEncoding.md) — サンプル符号化形式
- [`CodecQuota`](../../codec/CodecQuota.md) — 検証クォータ
