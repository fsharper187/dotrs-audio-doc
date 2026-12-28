[仕様トップ](../index.md) > [codec_wav](./index.md) > WavEncodeOptions ｜ [この型のコード例一覧へ](../../examples/codec_wav/WavEncodeOptions.md)

# WavEncodeOptions

WAV / RF64 / AutoRf64 / Wave64 エンコーダおよび一括ヘルパ関数へ渡す不変設定ビルダー構造体です。

* **ファサード公開パス：** `dotrs_audio::codec::WavEncodeOptions`
* **基盤クレート公開パス：** `dotrs_audio_codec::WavEncodeOptions`
* **必要な Cargo Feature：** **`dotrs-audio` は `feature = "codec"` のみで常時公開**（`codec-wav` / `wav` 不要。`dotrs-audio-codec` クレートでは feature なしで常時公開）
* **関連参照：** [WavContainerMode](./types/WavContainerMode.md) / [WaveSampleEncoding](../codec/types/WaveSampleEncoding.md) / [CodecQuota](../codec/CodecQuota.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・既定値

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct WavEncodeOptions { /* 内部フィールド非公開 */ }
```

全 19 公開メソッドは `pub const fn` です。`new` 時の非公開フィールド既定値は以下の通りです。

| 非公開フィールド | 型 | 既定値 |
| :--- | :--- | :--- |
| `container_mode` | `WavContainerMode` | `WavContainerMode::Wav` |
| `encoding` | `WaveSampleEncoding` | 引数 `encoding` |
| `sample_rate` | `u32` | 引数 `sample_rate` |
| `channels` | `u16` | 引数 `channels` |
| `extensible` | `bool` | `false` |
| `valid_bits_per_sample` | `Option<u16>` | `None` |
| `channel_mask` | `Option<u32>` | `None` |
| `adpcm_samples_per_block` | `Option<u16>` | `None` |
| `quota` | `CodecQuota` | `CodecQuota::new()` |

---

## API リファレンス

### new

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#new)

```rust
pub const fn new(sample_rate: u32, channels: u16, encoding: WaveSampleEncoding) -> Self
```

指定のサンプルレート・チャンネル数・符号化形式で既定設定を構築します。

### with_container_mode

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_container_mode)

```rust
pub const fn with_container_mode(mut self, container_mode: WavContainerMode) -> Self
```

出力コンテナモードを設定して返します。

### with_encoding

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_encoding)

```rust
pub const fn with_encoding(mut self, encoding: WaveSampleEncoding) -> Self
```

サンプル符号化形式を設定して返します。

### with_sample_rate

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_sample_rate)

```rust
pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self
```

サンプルレート（Hz）を設定して返します。

### with_channels

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_channels)

```rust
pub const fn with_channels(mut self, channels: u16) -> Self
```

チャンネル数を設定して返します。

### with_extensible

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_extensible)

```rust
pub const fn with_extensible(mut self, extensible: bool) -> Self
```

`WAVEFORMATEXTENSIBLE`（`0xFFFE`）ヘッダ出力の有効／無効を設定して返します。

### with_valid_bits_per_sample

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_valid_bits_per_sample)

```rust
pub const fn with_valid_bits_per_sample(mut self, valid_bits: u16) -> Self
```

`WAVEFORMATEXTENSIBLE` の有効ビット深度を設定して返します。

### with_channel_mask

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_channel_mask)

```rust
pub const fn with_channel_mask(mut self, channel_mask: u32) -> Self
```

`WAVEFORMATEXTENSIBLE` のスピーカー配置ビットマスクを設定して返します。

### with_adpcm_samples_per_block

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_adpcm_samples_per_block)

```rust
pub const fn with_adpcm_samples_per_block(mut self, samples_per_block: u16) -> Self
```

ADPCM 形式の 1 ブロックあたりサンプルフレーム数を設定して返します。

### with_quota

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

検証およびインメモリ出力上限クォータを設定して返します。

### container_mode

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#container_mode)

```rust
pub const fn container_mode(&self) -> WavContainerMode
```

出力コンテナモードを返します。

### encoding

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#encoding)

```rust
pub const fn encoding(&self) -> WaveSampleEncoding
```

サンプル符号化形式を返します。

### sample_rate

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

サンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#channels)

```rust
pub const fn channels(&self) -> u16
```

チャンネル数を返します。

### is_extensible

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#is_extensible)

```rust
pub const fn is_extensible(&self) -> bool
```

`WAVEFORMATEXTENSIBLE` 出力設定を返します。

### valid_bits_per_sample

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#valid_bits_per_sample)

```rust
pub const fn valid_bits_per_sample(&self) -> Option<u16>
```

明示指定された有効ビット深度を返します。

### channel_mask

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#channel_mask)

```rust
pub const fn channel_mask(&self) -> Option<u32>
```

明示指定されたチャンネルマスクを返します。

### adpcm_samples_per_block

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#adpcm_samples_per_block)

```rust
pub const fn adpcm_samples_per_block(&self) -> Option<u16>
```

明示指定された ADPCM ブロックあたりサンプルフレーム数を返します。

### quota

[コード例を見る](../../examples/codec_wav/WavEncodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の [CodecQuota](../codec/CodecQuota.md) を返します。
