[仕様トップ](../index.md) > [synth](./index.md) > GeneralSynth ｜ [この型のコード例一覧へ](../../examples/synth/GeneralSynth.md)

# GeneralSynth

構築時に全ボイス・パン配列を事前確保し、レンダリング中のヒープ確保ゼロでポリフォニック発音する汎用シンセサイザです。ボイス数定数 `DEFAULT_GENERAL_SYNTH_VOICES` および `MAX_GENERAL_SYNTH_VOICES` も収録します。

* **収録シンボル：** `GeneralSynth`, `DEFAULT_GENERAL_SYNTH_VOICES`, `MAX_GENERAL_SYNTH_VOICES`
* **再公開パス：** `dotrs_audio::GeneralSynth`, `dotrs_audio::DEFAULT_GENERAL_SYNTH_VOICES`, `dotrs_audio::MAX_GENERAL_SYNTH_VOICES`（`dotrs_audio::synth::` および `dotrs_audio_synth::` 同名）
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 関連定数

### DEFAULT_GENERAL_SYNTH_VOICES

```rust
pub const DEFAULT_GENERAL_SYNTH_VOICES: usize = 8;
```

`GeneralSynth::new` および `GeneralSynth::create` で使用される既定ボイス数です。

### MAX_GENERAL_SYNTH_VOICES

```rust
pub const MAX_GENERAL_SYNTH_VOICES: usize = 32;
```

`GeneralSynth::create_with_voices` で許可される最大ボイス数です。

## 構造体定義・トレイト実装

```rust
pub struct GeneralSynth { /* 内部フィールド非公開 */ }
```

