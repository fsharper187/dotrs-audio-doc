[仕様トップ](../../index.md) > [synth](../index.md) > VoiceModes ｜ [この型のコード例一覧へ](../../../examples/synth/types/VoiceModes.md)

# VoiceModes

矩形波ボイスのデューティ比 `PulseDuty` とノイズボイスの LFSR 周期モード `NoiseMode` を収録します。

* **収録シンボル：** `PulseDuty`, `NoiseMode`
* **再公開パス：** `dotrs_audio::{PulseDuty, NoiseMode}` / `dotrs_audio::synth::{PulseDuty, NoiseMode}` / `dotrs_audio_synth::{PulseDuty, NoiseMode}`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## PulseDuty

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum PulseDuty {
    Duty12_5,
    Duty25,
    Duty50,
    Duty75,
}
```

* **トレイト実装：** `Default`（`PulseDuty::Duty50`）
* 各バリアントのデューティ比：`Duty12_5` = `0.125`、`Duty25` = `0.25`、`Duty50` = `0.5`、`Duty75` = `0.75`。

### pulseduty_ratio

```rust
pub const fn ratio(self) -> f32
```

デューティ比に対応する浮動小数点値を返します。

## NoiseMode

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum NoiseMode {
    Long,
    Short,
}
```

* **トレイト実装：** `Default`（`NoiseMode::Long`）
* `Long`：bit 0 XOR bit 1（周期 32,767）
* `Short`：bit 0 XOR bit 6（短周期金属音）

## 関連項目

* [`PulseVoice`](../PulseVoice.md) / [`NoiseVoice`](../NoiseVoice.md)
