[仕様トップ](../index.md) > [synth](./index.md) > ChiptuneSynth ｜ [この型のコード例一覧へ](../../examples/synth/ChiptuneSynth.md)

# ChiptuneSynth

5 チャンネル（`Pulse1`・`Pulse2`・`Triangle`・`Noise`・`Dpcm`）を統合したチップチューン音源・ミキサです。[`SynthSource`](./types/SynthSource.md) を実装し、ヒープ確保ゼロでインターリーブ波形描画および WAV エクスポートへ直結できます。

* **再公開パス：** `dotrs_audio::ChiptuneSynth` / `dotrs_audio::synth::ChiptuneSynth` / `dotrs_audio_synth::ChiptuneSynth`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・トレイト実装

```rust
pub struct ChiptuneSynth { /* 内部フィールド非公開 */ }
```

* **実装トレイト：** [`SynthSource`](./types/SynthSource.md)（`sample_rate`, `channels`, `render_frames_f32`, `render_frames_i16`）

### 内部仕様要点

* 5 チャンネル（`Pulse1`, `Pulse2`, `Triangle`, `Noise`, `Dpcm`）を統合して駆動します。
* 既定 `mix_mode` は [`MixMode::AuthenticNonlinear`](./types/MixModeAndChannel.md)、既定 `master_volume` は `0.8`、各チャンネルの既定ゲインは `1.0`、既定パンは `0.0`、ミュート解除、ダッキングマスクは [`ChiptuneChannelMask::NONE`](./types/ChiptuneChannelMask.md) です。
* `AuthenticNonlinear` は 2A03 実機近似非線形 DAC 式と 90 Hz ハイパス DC ブロッカ（サブノーマル閾値 `1.0e-12` 保護付き）を適用します。
* `LinearClean` はヘッドルーム係数 `0.25` によるバイポーラ線形加算を行います。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | サンプルレートとチャンネル数を検証して構築 | [例](../../examples/synth/ChiptuneSynth.md#create) |
| `sample_rate` | `u32` | 出力サンプルレート（Hz）を取得 | [例](../../examples/synth/ChiptuneSynth.md#sample_rate) |
| `channels` | `u16` | 出力チャンネル数を取得 | [例](../../examples/synth/ChiptuneSynth.md#channels) |
| `pulse1` | `&PulseVoice` | 矩形波 1ch の不変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#pulse1) |
| `pulse1_mut` | `&mut PulseVoice` | 矩形波 1ch の可変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#pulse1_mut) |
| `pulse2` | `&PulseVoice` | 矩形波 2ch の不変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#pulse2) |
| `pulse2_mut` | `&mut PulseVoice` | 矩形波 2ch の可変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#pulse2_mut) |
| `pulse_mut` | `Result<&mut PulseVoice, SynthError>` | インデックス指定で矩形波 ch の可変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#pulse_mut) |
| `triangle` | `&TriangleVoice` | 三角波 ch の不変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#triangle) |
| `triangle_mut` | `&mut TriangleVoice` | 三角波 ch の可変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#triangle_mut) |
| `noise` | `&NoiseVoice` | ノイズ ch の不変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#noise) |
| `noise_mut` | `&mut NoiseVoice` | ノイズ ch の可変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#noise_mut) |
| `dpcm` | `&DpcmVoice` | DPCM ch の不変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#dpcm) |
| `dpcm_mut` | `&mut DpcmVoice` | DPCM ch の可変参照を取得 | [例](../../examples/synth/ChiptuneSynth.md#dpcm_mut) |
| `set_mix_mode` | `()` | ミキシングモードを設定 | [例](../../examples/synth/ChiptuneSynth.md#set_mix_mode) |
| `mix_mode` | `MixMode` | 現在のミキシングモードを取得 | [例](../../examples/synth/ChiptuneSynth.md#mix_mode) |
| `set_master_volume` | `()` | マスター音量を設定 | [例](../../examples/synth/ChiptuneSynth.md#set_master_volume) |
| `master_volume` | `f32` | 現在のマスター音量を取得 | [例](../../examples/synth/ChiptuneSynth.md#master_volume) |
| `set_channel_muted` | `()` | 指定チャンネルのミュート状態を設定 | [例](../../examples/synth/ChiptuneSynth.md#set_channel_muted) |
| `is_channel_muted` | `bool` | 指定チャンネルのミュート状態を取得 | [例](../../examples/synth/ChiptuneSynth.md#is_channel_muted) |
| `set_duck_mask` | `()` | ダッキングマスクを設定 | [例](../../examples/synth/ChiptuneSynth.md#set_duck_mask) |
| `duck_mask` | `ChiptuneChannelMask` | 現在のダッキングマスクを取得 | [例](../../examples/synth/ChiptuneSynth.md#duck_mask) |
| `is_channel_ducked` | `bool` | 指定チャンネルがダッキング中か判定 | [例](../../examples/synth/ChiptuneSynth.md#is_channel_ducked) |
| `set_channel_gain` | `()` | 指定チャンネルのゲインを設定 | [例](../../examples/synth/ChiptuneSynth.md#set_channel_gain) |
| `channel_gain` | `f32` | 指定チャンネルのゲインを取得 | [例](../../examples/synth/ChiptuneSynth.md#channel_gain) |
| `set_channel_pan` | `()` | 指定チャンネルのパンを設定 | [例](../../examples/synth/ChiptuneSynth.md#set_channel_pan) |
| `channel_pan` | `f32` | 指定チャンネルのパンを取得 | [例](../../examples/synth/ChiptuneSynth.md#channel_pan) |
| `silence_all` | `()` | 全 5 ボイスへ `note_off` を送信 | [例](../../examples/synth/ChiptuneSynth.md#silence_all) |
| `reset` | `()` | 全 5 ボイスおよび左右 DC ブロッカを初期化 | [例](../../examples/synth/ChiptuneSynth.md#reset) |
| `active_voice_count` | `usize` | 発音中ボイス数を取得 | [例](../../examples/synth/ChiptuneSynth.md#active_voice_count) |
| `is_any_voice_active` | `bool` | いずれかのボイスが発音中か判定 | [例](../../examples/synth/ChiptuneSynth.md#is_any_voice_active) |
| `render_frames_f32` | `Result<usize, SynthError>` | インターリーブ `f32` フレームを描画 | [例](../../examples/synth/ChiptuneSynth.md#render_frames_f32) |
| `render_frames_i16` | `Result<usize, SynthError>` | インターリーブ `i16` フレームを描画 | [例](../../examples/synth/ChiptuneSynth.md#render_frames_i16) |

## メソッド詳細

### create

```rust
pub fn create(sample_rate: u32, channels: u16) -> Result<Self, SynthError>
```

指定されたサンプルレート（`8_000` 以上 `384_000` 以下）およびチャンネル数（`1` または `2`）を検証して 5ch チップチューンミキサを構築します。範囲外の場合は [`SynthError`](./types/SynthError.md)（`InvalidSampleRate` または `InvalidChannelCount`）を返します。

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

構築時に指定された出力サンプルレート（Hz）を返します。

### channels

```rust
pub const fn channels(&self) -> u16
```

構築時に指定された出力チャンネル数（`1` または `2`）を返します。

### pulse1

```rust
pub const fn pulse1(&self) -> &PulseVoice
```

矩形波 1 チャンネル目（[`PulseVoice`](./PulseVoice.md)）への不変参照を返します。

### pulse1_mut

```rust
pub fn pulse1_mut(&mut self) -> &mut PulseVoice
```

矩形波 1 チャンネル目（[`PulseVoice`](./PulseVoice.md)）への可変参照を返します。

### pulse2

```rust
pub const fn pulse2(&self) -> &PulseVoice
```

矩形波 2 チャンネル目（[`PulseVoice`](./PulseVoice.md)）への不変参照を返します。

### pulse2_mut

```rust
pub fn pulse2_mut(&mut self) -> &mut PulseVoice
```

矩形波 2 チャンネル目（[`PulseVoice`](./PulseVoice.md)）への可変参照を返します。

### pulse_mut

```rust
pub fn pulse_mut(&mut self, index: usize) -> Result<&mut PulseVoice, SynthError>
```

インデックス指定で矩形波ボイスへの可変参照を取得します。`0` で `Pulse1`、`1` で `Pulse2` を返し、それ以外は `SynthErrorKind::InvalidParameter` を返します。

### triangle

```rust
pub const fn triangle(&self) -> &TriangleVoice
```

三角波チャンネル（[`TriangleVoice`](./TriangleVoice.md)）への不変参照を返します。

### triangle_mut

```rust
pub fn triangle_mut(&mut self) -> &mut TriangleVoice
```

三角波チャンネル（[`TriangleVoice`](./TriangleVoice.md)）への可変参照を返します。

### noise

```rust
pub const fn noise(&self) -> &NoiseVoice
```

ノイズチャンネル（[`NoiseVoice`](./NoiseVoice.md)）への不変参照を返します。

### noise_mut

```rust
pub fn noise_mut(&mut self) -> &mut NoiseVoice
```

ノイズチャンネル（[`NoiseVoice`](./NoiseVoice.md)）への可変参照を返します。

### dpcm

```rust
pub const fn dpcm(&self) -> &DpcmVoice
```

1-bit DPCM チャンネル（[`DpcmVoice`](./DpcmVoice.md)）への不変参照を返します。

### dpcm_mut

```rust
pub fn dpcm_mut(&mut self) -> &mut DpcmVoice
```

1-bit DPCM チャンネル（[`DpcmVoice`](./DpcmVoice.md)）への可変参照を返します。

### set_mix_mode

```rust
pub fn set_mix_mode(&mut self, mode: MixMode)
```

ミキシング方式（[`MixMode::AuthenticNonlinear`](./types/MixModeAndChannel.md) または [`MixMode::LinearClean`](./types/MixModeAndChannel.md)）を設定します。

### mix_mode

```rust
pub const fn mix_mode(&self) -> MixMode
```

現在の [`MixMode`](./types/MixModeAndChannel.md) を返します。

### set_master_volume

```rust
pub fn set_master_volume(&mut self, volume: f32)
```

マスター出力音量を `[0.0, 1.0]` にクランプして設定します。

### master_volume

```rust
pub const fn master_volume(&self) -> f32
```

現在のマスター出力音量を返します。

### set_channel_muted

```rust
pub fn set_channel_muted(&mut self, channel: SynthChannel, muted: bool)
```

指定 [`SynthChannel`](./types/MixModeAndChannel.md) のミュート状態を設定します。

### is_channel_muted

```rust
pub fn is_channel_muted(&self, channel: SynthChannel) -> bool
```

指定 [`SynthChannel`](./types/MixModeAndChannel.md) がミュート中であれば `true` を返します。

### set_duck_mask

```rust
pub fn set_duck_mask(&mut self, mask: ChiptuneChannelMask)
```

[`ChiptuneChannelMask`](./types/ChiptuneChannelMask.md) を設定します。ダッキングされたチャンネルは位相やエンベロープ進行を維持したまま出力のみ一時ミュートされます（効果音発音時の BGM 一時減衰などに利用します）。

### duck_mask

```rust
pub const fn duck_mask(&self) -> ChiptuneChannelMask
```

現在設定されている [`ChiptuneChannelMask`](./types/ChiptuneChannelMask.md) を返します。

### is_channel_ducked

```rust
pub const fn is_channel_ducked(&self, channel: SynthChannel) -> bool
```

指定 [`SynthChannel`](./types/MixModeAndChannel.md) がダッキングマスクに含まれている場合に `true` を返します。

### set_channel_gain

```rust
pub fn set_channel_gain(&mut self, channel: SynthChannel, gain: f32)
```

指定チャンネルのゲインを `[0.0, 1.0]` にクランプして設定します。

### channel_gain

```rust
pub fn channel_gain(&self, channel: SynthChannel) -> f32
```

指定チャンネルの現在のゲインを返します。

### set_channel_pan

```rust
pub fn set_channel_pan(&mut self, channel: SynthChannel, pan: f32)
```

指定チャンネルのステレオパンを `[-1.0, 1.0]` にクランプして設定します。非有限値は `+0.0`（中央）に正規化されます。

### channel_pan

```rust
pub fn channel_pan(&self, channel: SynthChannel) -> f32
```

指定チャンネルの現在のパン値を返します。

### silence_all

```rust
pub fn silence_all(&mut self)
```

全 5 ボイスに対して `note_off()` を呼び出して発音を停止します。

### reset

```rust
pub fn reset(&mut self)
```

全 5 ボイスおよび左右 DC ブロッカの内部状態を初期状態へ戻します。

### active_voice_count

```rust
pub const fn active_voice_count(&self) -> usize
```

現在発音中のボイス数（`0..=5`）を返します。

### is_any_voice_active

```rust
pub const fn is_any_voice_active(&self) -> bool
```

いずれかのボイスが発音中であれば `true` を返します。

### render_frames_f32

```rust
pub fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>
```

ヒープ確保ゼロでインターリーブ `f32` フレームを描画し、書き込んだフレーム数を返します。`out_interleaved.len() % channels != 0` の場合は `SynthErrorKind::BufferAlignment` を返します。

### render_frames_i16

```rust
pub fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>
```

ヒープ確保ゼロで決定論量子化したインターリーブ `i16` フレームを描画し、書き込んだフレーム数を返します。`out_interleaved.len() % channels != 0` の場合は `SynthErrorKind::BufferAlignment` を返します。

## 関連項目

* [`PulseVoice`](./PulseVoice.md) / [`TriangleVoice`](./TriangleVoice.md) / [`NoiseVoice`](./NoiseVoice.md) / [`DpcmVoice`](./DpcmVoice.md)
* [`ChiptuneChannelMask`](./types/ChiptuneChannelMask.md) / [`MixMode`・`SynthChannel`](./types/MixModeAndChannel.md)
* [`SynthWavExport`](./SynthWavExport.md) / [`ChiptuneSequencer`](../sequencer/ChiptuneSequencer.md) / [`AudioOutputStream`](../output/AudioOutputStream.md)
