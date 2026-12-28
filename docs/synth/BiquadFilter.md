[仕様トップ](../index.md) > [synth](./index.md) > BiquadFilter ｜ [この型のコード例一覧へ](../../examples/synth/BiquadFilter.md)

# BiquadFilter

RBJ Audio EQ Cookbook 準拠の Direct Form II Transposed 双二次フィルタです。

* **再公開パス：** `dotrs_audio::BiquadFilter` / `dotrs_audio::synth::BiquadFilter` / `dotrs_audio_synth::BiquadFilter`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・内部仕様

```rust
#[derive(Clone, Copy, Debug)]
pub struct BiquadFilter { /* 内部フィールド非公開 */ }
```

* 内部最小サンプルレート `25` Hz、カットオフクランプ `[10.0, 0.495 * sample_rate]` Hz、Q 値クランプ `[0.05, 20.0]`（非有限値・非正値は Butterworth `0.70710677`）。
* 非有限値・サブノーマル（`abs < 1.0e-20`）を `+0.0` に正規化して発散を防止します。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 設定とサンプルレートから構築 | [例](../../examples/synth/BiquadFilter.md#new) |
| `config` | `BiquadConfig` | 現在のフィルタ設定を取得 | [例](../../examples/synth/BiquadFilter.md#config) |
| `sample_rate` | `u32` | サンプルレート（Hz）を取得 | [例](../../examples/synth/BiquadFilter.md#sample_rate) |
| `set_config` | `()` | フィルタ設定を更新して係数を再計算 | [例](../../examples/synth/BiquadFilter.md#set_config) |
| `set_sample_rate` | `()` | サンプルレートを変更して係数を再計算 | [例](../../examples/synth/BiquadFilter.md#set_sample_rate) |
| `set_cutoff_hz` | `()` | カットオフ周波数を変更 | [例](../../examples/synth/BiquadFilter.md#set_cutoff_hz) |
| `set_q` | `()` | Q 値（レゾナンス）を変更 | [例](../../examples/synth/BiquadFilter.md#set_q) |
| `set_mode` | `()` | フィルタモードを変更 | [例](../../examples/synth/BiquadFilter.md#set_mode) |
| `reset_state` | `()` | 遅延状態（`z1`, `z2`）を `+0.0` に初期化 | [例](../../examples/synth/BiquadFilter.md#reset_state) |
| `process_sample` | `f32` | 1 サンプルを処理 | [例](../../examples/synth/BiquadFilter.md#process_sample) |
| `process_buffer` | `()` | スライスをインプレース処理 | [例](../../examples/synth/BiquadFilter.md#process_buffer) |

## メソッド詳細

### new

```rust
pub fn new(config: BiquadConfig, sample_rate: u32) -> Self
```

[`BiquadConfig`](./types/BiquadTypes.md) とサンプルレートからフィルタを構築します。

### config

```rust
pub const fn config(&self) -> BiquadConfig
```

現在設定されている [`BiquadConfig`](./types/BiquadTypes.md) を返します。

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

現在のサンプルレート（Hz）を返します。

### set_config

```rust
pub fn set_config(&mut self, config: BiquadConfig)
```

[`BiquadConfig`](./types/BiquadTypes.md) を更新してフィルタ係数を再計算します。

### set_sample_rate

```rust
pub fn set_sample_rate(&mut self, sample_rate: u32)
```

サンプルレートを変更して係数を再計算します。

### set_cutoff_hz

```rust
pub fn set_cutoff_hz(&mut self, cutoff_hz: f32)
```

カットオフ周波数を `[10.0, 0.495 * sample_rate]` Hz にクランプして更新します。

### set_q

```rust
pub fn set_q(&mut self, q: f32)
```

Q 値を `[0.05, 20.0]` にクランプして更新します。

### set_mode

```rust
pub fn set_mode(&mut self, mode: BiquadMode)
```

フィルタモード（[`BiquadMode`](./types/BiquadTypes.md)）を更新します。

### reset_state

```rust
pub fn reset_state(&mut self)
```

内部遅延状態 `z1`, `z2` を厳密な `+0.0` に初期化します。

### process_sample

```rust
pub fn process_sample(&mut self, input: f32) -> f32
```

入力 1 サンプルに対してフィルタ処理を実行し、サニタイズ済みの出力サンプルを返します。

### process_buffer

```rust
pub fn process_buffer(&mut self, samples: &mut [f32])
```

バッファ `samples` に対してインプレースでフィルタ処理を実行します。

## 関連項目

* [`BiquadConfig`・`BiquadMode`](./types/BiquadTypes.md) / [`SynthVoice`](./SynthVoice.md)
