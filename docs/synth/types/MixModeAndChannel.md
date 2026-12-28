[仕様トップ](../../index.md) > [synth](../index.md) > MixModeAndChannel ｜ [この型のコード例一覧へ](../../../examples/synth/types/MixModeAndChannel.md)

# MixModeAndChannel

[`ChiptuneSynth`](../ChiptuneSynth.md) のミキシング方式 `MixMode` とチャンネル識別子 `SynthChannel` を収録します。

* **収録シンボル：** `MixMode`, `SynthChannel`
* **再公開パス：** `dotrs_audio::{MixMode, SynthChannel}` / `dotrs_audio::synth::{MixMode, SynthChannel}` / `dotrs_audio_synth::{MixMode, SynthChannel}`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## MixMode

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum MixMode {
    AuthenticNonlinear,
    LinearClean,
}
```

* **トレイト実装：** `Default`（`MixMode::AuthenticNonlinear`）
* `AuthenticNonlinear`：2A03 実機非線形 DAC 近似曲線と 1 次ハイパス DC ブロッカを適用します。
* `LinearClean`：バイポーラ線形加算（ヘッドルーム係数 `0.25`）を行います。

## SynthChannel

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SynthChannel {
    Pulse1,
    Pulse2,
    Triangle,
    Noise,
    Dpcm,
}
```

### 関連定数

```rust
pub const ALL: [Self; 5] = [
    Self::Pulse1,
    Self::Pulse2,
    Self::Triangle,
    Self::Noise,
    Self::Dpcm,
];
```

## 関連項目

* [`ChiptuneSynth`](../ChiptuneSynth.md) / [`ChiptuneChannelMask`](./ChiptuneChannelMask.md)
