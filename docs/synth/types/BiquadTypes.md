[仕様トップ](../../index.md) > [synth](../index.md) > BiquadTypes ｜ [この型のコード例一覧へ](../../../examples/synth/types/BiquadTypes.md)

# BiquadTypes

[`BiquadFilter`](../BiquadFilter.md) のモード `BiquadMode` および設定構造体 `BiquadConfig` を収録します。

* **収録シンボル：** `BiquadConfig`, `BiquadMode`
* **再公開パス：** `dotrs_audio::{BiquadConfig, BiquadMode}` / `dotrs_audio::synth::{BiquadConfig, BiquadMode}` / `dotrs_audio_synth::{BiquadConfig, BiquadMode}`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## BiquadMode

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum BiquadMode {
    #[default]
    Bypass,
    LowPass,
    HighPass,
    BandPass,
}
```

## BiquadConfig

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct BiquadConfig { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`BiquadConfig::new()`）
* **既定値：** `BiquadMode::Bypass` / `cutoff_hz = 1_000.0` Hz / `q = 0.70710677`。

### new

```rust
pub const fn new() -> Self
```

既定値（`Bypass`）で構築します。

### low_pass

```rust
pub fn low_pass(cutoff_hz: f32, q: f32) -> Self
```

ローパスフィルタ設定を構築します。

### high_pass

```rust
pub fn high_pass(cutoff_hz: f32, q: f32) -> Self
```

ハイパスフィルタ設定を構築します。

### band_pass

```rust
pub fn band_pass(cutoff_hz: f32, q: f32) -> Self
```

バンドパスフィルタ設定を構築します。

### with_mode

```rust
pub const fn with_mode(mut self, mode: BiquadMode) -> Self
```

フィルタモードを設定します。

### with_cutoff_hz

```rust
pub fn with_cutoff_hz(mut self, cutoff_hz: f32) -> Self
```

カットオフ周波数を設定します（最小 `10.0` Hz、非有限値は `1_000.0` Hz）。

### with_q

```rust
pub const fn with_q(mut self, q: f32) -> Self
```

Q 値を `[0.05, 20.0]` にクランプして設定します。

### mode

```rust
pub const fn mode(&self) -> BiquadMode
```

フィルタモードを返します。

### cutoff_hz

```rust
pub const fn cutoff_hz(&self) -> f32
```

カットオフ周波数（Hz）を返します。

### q

```rust
pub const fn q(&self) -> f32
```

Q 値を返します。

## 関連項目

* [`BiquadFilter`](../BiquadFilter.md) / [`SynthPatch`](../SynthPatch.md)
