[仕様トップ](../../index.md) > [synth](../index.md) > ChipEnvelopeAndSweep ｜ [この型のコード例一覧へ](../../../examples/synth/types/ChipEnvelopeAndSweep.md)

# ChipEnvelopeAndSweep

チップチューンボイス向けの波形品質 `WaveformQuality`、ゲート長 `GateLength`、スイープ方向 `SweepDirection`、ピッチスイープ設定 `PitchSweep`、およびエンベロープ設定 `ChipEnvelope` を収録します。

* **収録シンボル：** `ChipEnvelope`, `GateLength`, `PitchSweep`, `SweepDirection`, `WaveformQuality`
* **再公開パス：** `dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio_synth::<Sym>`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## WaveformQuality

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum WaveformQuality {
    RawSteps,
    PolyBlep,
}
```

* **トレイト実装：** `Default`（`WaveformQuality::RawSteps`）
* **関連定数：** `pub const Raw: Self = Self::RawSteps;`（実機量子化ステップ生波形の別名）
* `RawSteps`：実機量子化ステップ生波形
* `PolyBlep`：2 次 PolyBLEP / 連続バンド制限

## GateLength

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum GateLength {
    Infinite,
    Seconds(f32),
    Frames(u64),
}
```

`Seconds(f32)` は 0 以上の有限値を指定します（負数・非有限値は発音時に `SynthErrorKind::InvalidParameter`）。

## SweepDirection

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SweepDirection {
    Up,
    Down,
}
```

## PitchSweep

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct PitchSweep { /* 内部フィールド非公開 */ }
```

既定範囲：`min_hz = 16.0`、`max_hz = 20_000.0`、`mute_at_limit = true`。

### pitchsweep_new

```rust
pub const fn new(direction: SweepDirection, octaves_per_sec: f32) -> Self
```

方向と変化速度（オクターブ/秒）を指定して構築します。

### pitchsweep_up

```rust
pub const fn up(octaves_per_sec: f32) -> Self
```

上昇スイープを構築します。

### pitchsweep_down

```rust
pub const fn down(octaves_per_sec: f32) -> Self
```

下降スイープを構築します。

### pitchsweep_with_min_hz

```rust
pub const fn with_min_hz(mut self, min_hz: f32) -> Self
```

下限周波数（Hz）を設定します。

### pitchsweep_with_max_hz

```rust
pub const fn with_max_hz(mut self, max_hz: f32) -> Self
```

上限周波数（Hz）を設定します。

### pitchsweep_with_limits_hz

```rust
pub const fn with_limits_hz(mut self, min_hz: f32, max_hz: f32) -> Self
```

下限・上限周波数（Hz）を同時に設定します。

### pitchsweep_with_mute_at_limit

```rust
pub const fn with_mute_at_limit(mut self, mute_at_limit: bool) -> Self
```

限界周波数到達時に自動ミュートするかを設定します。

### pitchsweep_direction

```rust
pub const fn direction(&self) -> SweepDirection
```

スイープ方向を返します。

### pitchsweep_octaves_per_sec

```rust
pub const fn octaves_per_sec(&self) -> f32
```

変化速度（オクターブ/秒）を返します。

### pitchsweep_min_hz

```rust
pub const fn min_hz(&self) -> f32
```

下限周波数（Hz）を返します。

### pitchsweep_max_hz

```rust
pub const fn max_hz(&self) -> f32
```

上限周波数（Hz）を返します。

### pitchsweep_mute_at_limit

```rust
pub const fn mute_at_limit(&self) -> bool
```

限界到達時のミュート設定を返します。

## ChipEnvelope

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct ChipEnvelope { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Default`（`ChipEnvelope::constant(1.0)`）

### chipenvelope_constant

```rust
pub const fn constant(volume: f32) -> Self
```

固定音量エンベロープを生成します（既定 `quantize_4bit = false`）。

### chipenvelope_decay

```rust
pub const fn decay(initial_volume: f32, decay_time_secs: f32, loop_decay: bool) -> Self
```

減衰エンベロープを生成します（既定 `quantize_4bit = true`）。

### chipenvelope_decay_to_sustain

```rust
pub const fn decay_to_sustain(
    initial_volume: f32,
    sustain_volume: f32,
    decay_time_secs: f32,
) -> Self
```

サステインレベルまで減衰するエンベロープを生成します（既定 `quantize_4bit = true`）。

### chipenvelope_with_quantize_4bit

```rust
pub const fn with_quantize_4bit(mut self, enabled: bool) -> Self
```

4-bit（16 段階）量子化の有効・無効を切り替えます。

### chipenvelope_initial_volume

```rust
pub const fn initial_volume(&self) -> f32
```

初期音量を返します。

### chipenvelope_decay_time_secs

```rust
pub const fn decay_time_secs(&self) -> f32
```

減衰時間（秒）を返します。

### chipenvelope_quantize_4bit

```rust
pub const fn quantize_4bit(&self) -> bool
```

4-bit 量子化が有効か返します。

## 関連項目

* [`PulseVoice`](../PulseVoice.md) / [`TriangleVoice`](../TriangleVoice.md) / [`NoiseVoice`](../NoiseVoice.md)
