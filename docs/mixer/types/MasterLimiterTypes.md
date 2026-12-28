[仕様トップ](../../index.md) > [mixer](../index.md) > MasterLimiterTypes ｜ [この型のコード例一覧へ](../../../examples/mixer/types/MasterLimiterTypes.md)

# MasterLimiterTypes

[`MasterLimiter`](../MasterLimiter.md) の設定を保持する `MasterLimiterConfig` 構造体と、後段サチュレーション方式を選択する `SoftClipMode` 列挙型をまとめたリファレンスです。

* **再エクスポート：** `dotrs_audio::MasterLimiterConfig` / `dotrs_audio::SoftClipMode`（および `dotrs_audio::mixer::*`）
* **定義元：** `crates/dotrs-audio/src/mixer/dynamics.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

### `SoftClipMode`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum SoftClipMode {
    Bypass,
    #[default]
    PolynomialCubic,
    Tanh,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`
* **既定値：** `SoftClipMode::PolynomialCubic`

| バリアント | 処理内容 |
| :--- | :--- |
| `Bypass` | ソフトクリッパをバイパスし、リミッタ出力をそのままサニタイズ段へ渡す |
| `PolynomialCubic` | `u = \|peak\| / ceiling` に対し `\|u\| < 1.5` で `c * (u - (4/27) * u^3)`、`u >= 1.5` で `c` となる `C^1` 連続 3 次多項式サチュレーション（既定） |
| `Tanh` | `dotrs::System::MathF::tanh` を用いた 3 環境 0 ULP 決定論サチュレーション |

### `MasterLimiterConfig`

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct MasterLimiterConfig { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`
* **トレイト実装：** `Default`（`MasterLimiterConfig::new()` を返します）
* **既定値：** `enabled = true`, `threshold = 0.85`, `ceiling = 0.98`, `attack_secs = 0.0005`, `release_secs = 0.080`

## `MasterLimiterConfig` メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定設定を構築（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#new) |
| `with_enabled` | `Self` | 有効／無効を設定（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#with_enabled) |
| `with_threshold` | `Self` | 作動しきい値を `[0.10, 1.0]` クランプ設定（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#with_threshold) |
| `with_ceiling` | `Self` | 出力天井を `[threshold, 1.0]` クランプ設定（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#with_ceiling) |
| `with_attack_secs` | `Self` | アタック時定数（秒、`>= 0.0`）を設定（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#with_attack_secs) |
| `with_release_secs` | `Self` | リリース時定数（秒、`>= 0.0`）を設定（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#with_release_secs) |
| `is_enabled` | `bool` | 有効状態を取得（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#is_enabled) |
| `threshold` | `f32` | 作動しきい値を取得（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#threshold) |
| `ceiling` | `f32` | 出力天井レベルを取得（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#ceiling) |
| `attack_secs` | `f32` | アタック時定数（秒）を取得（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#attack_secs) |
| `release_secs` | `f32` | リリース時定数（秒）を取得（`const fn`） | [例](../../../examples/mixer/types/MasterLimiterTypes.md#release_secs) |

## メソッド詳細

### new

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#new)

```rust
pub const fn new() -> Self
```

既定値（`enabled = true`, `threshold = 0.85`, `ceiling = 0.98`, `attack_secs = 0.0005`, `release_secs = 0.080`）の設定を構築します。

### with_enabled

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#with_enabled)

```rust
pub const fn with_enabled(mut self, enabled: bool) -> Self
```

ピークリミッタの有効／無効を設定します。

### with_threshold

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#with_threshold)

```rust
pub const fn with_threshold(mut self, threshold: f32) -> Self
```

圧縮開始しきい値を設定します。非有限値または `0.10` 未満は `0.10`、`1.0` 超過は `1.0` へクランプされます。設定後に `ceiling < threshold` となる場合は `ceiling` が自動的に `threshold` へ引き上げられます。

### with_ceiling

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#with_ceiling)

```rust
pub const fn with_ceiling(mut self, ceiling: f32) -> Self
```

最大出力天井レベルを設定します。非有限値または `threshold` 未満は `threshold`、`1.0` 超過は `1.0` へクランプされます。

### with_attack_secs

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#with_attack_secs)

```rust
pub const fn with_attack_secs(mut self, secs: f32) -> Self
```

アタック時定数（秒）を設定します。非有限値または `0.0` 以下は `+0.0`（即時追従）になります。

### with_release_secs

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#with_release_secs)

```rust
pub const fn with_release_secs(mut self, secs: f32) -> Self
```

リリース時定数（秒）を設定します。非有限値または `0.0` 以下は `+0.0`（即時復帰）になります。

### is_enabled

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#is_enabled)

```rust
pub const fn is_enabled(&self) -> bool
```

リミッタが有効であれば `true` を返します。

### threshold

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#threshold)

```rust
pub const fn threshold(&self) -> f32
```

クランプ済みの作動しきい値を返します。

### ceiling

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#ceiling)

```rust
pub const fn ceiling(&self) -> f32
```

クランプ済みの出力天井レベルを返します。

### attack_secs

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#attack_secs)

```rust
pub const fn attack_secs(&self) -> f32
```

アタック時定数（秒）を返します。

### release_secs

[コード例を見る](../../../examples/mixer/types/MasterLimiterTypes.md#release_secs)

```rust
pub const fn release_secs(&self) -> f32
```

リリース時定数（秒）を返します。

## 関連型・リンク

* [`MasterLimiter`](../MasterLimiter.md) — この設定を消費するステレオリンク・ピークリミッタ
* [`AudioMixerOptions`](../AudioMixerOptions.md) — `with_limiter` / `with_soft_clip_mode`
* [`AudioMixer`](../AudioMixer.md) — `soft_clip_mode` / `set_soft_clip_mode`
