[仕様トップ](../index.md) > [mixer](./index.md) > MasterLimiter ｜ [この型のコード例一覧へ](../../examples/mixer/MasterLimiter.md)

# MasterLimiter

ステレオ左右チャンネルの最大ピーク `max(|L|, |R|)` に単一の包絡線と単一の減衰係数を適用する、ステレオリンク方式のピークリミッタです。過大な入力が入っても左右の比率が変化しないため音像定位が崩れません。後段で [`SoftClipMode`](./types/MasterLimiterTypes.md) と [`sanitize_sample_f32`](../core/SampleSanitizer.md) を順に適用します。

* **再エクスポート：** `dotrs_audio::MasterLimiter` / `dotrs_audio::mixer::MasterLimiter`
* **定義元：** `crates/dotrs-audio/src/mixer/dynamics.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug)]
pub struct MasterLimiter { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`

## 関連する補助型

* [`MasterLimiterConfig` / `SoftClipMode`](./types/MasterLimiterTypes.md) — しきい値・天井・時定数・サチュレーション方式
* [`SampleSanitizer`](../core/SampleSanitizer.md) — 最終段サニタイズ

## 公開メソッド

### new

[コード例を見る](../../examples/mixer/MasterLimiter.md#new)

```rust
pub fn new(config: MasterLimiterConfig, sample_rate: u32) -> Self
```

指定設定とサンプルレートからマスターリミッタを構築し、アタック／リリース時定数係数を計算します。`sample_rate` が `0` の場合は内部で `1` へクランプされます。

### config

[コード例を見る](../../examples/mixer/MasterLimiter.md#config)

```rust
pub const fn config(&self) -> MasterLimiterConfig
```

現在適用中の [`MasterLimiterConfig`](./types/MasterLimiterTypes.md) を返します。

### set_config

[コード例を見る](../../examples/mixer/MasterLimiter.md#set_config)

```rust
pub fn set_config(&mut self, config: MasterLimiterConfig)
```

設定を置き換え、アタック／リリース時定数係数を再計算します。

### set_enabled

[コード例を見る](../../examples/mixer/MasterLimiter.md#set_enabled)

```rust
pub fn set_enabled(&mut self, enabled: bool)
```

リミッタの有効／無効を切り替えます。`false` に設定した場合は内部包絡線と減衰係数を `reset()` します。

### is_enabled

[コード例を見る](../../examples/mixer/MasterLimiter.md#is_enabled)

```rust
pub const fn is_enabled(&self) -> bool
```

リミッタが有効かどうかを返します。

### reset

[コード例を見る](../../examples/mixer/MasterLimiter.md#reset)

```rust
pub fn reset(&mut self)
```

内部包絡線を `0.0`、減衰係数を `1.0` へ初期化します。

### current_gain_reduction

[コード例を見る](../../examples/mixer/MasterLimiter.md#current_gain_reduction)

```rust
pub const fn current_gain_reduction(&self) -> f32
```

直近フレームで適用されたステレオリンク減衰係数（`(0.0, 1.0]`、減衰なし・無効時は `1.0`）を返します。

### process_frame

[コード例を見る](../../examples/mixer/MasterLimiter.md#process_frame)

```rust
pub fn process_frame(
    &mut self,
    left: f32,
    right: f32,
    soft_clip_mode: SoftClipMode,
) -> (f32, f32)
```

ステレオ 1 フレームに対して、非有限値のゼロ置換 → ステレオリンク包絡線ピークリミッタ → ソフトクリッパ → `sanitize_sample_f32` を順に適用して返します。しきい値超過分は滑らかに圧縮しつつ `ceiling` 超過を確実に抑制します。
