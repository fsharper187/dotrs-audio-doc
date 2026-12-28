[仕様トップ](../index.md) > [synth](./index.md) > AdsrEnvelope ｜ [この型のコード例一覧へ](../../examples/synth/AdsrEnvelope.md)

# AdsrEnvelope

サンプルカウント基準で決定論動作する ADSR エンベロープ生成器です。

* **再公開パス：** `dotrs_audio::AdsrEnvelope` / `dotrs_audio::synth::AdsrEnvelope` / `dotrs_audio_synth::AdsrEnvelope`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・内部仕様

```rust
#[derive(Clone, Copy, Debug)]
pub struct AdsrEnvelope { /* 内部フィールド非公開 */ }
```

* `sustain_hold_secs` が `Some(0.0)` の場合は Decay 終了直後に自動で Release へ遷移します（ワンショット SE 向け）。
* 発音中リトリガ時は [`RetriggerMode`](./types/AdsrTypes.md) に従い、現在レベル維持（既定 `FromCurrentLevel`）または `0.0` リセット（`ResetToZero`）を選択します。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 設定とサンプルレートから構築 | [例](../../examples/synth/AdsrEnvelope.md#new) |
| `config` | `AdsrConfig` | 現在の設定を取得 | [例](../../examples/synth/AdsrEnvelope.md#config) |
| `set_config` | `()` | 設定を更新 | [例](../../examples/synth/AdsrEnvelope.md#set_config) |
| `sample_rate` | `u32` | サンプルレート（Hz）を取得 | [例](../../examples/synth/AdsrEnvelope.md#sample_rate) |
| `set_sample_rate` | `()` | サンプルレートを変更 | [例](../../examples/synth/AdsrEnvelope.md#set_sample_rate) |
| `note_on` | `()` | Attack ステージへ遷移して発音開始 | [例](../../examples/synth/AdsrEnvelope.md#note_on) |
| `note_off` | `()` | Release ステージへ遷移 | [例](../../examples/synth/AdsrEnvelope.md#note_off) |
| `reset` | `()` | 即時 `Idle`・レベル `+0.0` へ初期化 | [例](../../examples/synth/AdsrEnvelope.md#reset) |
| `stage` | `AdsrStage` | 現在のステージを取得 | [例](../../examples/synth/AdsrEnvelope.md#stage) |
| `current_level` | `f32` | 現在のレベルを取得 | [例](../../examples/synth/AdsrEnvelope.md#current_level) |
| `is_active` | `bool` | `Idle` 以外か判定 | [例](../../examples/synth/AdsrEnvelope.md#is_active) |
| `next_level` | `f32` | 1 サンプル進めて出力レベルを取得 | [例](../../examples/synth/AdsrEnvelope.md#next_level) |

## メソッド詳細

### new

```rust
pub fn new(config: AdsrConfig, sample_rate: u32) -> Self
```

[`AdsrConfig`](./types/AdsrTypes.md) とサンプルレートを指定して構築します。`sample_rate == 0` 時は内部で `1` 以上に保護されます。

### config

```rust
pub const fn config(&self) -> AdsrConfig
```

現在設定されている [`AdsrConfig`](./types/AdsrTypes.md) を返します。

### set_config

```rust
pub fn set_config(&mut self, config: AdsrConfig)
```

[`AdsrConfig`](./types/AdsrTypes.md) を更新します。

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

### note_on

```rust
pub fn note_on(&mut self)
```

Attack ステージを開始します。発音中のリトリガ挙動は `config.retrigger_mode()` に従います。

### note_off

```rust
pub fn note_off(&mut self)
```

Release ステージへ移行します。

### reset

```rust
pub fn reset(&mut self)
```

状態を即時 `AdsrStage::Idle`、出力レベルを `+0.0` にリセットします。

### stage

```rust
pub const fn stage(&self) -> AdsrStage
```

現在の [`AdsrStage`](./types/AdsrTypes.md) を返します。

### current_level

```rust
pub const fn current_level(&self) -> f32
```

現在の出力レベル（`[0.0, 1.0]`）を返します。

### is_active

```rust
pub const fn is_active(&self) -> bool
```

ステージが `AdsrStage::Idle` 以外であれば `true` を返します。

### next_level

```rust
pub fn next_level(&mut self) -> f32
```

状態を 1 サンプル進め、出力レベル（`[0.0, 1.0]`）を返します。

## 関連項目

* [`AdsrConfig`・`AdsrStage`・`EnvelopeCurve`・`RetriggerMode`](./types/AdsrTypes.md) / [`SynthVoice`](./SynthVoice.md)
