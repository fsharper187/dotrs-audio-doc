[仕様トップ](../index.md) > [synth](./index.md) > NoiseVoice ｜ [この型のコード例一覧へ](../../examples/synth/NoiseVoice.md)

# NoiseVoice

15-bit LFSR（長周期 tap bit 1 / 短周期 tap bit 6）と Q32.32 固定小数点位相累算を備えたチップチューンノイズボイス、および NTSC 周期分周テーブル `NTSC_NOISE_PERIOD_TABLE` を収録します。

* **収録シンボル：** `NoiseVoice`, `NTSC_NOISE_PERIOD_TABLE`
* **再公開パス：** `dotrs_audio::{NoiseVoice, NTSC_NOISE_PERIOD_TABLE}` / `dotrs_audio::synth::{NoiseVoice, NTSC_NOISE_PERIOD_TABLE}` / `dotrs_audio_synth::{NoiseVoice, NTSC_NOISE_PERIOD_TABLE}`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 関連定数

### NTSC_NOISE_PERIOD_TABLE

```rust
pub const NTSC_NOISE_PERIOD_TABLE: [u16; 16] = [
    4, 8, 16, 32, 64, 96, 128, 160, 202, 254, 380, 508, 762, 1016, 2034, 4068,
];
```

NTSC CPU クロック `1_789_773.0` Hz の分周値テーブル（インデックス `0`〜`15`）です。

## 構造体定義・内部仕様

```rust
pub struct NoiseVoice { /* 内部フィールド非公開 */ }
```

* 15-bit LFSR：長周期（[`NoiseMode::Long`](./types/VoiceModes.md)）は bit 0 XOR bit 1、短周期（[`NoiseMode::Short`](./types/VoiceModes.md)）は bit 0 XOR bit 6 を使用します。
* 初期シード `1`（`set_seed(0)` は `1` へ補正）、既定プリセット番号 `4`、既定モード `NoiseMode::Long`、既定エンベロープ [`ChipEnvelope::decay(1.0, 0.2, false)`](./types/ChipEnvelopeAndSweep.md)。
* Q32.32 固定小数点位相累算により、1 サンプルあたり最大 16 LFSR ステップまで平均化して折り返し雑音を抑制します。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | サンプルレートを検証して構築 | [例](../../examples/synth/NoiseVoice.md#create) |
| `preset_frequency_hz` | `Result<f32, SynthError>` | プリセット番号から NTSC 周波数を計算 | [例](../../examples/synth/NoiseVoice.md#preset_frequency_hz) |
| `set_mode` | `()` | ノイズモードを設定 | [例](../../examples/synth/NoiseVoice.md#set_mode) |
| `mode` | `NoiseMode` | 現在のノイズモードを取得 | [例](../../examples/synth/NoiseVoice.md#mode) |
| `set_envelope` | `()` | エンベロープを設定 | [例](../../examples/synth/NoiseVoice.md#set_envelope) |
| `envelope` | `ChipEnvelope` | 現在のエンベロープを取得 | [例](../../examples/synth/NoiseVoice.md#envelope) |
| `set_seed` | `()` | LFSR シードを設定 | [例](../../examples/synth/NoiseVoice.md#set_seed) |
| `lfsr_state` | `u16` | 現在の LFSR 状態を取得 | [例](../../examples/synth/NoiseVoice.md#lfsr_state) |
| `trigger_preset` | `Result<(), SynthError>` | プリセット周期指定で発音開始 | [例](../../examples/synth/NoiseVoice.md#trigger_preset) |
| `note_on` | `Result<(), SynthError>` | 周波数指定で発音開始 | [例](../../examples/synth/NoiseVoice.md#note_on) |
| `current_frequency_hz` | `f32` | 現在の周波数（Hz）を取得 | [例](../../examples/synth/NoiseVoice.md#current_frequency_hz) |
| `note_off` | `()` | 発音を停止 | [例](../../examples/synth/NoiseVoice.md#note_off) |
| `reset` | `()` | 内部状態を初期化 | [例](../../examples/synth/NoiseVoice.md#reset) |
| `is_active` | `bool` | 発音中か判定 | [例](../../examples/synth/NoiseVoice.md#is_active) |
| `next_sample` | `f32` | 次の 1 サンプルを生成 | [例](../../examples/synth/NoiseVoice.md#next_sample) |

## メソッド詳細

### create

```rust
pub fn create(sample_rate: u32) -> Result<Self, SynthError>
```

サンプルレート（`8_000` 以上 `384_000` 以下）を検証してノイズボイスを構築します。

### preset_frequency_hz

```rust
pub fn preset_frequency_hz(period_index: u8) -> Result<f32, SynthError>
```

`NTSC_NOISE_PERIOD_TABLE` のインデックス（`0..=15`）に対応する周波数を算出します。範囲外の場合は `SynthErrorKind::InvalidParameter` を返します。

### set_mode

```rust
pub fn set_mode(&mut self, mode: NoiseMode)
```

[`NoiseMode`](./types/VoiceModes.md)（`Long` または `Short`）を設定します。

### mode

```rust
pub const fn mode(&self) -> NoiseMode
```

現在の [`NoiseMode`](./types/VoiceModes.md) を返します。

### set_envelope

```rust
pub fn set_envelope(&mut self, envelope: ChipEnvelope)
```

エンベロープ（[`ChipEnvelope`](./types/ChipEnvelopeAndSweep.md)）を設定します。

### envelope

```rust
pub const fn envelope(&self) -> ChipEnvelope
```

現在の [`ChipEnvelope`](./types/ChipEnvelopeAndSweep.md) を返します。

### set_seed

```rust
pub fn set_seed(&mut self, seed: u16)
```

下位 15 ビットを LFSR シードとして設定します。`0` を指定した場合は `1` に補正されます。

### lfsr_state

```rust
pub const fn lfsr_state(&self) -> u16
```

現在の 15-bit LFSR 状態を返します。

### trigger_preset

```rust
pub fn trigger_preset(&mut self, period_index: u8, gate: GateLength) -> Result<(), SynthError>
```

プリセット周期番号（`0..=15`）と [`GateLength`](./types/ChipEnvelopeAndSweep.md) で発音を開始します。

### note_on

```rust
pub fn note_on(&mut self, pitch: Pitch, gate: GateLength) -> Result<(), SynthError>
```

[`Pitch`](./types/PitchAndNote.md) と [`GateLength`](./types/ChipEnvelopeAndSweep.md) を指定して任意クロックレートで発音を開始します。

### current_frequency_hz

```rust
pub const fn current_frequency_hz(&self) -> f32
```

現在の LFSR 更新周波数（Hz）を返します。

### note_off

```rust
pub fn note_off(&mut self)
```

発音を停止します。

### reset

```rust
pub fn reset(&mut self)
```

LFSR シード・位相・エンベロープ等の内部状態を初期化します。

### is_active

```rust
pub const fn is_active(&self) -> bool
```

現在発音中であれば `true` を返します。

### next_sample

```rust
pub fn next_sample(&mut self) -> f32
```

次の 1 サンプルを生成して返します。

## 関連項目

* [`ChiptuneSynth`](./ChiptuneSynth.md) / [`NoiseMode`](./types/VoiceModes.md) / [`ChipEnvelope`](./types/ChipEnvelopeAndSweep.md) / [`Pitch`](./types/PitchAndNote.md)
