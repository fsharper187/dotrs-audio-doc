[仕様トップ](../index.md) > [synth](./index.md) > Lfo ｜ [この型のコード例一覧へ](../../examples/synth/Lfo.md)

# Lfo

遅延待機時間・フェードイン時間・初期位相を備えた低周波発振器 `Lfo` および半音差から周波数比へ決定論変換する自由関数 `semitones_to_freq_ratio` を収録します。

* **収録シンボル：** `Lfo`, `semitones_to_freq_ratio`
* **再公開パス：** `dotrs_audio::Lfo`, `dotrs_audio::semitones_to_freq_ratio`（`dotrs_audio::synth::` および `dotrs_audio_synth::` 同名）
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 自由関数

### semitones_to_freq_ratio

```rust
pub fn semitones_to_freq_ratio(semitones: f32) -> f32
```

半音オフセットを周波数倍率へ変換します。入力は `[-120.0, 120.0]` 半音へクランプされ、非有限値および `0.0` は `1.0` を返します（3 環境 0 ULP 決定論変換）。

## 構造体定義・内部仕様

```rust
#[derive(Clone, Copy, Debug)]
pub struct Lfo { /* 内部フィールド非公開 */ }
```

遅延待機時間（`delay_secs`）・フェードイン時間（`fade_in_secs`）・初期位相（`[0.0, 1.0)`）に対応し、ビブラート・トレモロ・PWM・フィルタ変調に利用します。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 設定とサンプルレートから構築 | [例](../../examples/synth/Lfo.md#new) |
| `config` | `LfoConfig` | 現在の設定を取得 | [例](../../examples/synth/Lfo.md#config) |
| `set_config` | `()` | 設定を更新 | [例](../../examples/synth/Lfo.md#set_config) |
| `sample_rate` | `u32` | サンプルレート（Hz）を取得 | [例](../../examples/synth/Lfo.md#sample_rate) |
| `set_sample_rate` | `()` | サンプルレートを変更 | [例](../../examples/synth/Lfo.md#set_sample_rate) |
| `trigger` | `()` | 位相・遅延・フェードインカウンタをリセット | [例](../../examples/synth/Lfo.md#trigger) |
| `reset` | `()` | `trigger()` と同等の初期化を実行 | [例](../../examples/synth/Lfo.md#reset) |
| `next_bipolar` | `f32` | バイポーラ出力（`[-1.0, 1.0]`）を 1 サンプル生成 | [例](../../examples/synth/Lfo.md#next_bipolar) |
| `next_unipolar` | `f32` | ユニポーラ出力（`[0.0, 1.0]`）を 1 サンプル生成 | [例](../../examples/synth/Lfo.md#next_unipolar) |

## メソッド詳細

### new

```rust
pub fn new(config: LfoConfig, sample_rate: u32) -> Self
```

[`LfoConfig`](./types/LfoAndPitchEnvTypes.md) とサンプルレートを指定して構築します。

### config

```rust
pub const fn config(&self) -> LfoConfig
```

現在設定されている [`LfoConfig`](./types/LfoAndPitchEnvTypes.md) を返します。

### set_config

```rust
pub fn set_config(&mut self, config: LfoConfig)
```

[`LfoConfig`](./types/LfoAndPitchEnvTypes.md) を更新します。

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

現在のサンプルレート（Hz）を返します。

### set_sample_rate

```rust
pub fn set_sample_rate(&mut self, sample_rate: u32)
```

サンプルレートを変更します。

### trigger

```rust
pub fn trigger(&mut self)
```

位相を `initial_phase` に戻し、遅延待機・フェードインカウンタを先頭へリセットします。

### reset

```rust
pub fn reset(&mut self)
```

`trigger()` と同等の初期化を行います。

### next_bipolar

```rust
pub fn next_bipolar(&mut self) -> f32
```

1 サンプル進め、バイポーラ範囲 `[-1.0, 1.0]` の変調値を返します。

### next_unipolar

```rust
pub fn next_unipolar(&mut self) -> f32
```

1 サンプル進め、ユニポーラ範囲 `[0.0, 1.0]` の変調値を返します。

## 関連項目

* [`LfoConfig`・`LfoWaveform`・`PitchEnvelope`](./types/LfoAndPitchEnvTypes.md) / [`SynthVoice`](./SynthVoice.md)
