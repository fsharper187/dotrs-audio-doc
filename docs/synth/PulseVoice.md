[仕様トップ](../index.md) > [synth](./index.md) > PulseVoice ｜ [この型のコード例一覧へ](../../examples/synth/PulseVoice.md)

# PulseVoice

4 種デューティ比・8 ステップ生波形 / 2 次 PolyBLEP バンド制限切替・ピッチスイープ・整数フレーム駆動エンベロープを備えた矩形波ボイスです。

* **再公開パス：** `dotrs_audio::PulseVoice` / `dotrs_audio::synth::PulseVoice` / `dotrs_audio_synth::PulseVoice`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・内部仕様

```rust
pub struct PulseVoice { /* 内部フィールド非公開 */ }
```

* 既定値：周波数 `440.0` Hz、[`PulseDuty::Duty50`](./types/VoiceModes.md)、[`WaveformQuality::RawSteps`](./types/ChipEnvelopeAndSweep.md)、[`ChipEnvelope::constant(1.0)`](./types/ChipEnvelopeAndSweep.md)、スイープなし。
* `note_on` / `set_pitch` の有効周波数範囲は `0.5` 以上 `192_000.0` Hz 以下（有限値）です。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | サンプルレートを検証して構築 | [例](../../examples/synth/PulseVoice.md#create) |
| `set_duty` | `()` | デューティ比を設定 | [例](../../examples/synth/PulseVoice.md#set_duty) |
| `duty` | `PulseDuty` | 現在のデューティ比を取得 | [例](../../examples/synth/PulseVoice.md#duty) |
| `set_envelope` | `()` | エンベロープを設定 | [例](../../examples/synth/PulseVoice.md#set_envelope) |
| `envelope` | `ChipEnvelope` | 現在のエンベロープを取得 | [例](../../examples/synth/PulseVoice.md#envelope) |
| `set_sweep` | `()` | ピッチスイープを設定または解除 | [例](../../examples/synth/PulseVoice.md#set_sweep) |
| `sweep` | `Option<PitchSweep>` | 現在のピッチスイープを取得 | [例](../../examples/synth/PulseVoice.md#sweep) |
| `set_quality` | `()` | 波形品質モードを設定 | [例](../../examples/synth/PulseVoice.md#set_quality) |
| `quality` | `WaveformQuality` | 現在の波形品質モードを取得 | [例](../../examples/synth/PulseVoice.md#quality) |
| `note_on` | `Result<(), SynthError>` | 位相リセットとエンベロープ再トリガで発音開始 | [例](../../examples/synth/PulseVoice.md#note_on) |
| `set_pitch` | `Result<(), SynthError>` | 位相とエンベロープを維持したまま周波数を変更 | [例](../../examples/synth/PulseVoice.md#set_pitch) |
| `current_frequency_hz` | `f32` | 現在の周波数（Hz）を取得 | [例](../../examples/synth/PulseVoice.md#current_frequency_hz) |
| `note_off` | `()` | 発音を停止 | [例](../../examples/synth/PulseVoice.md#note_off) |
| `reset` | `()` | 内部状態を初期化 | [例](../../examples/synth/PulseVoice.md#reset) |
| `is_active` | `bool` | 発音中か判定 | [例](../../examples/synth/PulseVoice.md#is_active) |
| `next_sample` | `f32` | 次の 1 サンプルを生成 | [例](../../examples/synth/PulseVoice.md#next_sample) |

## メソッド詳細

### create

```rust
pub fn create(sample_rate: u32) -> Result<Self, SynthError>
```

サンプルレート（`8_000` 以上 `384_000` 以下）を検証して矩形波ボイスを構築します。

### set_duty

```rust
pub fn set_duty(&mut self, duty: PulseDuty)
```

4 種デューティ比（[`PulseDuty`](./types/VoiceModes.md)）を設定します。

### duty

```rust
pub const fn duty(&self) -> PulseDuty
```

現在設定されている [`PulseDuty`](./types/VoiceModes.md) を返します。

### set_envelope

```rust
pub fn set_envelope(&mut self, envelope: ChipEnvelope)
```

整数フレーム駆動エンベロープ（[`ChipEnvelope`](./types/ChipEnvelopeAndSweep.md)）を設定します。

### envelope

```rust
pub const fn envelope(&self) -> ChipEnvelope
```

現在の [`ChipEnvelope`](./types/ChipEnvelopeAndSweep.md) を返します。

### set_sweep

```rust
pub fn set_sweep(&mut self, sweep: Option<PitchSweep>)
```

ピッチスイープ（[`PitchSweep`](./types/ChipEnvelopeAndSweep.md)）を設定します。`None` を渡すと無効化されます。

### sweep

```rust
pub const fn sweep(&self) -> Option<PitchSweep>
```

現在設定されている [`PitchSweep`](./types/ChipEnvelopeAndSweep.md) を返します。

### set_quality

```rust
pub fn set_quality(&mut self, quality: WaveformQuality)
```

8 ステップ生波形（`RawSteps`）と 2 次 PolyBLEP バンド制限（`PolyBlep`）を切り替えます。

### quality

```rust
pub const fn quality(&self) -> WaveformQuality
```

現在の [`WaveformQuality`](./types/ChipEnvelopeAndSweep.md) を返します。

### note_on

```rust
pub fn note_on(&mut self, pitch: Pitch, gate: GateLength) -> Result<(), SynthError>
```

位相をリセットし、エンベロープを再トリガして発音を開始します。`pitch`（[`Pitch`](./types/PitchAndNote.md)）の周波数が範囲外または `gate`（[`GateLength`](./types/ChipEnvelopeAndSweep.md)）が負数・非有限値の場合は [`SynthError`](./types/SynthError.md) を返します。

### set_pitch

```rust
pub fn set_pitch(&mut self, pitch: Pitch) -> Result<(), SynthError>
```

位相とエンベロープを維持したまま発音周波数を変更します（レガート・ビブラート・ポルタメント向け）。

### current_frequency_hz

```rust
pub const fn current_frequency_hz(&self) -> f32
```

スイープ適用後の現在の周波数（Hz）を返します。

### note_off

```rust
pub fn note_off(&mut self)
```

発音を停止します。

### reset

```rust
pub fn reset(&mut self)
```

位相・エンベロープ・ゲートカウンタ等の内部状態を初期化します。

### is_active

```rust
pub const fn is_active(&self) -> bool
```

現在発音中であれば `true` を返します。

### next_sample

```rust
pub fn next_sample(&mut self) -> f32
```

次の 1 サンプル（`[-1.0, 1.0]`）を生成して返します。

## 関連項目

* [`ChiptuneSynth`](./ChiptuneSynth.md) / [`PulseDuty`](./types/VoiceModes.md) / [`ChipEnvelope`・`PitchSweep`・`WaveformQuality`](./types/ChipEnvelopeAndSweep.md) / [`Pitch`](./types/PitchAndNote.md)
