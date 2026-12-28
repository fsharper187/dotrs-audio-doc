[仕様トップ](../index.md) > [core](./index.md) > PcmFormat ｜ [この型のコード例一覧へ](../../examples/core/PcmFormat.md)

# PcmFormat

検証済みのサンプルレート・チャンネル数・サンプル形式を保持する不変の値型 `PcmFormat` と、`i16` / `f32` 間の決定論的サンプル変換関数を提供します。

- **定義元：** `dotrs-audio-core::format::{PcmFormat, sample_i16_to_f32, sample_f32_to_i16}`
- **再エクスポート：** `dotrs_audio::{PcmFormat, sample_i16_to_f32, sample_f32_to_i16}`
- **Feature 条件：** 常時有効（`no_std`・ヒープ確保不要）
- **関連補助型：** [SampleFormat](./types/SampleFormat.md) / [AudioError](./types/AudioError.md)

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct PcmFormat { /* 内部フィールド非公開 */ }
```

- **内部フィールド（非公開）：** `sample_rate: u32`, `channels: u16`, `sample_format: SampleFormat`
- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

---

## 公開メソッド・関連関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, AudioError>` | 既定の `AudioQuota::new()` で検証して構築（`const fn`） | [例](../../examples/core/PcmFormat.md#create) |
| `create_with_quota` | `Result<Self, AudioError>` | 指定クォータで検証して構築（`const fn`） | [例](../../examples/core/PcmFormat.md#create_with_quota) |
| `stereo_48k_f32` | `Self` | 48,000 Hz / 2ch / `F32` プリセット（`const fn`） | [例](../../examples/core/PcmFormat.md#stereo_48k_f32) |
| `stereo_44k1_f32` | `Self` | 44,100 Hz / 2ch / `F32` プリセット（`const fn`） | [例](../../examples/core/PcmFormat.md#stereo_44k1_f32) |
| `mono_44k1_f32` | `Self` | 44,100 Hz / 1ch / `F32` プリセット（`const fn`） | [例](../../examples/core/PcmFormat.md#mono_44k1_f32) |
| `stereo_48k_i16` | `Self` | 48,000 Hz / 2ch / `I16` プリセット（`const fn`） | [例](../../examples/core/PcmFormat.md#stereo_48k_i16) |
| `sample_rate` | `u32` | サンプルレート（Hz）を取得（`const fn`） | [例](../../examples/core/PcmFormat.md#sample_rate) |
| `channels` | `u16` | チャンネル数を取得（`const fn`） | [例](../../examples/core/PcmFormat.md#channels) |
| `sample_format` | `SampleFormat` | サンプル形式を取得（`const fn`） | [例](../../examples/core/PcmFormat.md#sample_format) |
| `bytes_per_frame` | `Result<usize, AudioError>` | 1 フレームあたりのバイト数を算出（`const fn`） | [例](../../examples/core/PcmFormat.md#bytes_per_frame) |

## 自由関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `sample_i16_to_f32` | `f32` | `i16` サンプルを `[-1.0, 1.0]` の `f32` へ決定論変換（`const fn`） | [例](../../examples/core/PcmFormat.md#sample_i16_to_f32) |
| `sample_f32_to_i16` | `i16` | 安全弁 3 適用後に決定論丸め・飽和で `i16` へ変換（`const fn`） | [例](../../examples/core/PcmFormat.md#sample_f32_to_i16) |

---

## メソッド詳細

### create

[コード例を見る](../../examples/core/PcmFormat.md#create)

```rust
pub const fn create(
    sample_rate: u32,
    channels: u16,
    sample_format: SampleFormat,
) -> Result<Self, AudioError>
```

既定の `AudioQuota::new()` を用いてサンプルレートとチャンネル数を検証し、`PcmFormat` を構築します。内部的には `create_with_quota` へ委譲します。

- **検証エラー：**
  - `sample_rate == 0`：`AudioErrorKind::InvalidSampleRate`
  - `sample_rate > quota.max_sample_rate()`：`AudioErrorKind::QuotaExceeded`
  - `channels == 0`：`AudioErrorKind::InvalidChannelCount`
  - `channels > quota.max_channels()`：`AudioErrorKind::QuotaExceeded`

### create_with_quota

[コード例を見る](../../examples/core/PcmFormat.md#create_with_quota)

```rust
pub const fn create_with_quota(
    sample_rate: u32,
    channels: u16,
    sample_format: SampleFormat,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

指定された [`AudioQuota`](./AudioQuota.md) を用いて `quota.validate_sample_rate(sample_rate)`、`quota.validate_channels(channels)` の順に検証し、`PcmFormat` を構築します。失敗時は対応する `AudioError` を返します。

### stereo_48k_f32

[コード例を見る](../../examples/core/PcmFormat.md#stereo_48k_f32)

```rust
pub const fn stereo_48k_f32() -> Self
```

`48_000` Hz / `2` チャンネル / `SampleFormat::F32` のプリセット値を返します。

### stereo_44k1_f32

[コード例を見る](../../examples/core/PcmFormat.md#stereo_44k1_f32)

```rust
pub const fn stereo_44k1_f32() -> Self
```

`44_100` Hz / `2` チャンネル / `SampleFormat::F32` のプリセット値を返します。

### mono_44k1_f32

[コード例を見る](../../examples/core/PcmFormat.md#mono_44k1_f32)

```rust
pub const fn mono_44k1_f32() -> Self
```

`44_100` Hz / `1` チャンネル / `SampleFormat::F32` のプリセット値を返します。

### stereo_48k_i16

[コード例を見る](../../examples/core/PcmFormat.md#stereo_48k_i16)

```rust
pub const fn stereo_48k_i16() -> Self
```

`48_000` Hz / `2` チャンネル / `SampleFormat::I16` のプリセット値を返します。

### sample_rate

[コード例を見る](../../examples/core/PcmFormat.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

保持しているサンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/core/PcmFormat.md#channels)

```rust
pub const fn channels(&self) -> u16
```

保持しているチャンネル数を返します。

### sample_format

[コード例を見る](../../examples/core/PcmFormat.md#sample_format)

```rust
pub const fn sample_format(&self) -> SampleFormat
```

保持しているサンプル形式（`SampleFormat`）を返します。

### bytes_per_frame

[コード例を見る](../../examples/core/PcmFormat.md#bytes_per_frame)

```rust
pub const fn bytes_per_frame(&self) -> Result<usize, AudioError>
```

`(self.channels as usize).checked_mul(self.sample_format.bytes_per_sample())` を計算して 1 フレームあたりのバイト数を返します。

- **エラー：** 乗算が桁あふれした場合は `AudioErrorKind::ArithmeticOverflow` を返します。

---

## 自由関数詳細

### sample_i16_to_f32

[コード例を見る](../../examples/core/PcmFormat.md#sample_i16_to_f32)

```rust
pub const fn sample_i16_to_f32(sample: i16) -> f32
```

符号付き 16-bit 整数サンプルを `[-1.0, 1.0]` の `f32` へ決定論的に変換します。

- `sample == 0` の場合は `f32::from_bits(0)`（`+0.0`）を返します。
- それ以外は `(sample as f32) * (1.0f32 / 32768.0f32)` を返します。`i16::MIN`（`-32768`）は `-1.0` に対応します。

### sample_f32_to_i16

[コード例を見る](../../examples/core/PcmFormat.md#sample_f32_to_i16)

```rust
pub const fn sample_f32_to_i16(sample: f32) -> i16
```

`sample` に安全弁 3（[`sanitize_sample_f32`](./SampleSanitizer.md#sanitize_sample_f32)）を適用したうえで、決定論的に `i16` へ量子化・変換します。

- サニタイズ後が `>= 1.0` の場合は `i16::MAX`（`32767`）、`<= -1.0` の場合は `i16::MIN`（`-32768`）を返します。
- それ以外は `dotrs::System::MathF::round(clean * 32768.0f32)` を計算し、`>= 32767.0f32` で `i16::MAX`、`<= -32768.0f32` で `i16::MIN`、それ以外を `i16` へ変換して返します。

---

## 関連項目

- [SampleFormat](./types/SampleFormat.md)
- [AudioQuota](./AudioQuota.md)
- [SampleSanitizer](./SampleSanitizer.md)
- [AudioOutputStream](../output/AudioOutputStream.md)
- [AudioCaptureStream](../capture/AudioCaptureStream.md)
