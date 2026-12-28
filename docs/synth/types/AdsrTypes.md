[仕様トップ](../../index.md) > [synth](../index.md) > AdsrTypes ｜ [この型のコード例一覧へ](../../../examples/synth/types/AdsrTypes.md)

# AdsrTypes

[`AdsrEnvelope`](../AdsrEnvelope.md) のステージ `AdsrStage`、補間カーブ `EnvelopeCurve`、リトリガ挙動 `RetriggerMode`、および設定構造体 `AdsrConfig` を収録します。

* **収録シンボル：** `AdsrConfig`, `AdsrStage`, `EnvelopeCurve`, `RetriggerMode`
* **再公開パス：** `dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio_synth::<Sym>`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## AdsrStage

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum AdsrStage {
    #[default]
    Idle,
    Attack,
    Decay,
    Sustain,
    Release,
}
```

## EnvelopeCurve

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum EnvelopeCurve {
    #[default]
    Linear,
    Exponential,
}
```

`Exponential` は決定論 2 次多項式擬似指数カーブを使用します。

## RetriggerMode

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum RetriggerMode {
    #[default]
    FromCurrentLevel,
    ResetToZero,
}
```

## AdsrConfig

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct AdsrConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`AdsrConfig::new()`）
* **既定値：** Attack `0.005` s / Decay `0.080` s / Sustain `0.70` / Release `0.120` s / Hold `None` / `EnvelopeCurve::Linear` / `RetriggerMode::FromCurrentLevel`。

### new

```rust
pub const fn new() -> Self
```

既定値で `AdsrConfig` を構築します。

### with_attack_secs

```rust
pub const fn with_attack_secs(mut self, secs: f32) -> Self
```

Attack 時間（秒）を設定します。

### with_decay_secs

```rust
pub const fn with_decay_secs(mut self, secs: f32) -> Self
```

Decay 時間（秒）を設定します。

### with_sustain_level

```rust
pub const fn with_sustain_level(mut self, level: f32) -> Self
```

Sustain レベルを `[0.0, 1.0]` にクランプして設定します。

### with_release_secs

```rust
pub const fn with_release_secs(mut self, secs: f32) -> Self
```

Release 時間（秒）を設定します。

### with_sustain_hold_secs

```rust
pub const fn with_sustain_hold_secs(mut self, hold: Option<f32>) -> Self
```

Sustain 保持時間（秒）を設定します。`Some(0.0)` の場合は Decay 終了直後に自動で Release へ遷移します。

### with_curve

```rust
pub const fn with_curve(mut self, curve: EnvelopeCurve) -> Self
```

補間カーブ（`EnvelopeCurve`）を設定します。

### with_retrigger_mode

```rust
pub const fn with_retrigger_mode(mut self, mode: RetriggerMode) -> Self
```

発音中リトリガモード（`RetriggerMode`）を設定します。

### attack_secs

```rust
pub const fn attack_secs(&self) -> f32
```

Attack 時間（秒）を返します。

### decay_secs

```rust
pub const fn decay_secs(&self) -> f32
```

Decay 時間（秒）を返します。

### sustain_level

```rust
pub const fn sustain_level(&self) -> f32
```

Sustain レベルを返します。

### release_secs

```rust
pub const fn release_secs(&self) -> f32
```

Release 時間（秒）を返します。

### sustain_hold_secs

```rust
pub const fn sustain_hold_secs(&self) -> Option<f32>
```

Sustain 保持時間（秒）を返します。

### curve

```rust
pub const fn curve(&self) -> EnvelopeCurve
```

補間カーブを返します。

### retrigger_mode

```rust
pub const fn retrigger_mode(&self) -> RetriggerMode
```

リトリガモードを返します。

## 関連項目

* [`AdsrEnvelope`](../AdsrEnvelope.md) / [`SynthPatch`](../SynthPatch.md)
