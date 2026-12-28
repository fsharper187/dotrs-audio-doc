[仕様トップ](../../index.md) > [mixer](../index.md) > BusConfig ｜ [この型のコード例一覧へ](../../../examples/mixer/types/BusConfig.md)

# BusConfig

ミキサーの各バス（[`MixerBus`](./MixerBus.md)）に設定されるゲイン・ステレオパン・ミュート状態・共通ピッチ倍率を保持する不変値型です。[`AudioMixer::bus_config`](../AudioMixer.md#bus_config) が返すスナップショットとして利用されます。

* **再エクスポート：** `dotrs_audio::BusConfig` / `dotrs_audio::mixer::BusConfig`
* **定義元：** `crates/dotrs-audio/src/mixer/bus.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct BusConfig { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`
* **トレイト実装：** `Default`（`BusConfig::new()` を返します）
* **既定値：** `gain = 1.0`, `pan = 0.0`, `muted = false`, `pitch_scale = 1.0`

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定設定の `BusConfig` を構築（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#new) |
| `with_gain` | `Self` | バスゲインを `[0.0, 2.0]` へクランプして設定（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#with_gain) |
| `with_pan` | `Self` | バスパンを `[-1.0, 1.0]` へクランプして設定 | [例](../../../examples/mixer/types/BusConfig.md#with_pan) |
| `with_muted` | `Self` | ミュート状態を設定（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#with_muted) |
| `with_pitch_scale` | `Self` | 共通ピッチ倍率を `[0.125, 4.0]` へクランプして設定（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#with_pitch_scale) |
| `gain` | `f32` | 現在のバスゲインを取得（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#gain) |
| `pan` | `f32` | 現在のバスパンを取得（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#pan) |
| `is_muted` | `bool` | ミュート中か判定（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#is_muted) |
| `muted` | `bool` | ミュート状態を取得（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#muted) |
| `pitch_scale` | `f32` | 現在の共通ピッチ倍率を取得（`const fn`） | [例](../../../examples/mixer/types/BusConfig.md#pitch_scale) |

## メソッド詳細

### new

[コード例を見る](../../../examples/mixer/types/BusConfig.md#new)

```rust
pub const fn new() -> Self
```

既定値（`gain = 1.0`, `pan = +0.0`, `muted = false`, `pitch_scale = 1.0`）の `BusConfig` を構築します。

### with_gain

[コード例を見る](../../../examples/mixer/types/BusConfig.md#with_gain)

```rust
pub const fn with_gain(mut self, gain: f32) -> Self
```

バスゲインを設定します。非有限値または `0.0` 以下の値は `+0.0` に、`2.0` を超える値は `2.0` にクランプされます。

### with_pan

[コード例を見る](../../../examples/mixer/types/BusConfig.md#with_pan)

```rust
pub fn with_pan(mut self, pan: f32) -> Self
```

ステレオパンを設定します。非有限値および `-0.0` は `+0.0` に正規化され、`[-1.0, 1.0]` の範囲へクランプされます。`dotrs::System::MathF::clamp` を用いるため `const fn` ではありません。

### with_muted

[コード例を見る](../../../examples/mixer/types/BusConfig.md#with_muted)

```rust
pub const fn with_muted(mut self, muted: bool) -> Self
```

バスのミュート状態を設定します。ミキサーへ適用された場合は [`AudioMixerOptions::with_parameter_smoothing_frames`](../AudioMixerOptions.md#with_parameter_smoothing_frames) で指定したフレーム数で滑らかに遷移します。

### with_pitch_scale

[コード例を見る](../../../examples/mixer/types/BusConfig.md#with_pitch_scale)

```rust
pub const fn with_pitch_scale(mut self, pitch_scale: f32) -> Self
```

バス上のボイスに共通適用されるピッチ倍率を設定します。非有限値または `0.0` 以下の値は `1.0` へフォールバックし、それ以外は `[0.125, 4.0]` の範囲へクランプされます。

### gain

[コード例を見る](../../../examples/mixer/types/BusConfig.md#gain)

```rust
pub const fn gain(&self) -> f32
```

クランプ済みのバスゲイン（`[0.0, 2.0]`）を返します。

### pan

[コード例を見る](../../../examples/mixer/types/BusConfig.md#pan)

```rust
pub const fn pan(&self) -> f32
```

正規化・クランプ済みのバスパン（`[-1.0, 1.0]`）を返します。

### is_muted

[コード例を見る](../../../examples/mixer/types/BusConfig.md#is_muted)

```rust
pub const fn is_muted(&self) -> bool
```

ミュートが有効なら `true`、無効なら `false` を返します。

### muted

[コード例を見る](../../../examples/mixer/types/BusConfig.md#muted)

```rust
pub const fn muted(&self) -> bool
```

ミュート状態を返します。`is_muted()` と同じ値を返します。

### pitch_scale

[コード例を見る](../../../examples/mixer/types/BusConfig.md#pitch_scale)

```rust
pub const fn pitch_scale(&self) -> f32
```

クランプ済みのバス共通ピッチ倍率（`[0.125, 4.0]`）を返します。

## 関連型・リンク

* [`MixerBus`](./MixerBus.md) — 4 バス識別子
* [`AudioMixer`](../AudioMixer.md) — `bus_config` によるスナップショット取得
* [`PanLaw`](./PanLaw.md) — パン値を左右ゲインへ変換するパン則
