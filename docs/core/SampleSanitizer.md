[仕様トップ](../index.md) > [core](./index.md) > SampleSanitizer ｜ [この型のコード例一覧へ](../../examples/core/SampleSanitizer.md)

# SampleSanitizer

安全弁 3 を提供する `f32` サンプル正規化・クランプ自由関数群です。異常浮動小数点値（`NaN`、`+Inf`、`-Inf`、`-0.0`）を排除し、出力範囲を `[-1.0, 1.0]` に制限します。

- **定義元：** `dotrs-audio-core::safety::{sanitize_sample_f32, sanitize_samples_f32}`
- **再エクスポート：** `dotrs_audio::{sanitize_sample_f32, sanitize_samples_f32}`
- **Feature 条件：** 常時有効（`no_std`・ヒープ確保不要）

---

## 自由関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `sanitize_sample_f32` | `f32` | 単一サンプルの正規化・クランプ（`const fn`） | [例](../../examples/core/SampleSanitizer.md#sanitize_sample_f32) |
| `sanitize_samples_f32` | `()` | スライス内の全サンプルをインプレース正規化 | [例](../../examples/core/SampleSanitizer.md#sanitize_samples_f32) |

---

## 自由関数詳細

### sanitize_sample_f32

[コード例を見る](../../examples/core/SampleSanitizer.md#sanitize_sample_f32)

```rust
pub const fn sanitize_sample_f32(sample: f32) -> f32
```

単一の `f32` サンプルに対して以下の決定論的サニタイズを実行します。

| 入力条件 | 戻り値 |
| :--- | :--- |
| `NaN` / `+Inf` / `-Inf`（`!sample.is_finite()`） | `f32::from_bits(0)`（`+0.0`） |
| `+0.0` または `-0.0`（`sample == 0.0`） | `f32::from_bits(0)`（`+0.0`） |
| `sample > 1.0` | `1.0` |
| `sample < -1.0` | `-1.0` |
| `-1.0 <= sample <= 1.0`（非ゼロ有限値） | 入力値をそのまま返却 |

`dotrs-audio` の [`sample_f32_to_i16`](./PcmFormat.md#sample_f32_to_i16)、[`encode_wav_f32`](./CoreWavExport.md#encode_wav_f32)、[`DeclickAttenuator`](./DeclickAttenuator.md) などの各処理から内部的に利用されます。

### sanitize_samples_f32

[コード例を見る](../../examples/core/SampleSanitizer.md#sanitize_samples_f32)

```rust
pub fn sanitize_samples_f32(samples: &mut [f32])
```

スライス `samples` 内のすべての要素へ [`sanitize_sample_f32`](#sanitize_sample_f32) をインプレース適用します。空スライスを渡した場合は何もしません。

---

## 関連項目

- [PcmFormat](./PcmFormat.md)
- [PcmRingBuffer](./PcmRingBuffer.md)
- [DeclickAttenuator](./DeclickAttenuator.md)
- [AudioOutputStream](../output/AudioOutputStream.md)
