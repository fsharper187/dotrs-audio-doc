[仕様トップ](../index.md) > [synth](./index.md) > TriangleVoice ｜ [この型のコード例一覧へ](../../examples/synth/TriangleVoice.md)

# TriangleVoice

4-bit 32 ステップ階段三角波（`RawSteps`）および連続三角波（`PolyBlep`）を切り替え可能な三角波ボイスです。実機準拠で位相を保持し、`note_off` 時に 48 フレームの脱クリック線形減衰を行います。

* **再公開パス：** `dotrs_audio::TriangleVoice` / `dotrs_audio::synth::TriangleVoice` / `dotrs_audio_synth::TriangleVoice`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・内部仕様

```rust
pub struct TriangleVoice { /* 内部フィールド非公開 */ }
```

* 実機準拠で `note_on` / `note_off` ともに位相を保持します。
* `note_off` 時は 48 フレームの脱クリック線形減衰へ移行し、減衰完了まで `is_active()` は `true` を返します。
* 既定値：周波数 `220.0` Hz、[`WaveformQuality::RawSteps`](./types/ChipEnvelopeAndSweep.md)、[`ChipEnvelope::constant(1.0)`](./types/ChipEnvelopeAndSweep.md)、音量 `1.0`。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | サンプルレートを検証して構築 | [例](../../examples/synth/TriangleVoice.md#create) |
| `set_quality` | `()` | 波形品質モードを設定 | [例](../../examples/synth/TriangleVoice.md#set_quality) |
| `quality` | `WaveformQuality` | 現在の波形品質モードを取得 | [例](../../examples/synth/TriangleVoice.md#quality) |
| `set_envelope` | `()` | エンベロープを設定 | [例](../../examples/synth/TriangleVoice.md#set_envelope) |
| `envelope` | `ChipEnvelope` | 現在のエンベロープを取得 | [例](../../examples/synth/TriangleVoice.md#envelope) |
| `set_volume` | `()` | 音量を設定 | [例](../../examples/synth/TriangleVoice.md#set_volume) |
| `volume` | `f32` | 現在の音量を取得 | [例](../../examples/synth/TriangleVoice.md#volume) |
| `note_on` | `Result<(), SynthError>` | 位相を保持して発音を開始 | [例](../../examples/synth/TriangleVoice.md#note_on) |
| `set_pitch` | `Result<(), SynthError>` | 発音周波数を変更 | [例](../../examples/synth/TriangleVoice.md#set_pitch) |
| `current_frequency_hz` | `f32` | 現在の周波数（Hz）を取得 | [例](../../examples/synth/TriangleVoice.md#current_frequency_hz) |
| `note_off` | `()` | 48 フレーム脱クリック減衰を開始 | [例](../../examples/synth/TriangleVoice.md#note_off) |
| `reset` | `()` | 位相・脱クリック状態を完全初期化 | [例](../../examples/synth/TriangleVoice.md#reset) |
| `is_active` | `bool` | 発音中または脱クリック減衰中か判定 | [例](../../examples/synth/TriangleVoice.md#is_active) |
| `next_sample` | `f32` | 次の 1 サンプルを生成 | [例](../../examples/synth/TriangleVoice.md#next_sample) |

## メソッド詳細

### create

```rust
pub fn create(sample_rate: u32) -> Result<Self, SynthError>
```

サンプルレート（`8_000` 以上 `384_000` 以下）を検証して三角波ボイスを構築します。

### set_quality

```rust
pub fn set_quality(&mut self, quality: WaveformQuality)
```

32 ステップ階段三角波（`RawSteps`）と連続三角波（`PolyBlep`）を切り替えます。

### quality

```rust
pub const fn quality(&self) -> WaveformQuality
```

現在の [`WaveformQuality`](./types/ChipEnvelopeAndSweep.md) を返します。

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

### set_volume

```rust
pub fn set_volume(&mut self, volume: f32)
```

音量を `[0.0, 1.0]` にクランプして設定します。

### volume

```rust
pub const fn volume(&self) -> f32
```

現在の音量を返します。

### note_on

```rust
pub fn note_on(&mut self, pitch: Pitch, gate: GateLength) -> Result<(), SynthError>
```

位相を保持したまま [`Pitch`](./types/PitchAndNote.md) と [`GateLength`](./types/ChipEnvelopeAndSweep.md) を検証して発音を開始します。

### set_pitch

```rust
pub fn set_pitch(&mut self, pitch: Pitch) -> Result<(), SynthError>
```

位相・エンベロープを維持したまま発音周波数を変更します。

### current_frequency_hz

```rust
pub const fn current_frequency_hz(&self) -> f32
```

現在の発音周波数（Hz）を返します。

### note_off

```rust
pub fn note_off(&mut self)
```

48 フレームの脱クリック線形減衰を開始します。

### reset

```rust
pub fn reset(&mut self)
```

位相および脱クリック減衰状態を完全に初期化します。

### is_active

```rust
pub const fn is_active(&self) -> bool
```

発音中または 48 フレーム脱クリック減衰中であれば `true` を返します。

### next_sample

```rust
pub fn next_sample(&mut self) -> f32
```

次の 1 サンプルを生成して返します。

## 関連項目

* [`ChiptuneSynth`](./ChiptuneSynth.md) / [`ChipEnvelope`・`WaveformQuality`](./types/ChipEnvelopeAndSweep.md) / [`Pitch`](./types/PitchAndNote.md)
