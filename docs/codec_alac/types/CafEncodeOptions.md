[仕様トップ](../../index.md) > [codec_alac](../index.md) > CafEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/CafEncodeOptions.md)

# `CafEncodeOptions`

CAF エンコーダの出力符号化形式を表す列挙型 `CafOutputEncoding` と、レート・チャンネル数・符号化設定・ALAC オプション・`info` メタデータ・クォータをまとめる `CafEncodeOptions` のリファレンスです。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

- **収録公開シンボル数**: **2 件**（`CafOutputEncoding`, `CafEncodeOptions`）
- **定義元**: `crates/dotrs-audio-codec/src/caf/encoder_core.rs`

## 1. `CafOutputEncoding`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum CafOutputEncoding {
    Alac { bit_depth: u8 },
    Lpcm(WaveSampleEncoding),
}
```

| バリアント | 説明 |
| :--- | :--- |
| `Alac { bit_depth: u8 }` | ALAC 可逆圧縮（`bit_depth` は `16` / `20` / `24` / `32`） |
| `Lpcm(WaveSampleEncoding)` | 非圧縮 Linear PCM（`LpcmI8`, `LpcmI16Be`/`Le`, `LpcmI24Be`/`Le`, `LpcmI32Be`/`Le`, `IeeeFloat32Be`/`Le`, `IeeeFloat64Be`/`Le` の 11 形式に対応） |

## 2. `CafEncodeOptions`

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct CafEncodeOptions { /* 内部フィールド非公開 */ }
```

- 導出トレイト: `Clone`, `Debug`, `Eq`, `PartialEq`（内部に `info_entries: Vec<(String, String)>` を保持するため `Copy` 非実装）
- 内部フィールド（非公開）: `sample_rate`, `channels`, `encoding`, `alac_options`, `info_entries`, `quota`

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定 ALAC 16-bit オプションを構築（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#new) |
| `with_alac_bit_depth` | `Self` | ALAC 出力ビット深度を選択（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#with_alac_bit_depth) |
| `with_lpcm_encoding` | `Self` | LPCM 出力形式を選択（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#with_lpcm_encoding) |
| `with_alac_options` | `Self` | ALAC 詳細オプションを設定（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#with_alac_options) |
| `with_info` | `Self` | CAF `info` チャンクへ Key-Value を追加 | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#with_info) |
| `with_quota` | `Self` | クォータ上限を設定（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#with_quota) |
| `sample_rate` | `u32` | サンプルレートを取得（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#sample_rate) |
| `channels` | `u16` | チャンネル数を取得（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#channels) |
| `encoding` | `CafOutputEncoding` | 出力符号化設定を取得（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#encoding) |
| `alac_options` | `AlacEncodeOptions` | ALAC 詳細オプションを取得（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#alac_options) |
| `quota` | `CodecQuota` | 適用中のクォータを取得（`const fn`） | [例](../../../examples/codec_alac/types/CafEncodeOptions.md#quota) |

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#new)

```rust
pub const fn new(sample_rate: u32, channels: u16) -> Self
```

既定値（`encoding = CafOutputEncoding::Alac { bit_depth: 16 }`、`alac_options = AlacEncodeOptions::new()`、`info_entries = Vec::new()`、`quota = CodecQuota::new()`）で構築します。

### with_alac_bit_depth

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#with_alac_bit_depth)

```rust
pub const fn with_alac_bit_depth(mut self, bit_depth: u8) -> Self
```

出力形式を `CafOutputEncoding::Alac { bit_depth }`（16 / 20 / 24 / 32-bit）に設定します。

### with_lpcm_encoding

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#with_lpcm_encoding)

```rust
pub const fn with_lpcm_encoding(mut self, encoding: WaveSampleEncoding) -> Self
```

出力形式を `CafOutputEncoding::Lpcm(encoding)` に設定します。

### with_alac_options

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#with_alac_options)

```rust
pub const fn with_alac_options(mut self, opts: AlacEncodeOptions) -> Self
```

ALAC エンコード詳細設定（[`AlacEncodeOptions`](./AlacEncodeOptions.md)）を上書きします。

### with_info

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#with_info)

```rust
pub fn with_info(mut self, key: &str, value: &str) -> Self
```

CAF `info` チャンクに書き込む Key-Value 文字列ペアを末尾に追加します。

### with_quota

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

適用する `CodecQuota` 上限を設定します。

### sample_rate

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

設定中のサンプルレート（Hz）を返します。

### channels

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#channels)

```rust
pub const fn channels(&self) -> u16
```

設定中のチャンネル数を返します。

### encoding

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#encoding)

```rust
pub const fn encoding(&self) -> CafOutputEncoding
```

設定中の出力符号化形式を返します。

### alac_options

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#alac_options)

```rust
pub const fn alac_options(&self) -> AlacEncodeOptions
```

設定中の `AlacEncodeOptions`（コピー）を返します。

### quota

[コード例を見る](../../../examples/codec_alac/types/CafEncodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の `CodecQuota`（コピー）を返します。

## 関連リンク

- [CafEncoder](../CafEncoder.md)
- [CafHelpers](../CafHelpers.md)
- [AlacEncodeOptions](./AlacEncodeOptions.md)
- [codec ドメイン](../../codec/index.md)