* **実装トレイト：** [`SynthSource`](./types/SynthSource.md)
* ボイス割当は空きボイスを優先し、満杯時は最古 `note_order` ボイスをスチールします。
* 既定 `master_gain` は `0.8`、内部ミックスヘッドルーム係数は `0.5` です。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 失敗しない既定構築（8 ボイス・モノラル） | [例](../../examples/synth/GeneralSynth.md#new) |
| `create` | `Result<Self, SynthError>` | サンプルレートとチャンネル数を検証して 8 ボイス構成で構築 | [例](../../examples/synth/GeneralSynth.md#create) |
| `create_with_voices` | `Result<Self, SynthError>` | ボイス数（`1..=32`）を指定して構築 | [例](../../examples/synth/GeneralSynth.md#create_with_voices) |
| `sample_rate` | `u32` | 出力サンプルレート（Hz）を取得 | [例](../../examples/synth/GeneralSynth.md#sample_rate) |
| `channels` | `u16` | 出力チャンネル数を取得 | [例](../../examples/synth/GeneralSynth.md#channels) |
| `voice_count` | `usize` | 確保済みボイス総数を取得 | [例](../../examples/synth/GeneralSynth.md#voice_count) |
| `active_voice_count` | `usize` | 発音中ボイス数を取得 | [例](../../examples/synth/GeneralSynth.md#active_voice_count) |
| `is_any_voice_active` | `bool` | いずれかのボイスが発音中か判定 | [例](../../examples/synth/GeneralSynth.md#is_any_voice_active) |
| `voice` | `Option<&SynthVoice>` | インデックス指定でボイスの不変参照を取得 | [例](../../examples/synth/GeneralSynth.md#voice) |
| `voice_mut` | `Option<&mut SynthVoice>` | インデックス指定でボイスの可変参照を取得 | [例](../../examples/synth/GeneralSynth.md#voice_mut) |
| `set_master_gain` | `()` | マスターゲインを設定 | [例](../../examples/synth/GeneralSynth.md#set_master_gain) |
| `master_gain` | `f32` | マスターゲインを取得 | [例](../../examples/synth/GeneralSynth.md#master_gain) |
| `set_voice_pan` | `()` | 指定ボイスのパンを設定 | [例](../../examples/synth/GeneralSynth.md#set_voice_pan) |
| `voice_pan` | `f32` | 指定ボイスのパンを取得 | [例](../../examples/synth/GeneralSynth.md#voice_pan) |
| `set_default_patch` | `()` | 既定パッチを設定 | [例](../../examples/synth/GeneralSynth.md#set_default_patch) |
| `default_patch` | `&SynthPatch` | 既定パッチへの参照を取得 | [例](../../examples/synth/GeneralSynth.md#default_patch) |
| `note_on_hz` | `Option<usize>` | 既定パッチで周波数指定の発音開始 | [例](../../examples/synth/GeneralSynth.md#note_on_hz) |
| `note_on_midi` | `Option<usize>` | 既定パッチで MIDI ノート指定の発音開始 | [例](../../examples/synth/GeneralSynth.md#note_on_midi) |
| `note_on_patch_hz` | `Option<usize>` | 指定パッチと周波数で発音開始 | [例](../../examples/synth/GeneralSynth.md#note_on_patch_hz) |
| `note_on_patch_midi` | `Option<usize>` | 指定パッチと MIDI ノートで発音開始 | [例](../../examples/synth/GeneralSynth.md#note_on_patch_midi) |
| `trigger_patch_oneshot` | `Option<usize>` | パッチの既定設定でワンショット発音 | [例](../../examples/synth/GeneralSynth.md#trigger_patch_oneshot) |
| `all_notes_off` | `()` | 全ボイスへ `note_off` を送信 | [例](../../examples/synth/GeneralSynth.md#all_notes_off) |
| `reset` | `()` | 全ボイスを初期化 | [例](../../examples/synth/GeneralSynth.md#reset) |
| `render_mono` | `()` | モノラル `f32` バッファへ描画 | [例](../../examples/synth/GeneralSynth.md#render_mono) |
| `render_interleaved` | `Result<usize, SynthError>` | インターリーブ `f32` バッファへ描画 | [例](../../examples/synth/GeneralSynth.md#render_interleaved) |
| `render_frames_f32` | `Result<usize, SynthError>` | `SynthSource` 準拠 `f32` 描画 | [例](../../examples/synth/GeneralSynth.md#render_frames_f32) |
| `render_frames_i16` | `Result<usize, SynthError>` | `SynthSource` 準拠 `i16` 描画 | [例](../../examples/synth/GeneralSynth.md#render_frames_i16) |

## メソッド詳細

### new

```rust
pub fn new(sample_rate: u32) -> Self
```

失敗しない構築メソッドです。8 ボイス・モノラルで初期化し、`sample_rate == 0` の場合は内部で `1` 以上に保護されます。

### create

```rust
pub fn create(sample_rate: u32, channels: u16) -> Result<Self, SynthError>
```

サンプルレート（`8_000..=384_000`）とチャンネル数（`1` または `2`）を検証して 8 ボイス構成で構築します。

### create_with_voices

```rust
pub fn create_with_voices(
    sample_rate: u32,
    channels: u16,
    voice_count: usize,
) -> Result<Self, SynthError>
```

サンプルレート・チャンネル数に加えてボイス数（`1..=32`）を検証して構築します。

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

出力サンプルレート（Hz）を返します。

### channels

```rust
pub const fn channels(&self) -> u16
```

出力チャンネル数（`1` または `2`）を返します。

### voice_count

```rust
pub fn voice_count(&self) -> usize
```

確保済みのボイス総数を返します。

### active_voice_count

```rust
pub fn active_voice_count(&self) -> usize
```

現在発音中のボイス数を返します。

### is_any_voice_active

```rust
pub fn is_any_voice_active(&self) -> bool
```

いずれかのボイスが発音中であれば `true` を返します。

### voice

```rust
pub fn voice(&self, index: usize) -> Option<&SynthVoice>
```

指定インデックスの [`SynthVoice`](./SynthVoice.md) への不変参照を返します。範囲外は `None` です。

### voice_mut

```rust
pub fn voice_mut(&mut self, index: usize) -> Option<&mut SynthVoice>
```

指定インデックスの [`SynthVoice`](./SynthVoice.md) への可変参照を返します。範囲外は `None` です。

### set_master_gain

```rust
pub fn set_master_gain(&mut self, gain: f32)
```

マスターゲインを `[0.0, 1.0]` にクランプして設定します。

### master_gain

```rust
pub const fn master_gain(&self) -> f32
```

現在のマスターゲインを返します。

### set_voice_pan

```rust
pub fn set_voice_pan(&mut self, index: usize, pan: f32)
```

指定ボイスのパンを `[-1.0, 1.0]` にクランプして設定します。

### voice_pan

```rust
pub fn voice_pan(&self, index: usize) -> f32
```

指定ボイスの現在のパン値を返します。

### set_default_patch

```rust
pub fn set_default_patch(&mut self, patch: &SynthPatch)
```

`note_on_hz` / `note_on_midi` で使用する既定の [`SynthPatch`](./SynthPatch.md) を設定します。

### default_patch

```rust
pub const fn default_patch(&self) -> &SynthPatch
```

既定の [`SynthPatch`](./SynthPatch.md) への参照を返します。

### note_on_hz

```rust
pub fn note_on_hz(&mut self, freq_hz: f32, velocity: f32) -> Option<usize>
```

既定パッチと指定周波数・ベロシティで発音を開始し、割り当てられたボイス番号を返します。

### note_on_midi

```rust
pub fn note_on_midi(&mut self, midi_note: u8, velocity: f32) -> Option<usize>
```

既定パッチと指定 MIDI ノート・ベロシティで発音を開始し、割り当てられたボイス番号を返します。

### note_on_patch_hz

```rust
pub fn note_on_patch_hz(
    &mut self,
    patch: &SynthPatch,
    freq_hz: f32,
    velocity: f32,
) -> Option<usize>
```

指定パッチ・周波数・ベロシティで発音を開始し、割り当てられたボイス番号を返します。

### note_on_patch_midi

```rust
pub fn note_on_patch_midi(
    &mut self,
    patch: &SynthPatch,
    midi_note: u8,
    velocity: f32,
) -> Option<usize>
```

指定パッチ・MIDI ノート・ベロシティで発音を開始し、割り当てられたボイス番号を返します。

### trigger_patch_oneshot

```rust
pub fn trigger_patch_oneshot(&mut self, patch: &SynthPatch) -> Option<usize>
```

指定パッチの `base_freq_hz`・ベロシティ `1.0` でワンショット発音を開始し、割り当てられたボイス番号を返します。

### all_notes_off

```rust
pub fn all_notes_off(&mut self)
```

全ボイスに対して `note_off()` を呼び出します。

### reset

```rust
pub fn reset(&mut self)
```

全ボイスの内部状態を初期化します。

### render_mono

```rust
pub fn render_mono(&mut self, out: &mut [f32])
```

出力バッファ `out` へモノラル `f32` サンプルを描画します（ヒープ確保ゼロ）。

### render_interleaved

```rust
pub fn render_interleaved(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>
```

インターリーブ `f32` バッファへ描画し、書き込んだフレーム数を返します。`out_interleaved.len() % channels != 0` の場合は `SynthErrorKind::BufferAlignment` を返します。

### render_frames_f32

```rust
pub fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>
```

[`SynthSource`](./types/SynthSource.md) 準拠のインターリーブ `f32` 描画です。

### render_frames_i16

```rust
pub fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>
```

[`SynthSource`](./types/SynthSource.md) 準拠の決定論量子化インターリーブ `i16` 描画です。

## 関連項目

* [`SynthVoice`](./SynthVoice.md) / [`SynthPatch`](./SynthPatch.md) / [`SynthSource`](./types/SynthSource.md) / [`SynthWavExport`](./SynthWavExport.md) / [`SynthSequencer`](../sequencer/SynthSequencer.md)
