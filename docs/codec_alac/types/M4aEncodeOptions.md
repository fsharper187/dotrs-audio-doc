[仕様トップ](../../index.md) > [codec_alac](../index.md) > M4aEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/M4aEncodeOptions.md)

# `M4aEncodeOptions`

ISO BMFF / M4A（ALAC）エンコーダ用の設定構造体です。全フィールドは非公開で、`const fn` ビルダーメソッドにより設定を構築できます。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 定義 / シグネチャ

- **定義元**: `crates/dotrs-audio-codec/src/m4a/encoder_core.rs`
- **導出トレイト**: `#[derive(Clone, Copy, Debug, Eq, PartialEq)]`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct M4aEncodeOptions { /* 内部フィールド非公開 */ }
```

内部フィールド（非公開）: `sample_rate`, `channels`, `bit_depth`, `alac_options`, `quota`。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定 ALAC 16-bit オプションを構築（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#new) |
| `with_bit_depth` | `Self` | ALAC ビット深度を設定（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#with_bit_depth) |
| `with_alac_options` | `Self` | ALAC 詳細オプションを設定（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#with_alac_options) |
| `with_quota` | `Self` | クォータ上限を設定（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#with_quota) |
| `sample_rate` | `u32` | サンプルレートを取得（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#sample_rate) |
| `channels` | `u16` | チャンネル数を取得（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#channels) |
| `bit_depth` | `u8` | ビット深度を取得（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#bit_depth) |
| `alac_options` | `AlacEncodeOptions` | ALAC 詳細オプションを取得（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#alac_options) |
| `quota` | `CodecQuota` | 適用中のクォータを取得（`const fn`） | [例](../../../examples/codec_alac/types/M4aEncodeOptions.md#quota) |

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#new)

```rust
pub const fn new(sample_rate: u32, channels: u16) -> Self
```

既定値（`bit_depth = 16`、`alac_options = AlacEncodeOptions::new()`、`quota = CodecQuota::new()`）で構築します。

### with_bit_depth

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#with_bit_depth)

```rust
pub const fn with_bit_depth(mut self, bit_depth: u8) -> Self
```

ALAC ビット深度（`16` / `20` / `24` / `32`）を設定します。

### with_alac_options

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#with_alac_options)

```rust
pub const fn with_alac_options(mut self, opts: AlacEncodeOptions) -> Self
```

ALAC 詳細エンコードオプション（[`AlacEncodeOptions`](./AlacEncodeOptions.md)）を設定します。

### with_quota

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

適用する `CodecQuota` 上限を設定します。

### sample_rate

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

設定中のサンプルレート（Hz）を返します。

### channels

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#channels)

```rust
pub const fn channels(&self) -> u16
```

設定中のチャンネル数を返します。

### bit_depth

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#bit_depth)

```rust
pub const fn bit_depth(&self) -> u8
```

設定中の ALAC ビット深度を返します。

### alac_options

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#alac_options)

```rust
pub const fn alac_options(&self) -> AlacEncodeOptions
```

設定中の `AlacEncodeOptions`（コピー）を返します。

### quota

[コード例を見る](../../../examples/codec_alac/types/M4aEncodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の `CodecQuota`（コピー）を返します。

## 関連リンク

- [M4aEncoder](../M4aEncoder.md)
- [M4aHelpers](../M4aHelpers.md)
- [AlacEncodeOptions](./AlacEncodeOptions.md)
- [codec ドメイン](../../codec/index.md)
