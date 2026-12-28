[仕様トップ](../../index.md) > [mixer](../index.md) > PanLaw ｜ [この型のコード例一覧へ](../../../examples/mixer/types/PanLaw.md)

# PanLaw

ステレオ定位の計算方式を表す `PanLaw` 列挙型と、モノラル音源向けの左右ゲイン算出関数 `stereo_pan_gains` を提供します。Windows・glibc・musl の 3 環境で 0 ULP 一致する決定論演算を使用します。

* **再エクスポート：** `dotrs_audio::PanLaw` / `dotrs_audio::stereo_pan_gains`（および `dotrs_audio::mixer::*`）
* **定義元：** `crates/dotrs-audio/src/mixer/bus.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum PanLaw {
    #[default]
    ConstantPower,
    Linear,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`
* **既定値：** `PanLaw::ConstantPower`

## バリアント一覧

| バリアント | 左端 (`pan = -1.0`) | 中央 (`pan = 0.0`) | 右端 (`pan = +1.0`) | 特徴 |
| :--- | :---: | :---: | :---: | :--- |
| `ConstantPower` | `(1.0, 0.0)` | `(FRAC_1_SQRT_2, FRAC_1_SQRT_2)` | `(0.0, 1.0)` | `L^2 + R^2` がおよそ `1.0` を保ち、パン移動時の音量変化が自然（既定） |
| `Linear` | `(1.0, 0.0)` | `(0.5, 0.5)` | `(0.0, 1.0)` | `L + R = 1.0` を保つ線形パン。計算が単純で振幅和を一定に保ちたい用途向け |

## 公開関数

### stereo_pan_gains

[コード例を見る](../../../examples/mixer/types/PanLaw.md#stereo_pan_gains)

```rust
pub fn stereo_pan_gains(pan: f32, law: PanLaw) -> (f32, f32)
```

モノラル音源をステレオ L/R チャンネルへ定位するための `(left_gain, right_gain)` を算出します。

* **引数：**
  * `pan: f32` — 定位位置（`-1.0` が左端、`0.0` が中央、`+1.0` が右端）
  * `law: PanLaw` — 使用するパン則
* **戻り値：** `[0.0, 1.0]` にクランプされた `(left, right)` ゲインペア
* **境界挙動：**
  * 非有限値（`NaN` / `±inf`）および `-0.0` は `+0.0` に正規化されます。
  * 範囲外の有限値は `[-1.0, 1.0]` へクランプされます。
  * `ConstantPower` では `theta = (p + 1.0) * FRAC_PI_4` に対し `MathF::cos(theta)` と `MathF::sin(theta)` を用います。
  * `Linear` では `0.5 * (1.0 - p)` と `0.5 * (1.0 + p)` を算出します。

## 関連型・リンク

* [`AudioMixerOptions`](../AudioMixerOptions.md) — `with_pan_law` によるミキサー全体のパン則選択
* [`BusConfig`](./BusConfig.md) — バス単位のパン設定
* [`VoicePlayParams`](./VoicePlayParams.md) — ボイス単位のパン設定
