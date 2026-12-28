[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacEncodeOptions.md)

# FlacEncodeOptions

[FlacEncoder](../FlacEncoder.md) および [FlacEncodeHelpers](../FlacEncodeHelpers.md) で使用する RFC 9639 FLAC 可逆エンコード設定型です。

* **所属クレート / モジュール：** `dotrs_audio_codec::FlacEncodeOptions`（定義：`dotrs_audio_codec::flac::options::FlacEncodeOptions`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・実装トレイト

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct FlacEncodeOptions { /* 内部フィールド非公開 */ }
```

| トレイト | 備考 |
| :--- | :--- |
| `Default` | `FlacEncodeOptions::new()` を返します |
| `Clone` | 設定を複製します |
| `Debug` | デバッグ整形出力 |
| `Eq`, `PartialEq` | 値比較 |

---

## `FlacEncoder::create` 時の検証規則

* `channels`：`1..=8`（[FLAC_MAX_CHANNELS](../FlacConstants.md#flac_max_channels)）
* `sample_rate`：`1..=655_350` Hz（[FLAC_MAX_SAMPLE_RATE](../FlacConstants.md#flac_max_sample_rate)）
* `bits_per_sample`：`4..=32` bit
* `block_size`：`16..=65_535`
* `max_lpc_order`：`0..=32`
* `max_partition_order`：`0..=8`
* `qlp_precision`（明示指定時）：`1..=15` bit
* `VORBIS_COMMENT` キー：1 文字以上、ASCII `0x20..=0x7D`（`=` は不可）。コメント件数は `quota.max_chunks().min(4_096)` 以下。
* 各メタデータブロック長：[FLAC_MAX_METADATA_BLOCK_BYTES](../FlacConstants.md#flac_max_metadata_block_bytes)（`0x00FF_FFFF`）以下。

---

## メソッド一覧

| メソッド | 既定値・概要 | コード例 |
| :--- | :--- | :--- |
| `new` | `44_100` Hz / `2` ch / `16`-bit / `Level5` / `Adaptive` / `verify: false` | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#new) |
| `with_sample_rate` | サンプルレート設定（`1..=655_350`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_sample_rate) |
| `with_channels` | チャンネル数設定（`1..=8`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_channels) |
| `with_bits_per_sample` | 量子化ビット深度設定（`4..=32`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_bits_per_sample) |
| `with_compression_level` | 圧縮レベル設定（`Level0..=Level8`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_compression_level) |
| `with_block_size` | 固定ブロックサイズ明示上書き（`16..=65_535`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_block_size) |
| `with_max_lpc_order` | 最大 LPC 次数明示上書き（`0..=32`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_max_lpc_order) |
| `with_qlp_precision` | QLP 精度明示指定（`1..=15`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_qlp_precision) |
| `with_max_partition_order` | 最大 Rice パーティション次数明示上書き（`0..=8`） | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_max_partition_order) |
| `with_stereo_mode` | 2ch ステレオ相関除去モード上書き | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_stereo_mode) |
| `with_seek_table` | `SEEKTABLE` 予約スロット数と間隔を設定 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_seek_table) |
| `with_vorbis_comment` | `VORBIS_COMMENT` タグを 1 件追加 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_vorbis_comment) |
| `with_vendor_string` | ベンダ文字列を設定 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_vendor_string) |
| `with_padding_bytes` | `PADDING` ゼロバイト数を設定 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_padding_bytes) |
| `with_verify` | 自己復号照合の有効／無効を設定 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_verify) |
| `with_quota` | コーデッククォータを設定 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_quota) |
| `sample_rate` | サンプルレート取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#sample_rate) |
| `channels` | チャンネル数取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#channels) |
| `bits_per_sample` | 量子化ビット深度取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#bits_per_sample) |
| `compression_level` | 圧縮レベル取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#compression_level) |
| `effective_block_size` | 実効ブロックサイズ取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_block_size) |
| `effective_max_lpc_order` | 実効最大 LPC 次数取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_max_lpc_order) |
| `qlp_precision` | 明示 QLP 精度取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#qlp_precision) |
| `effective_max_partition_order` | 実効最大 Rice パーティション次数取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_max_partition_order) |
| `effective_stereo_mode` | 実効ステレオ相関除去モード取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_stereo_mode) |
| `seek_point_capacity` | `SEEKTABLE` 予約スロット数取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#seek_point_capacity) |
| `seek_interval_frames` | `SEEKTABLE` 記録間隔（フレーム）取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#seek_interval_frames) |
| `vendor_string` | 明示ベンダ文字列取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#vendor_string) |
| `vorbis_comments` | 登録済みコメント一覧取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#vorbis_comments) |
| `padding_bytes` | `PADDING` バイト数取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#padding_bytes) |
| `verify` | 自己復号照合フラグ取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#verify) |
| `quota` | 適用中クォータ取得 | [例](../../../examples/codec_flac/types/FlacEncodeOptions.md#quota) |

---

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`44_100` Hz / `2` ch / `16`-bit / [FlacCompressionLevel::Level5](./FlacCompressionLevel.md) / 実効ステレオモード `Adaptive` / `verify: false` / `CodecQuota::new()`）で構築します。

### with_sample_rate

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_sample_rate)

```rust
pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self
```

サンプルレート（Hz、`1..=655_350`）を設定します。

### with_channels

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_channels)

```rust
pub const fn with_channels(mut self, channels: u16) -> Self
```

チャンネル数（`1..=8`）を設定します。

### with_bits_per_sample

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_bits_per_sample)

```rust
pub const fn with_bits_per_sample(mut self, bits_per_sample: u8) -> Self
```

量子化ビット深度（`4..=32`）を設定します。

### with_compression_level

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_compression_level)

```rust
pub const fn with_compression_level(mut self, level: FlacCompressionLevel) -> Self
```

[FlacCompressionLevel](./FlacCompressionLevel.md)（`Level0..=Level8`）を設定します。

### with_block_size

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_block_size)

```rust
pub const fn with_block_size(mut self, block_size: u16) -> Self
```

固定ブロックサイズ（`16..=65_535`）を明示的に上書きします。

### with_max_lpc_order

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_max_lpc_order)

```rust
pub const fn with_max_lpc_order(mut self, order: u8) -> Self
```

最大 LPC 予測次数（`0..=32`）を明示的に上書きします。

### with_qlp_precision

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_qlp_precision)

```rust
pub const fn with_qlp_precision(mut self, precision: u8) -> Self
```

LPC 係数の量子化ビット精度（`1..=15`）を明示指定します。

### with_max_partition_order

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_max_partition_order)

```rust
pub const fn with_max_partition_order(mut self, order: u8) -> Self
```

最大 Rice パーティション次数（`0..=8`）を明示的に上書きします。

### with_stereo_mode

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_stereo_mode)

```rust
pub const fn with_stereo_mode(mut self, mode: FlacStereoMode) -> Self
```

2ch ステレオ相関除去モード（[FlacStereoMode](./FlacStereoMode.md)）を明示的に上書きします。

### with_seek_table

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_seek_table)

```rust
pub const fn with_seek_table(mut self, seek_point_capacity: usize, seek_interval_frames: u64) -> Self
```

事前予約する `SEEKTABLE` スロット数と記録間隔（フレーム単位）を設定します。`seek_interval_frames == 0` の場合はブロックサイズ間隔で記録されます。

### with_vorbis_comment

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_vorbis_comment)

```rust
pub fn with_vorbis_comment(mut self, key: &str, value: &str) -> Self
```

`VORBIS_COMMENT` タグを 1 件追加します。キーの書式検証は `FlacEncoder::create` 時に実行されます。

### with_vendor_string

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_vendor_string)

```rust
pub fn with_vendor_string(mut self, vendor: &str) -> Self
```

`VORBIS_COMMENT` に埋め込むベンダ文字列を設定します。未指定でコメントが 1 件以上ある場合は [FLAC_DEFAULT_VENDOR_STRING](../FlacConstants.md#flac_default_vendor_string) が使用されます。

### with_padding_bytes

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_padding_bytes)

```rust
pub const fn with_padding_bytes(mut self, padding_bytes: u32) -> Self
```

`PADDING` メタデータブロックのゼロバイト数を設定します。

### with_verify

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_verify)

```rust
pub const fn with_verify(mut self, verify: bool) -> Self
```

各フレーム出力直後にインメモリ自己復号照合を実行するかどうかを設定します。

### with_quota

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

エンコード時およびメタデータ構築時に適用する `CodecQuota` を設定します。

### sample_rate

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

設定中のサンプルレート（Hz）を返します。

### channels

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#channels)

```rust
pub const fn channels(&self) -> u16
```

設定中のチャンネル数を返します。

### bits_per_sample

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#bits_per_sample)

```rust
pub const fn bits_per_sample(&self) -> u8
```

設定中の量子化ビット深度を返します。

### compression_level

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#compression_level)

```rust
pub const fn compression_level(&self) -> FlacCompressionLevel
```

設定中の圧縮レベルを返します。

### effective_block_size

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_block_size)

```rust
pub const fn effective_block_size(&self) -> u16
```

明示指定値、または未指定時は圧縮レベルの既定ブロックサイズを返します。

### effective_max_lpc_order

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_max_lpc_order)

```rust
pub const fn effective_max_lpc_order(&self) -> u8
```

明示指定値、または未指定時は圧縮レベルの既定最大 LPC 次数を返します。

### qlp_precision

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#qlp_precision)

```rust
pub const fn qlp_precision(&self) -> Option<u8>
```

明示指定された QLP 精度を返します。未指定時は `None` です。

### effective_max_partition_order

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_max_partition_order)

```rust
pub const fn effective_max_partition_order(&self) -> u8
```

明示指定値、または未指定時は圧縮レベルの既定最大 Rice パーティション次数を返します。

### effective_stereo_mode

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#effective_stereo_mode)

```rust
pub const fn effective_stereo_mode(&self) -> FlacStereoMode
```

明示指定値、または未指定時は圧縮レベルの既定ステレオ相関除去モードを返します。

### seek_point_capacity

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#seek_point_capacity)

```rust
pub const fn seek_point_capacity(&self) -> usize
```

予約されている `SEEKTABLE` スロット数を返します。

### seek_interval_frames

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#seek_interval_frames)

```rust
pub const fn seek_interval_frames(&self) -> u64
```

`SEEKTABLE` の記録間隔（フレーム単位）を返します。

### vendor_string

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#vendor_string)

```rust
pub fn vendor_string(&self) -> Option<&str>
```

明示指定されたベンダ文字列を返します。

### vorbis_comments

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#vorbis_comments)

```rust
pub fn vorbis_comments(&self) -> &[(String, String)]
```

登録済みの `(キー, 値)` コメントペア一覧をスライスで返します。

### padding_bytes

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#padding_bytes)

```rust
pub const fn padding_bytes(&self) -> u32
```

`PADDING` ブロックのゼロバイト数を返します。

### verify

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#verify)

```rust
pub const fn verify(&self) -> bool
```

自己復号照合モードが有効な場合に `true` を返します。

### quota

[コード例を見る](../../../examples/codec_flac/types/FlacEncodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の `CodecQuota` のコピーを返します。
