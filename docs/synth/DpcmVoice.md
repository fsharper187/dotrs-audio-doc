[仕様トップ](../index.md) > [synth](./index.md) > DpcmVoice ｜ [この型のコード例一覧へ](../../examples/synth/DpcmVoice.md)

# DpcmVoice

7-bit カウンタ（±2 増減）と Q32.32 固定小数点位相累算を備えた 1-bit DPCM サンプル再生ボイス、関連定数（`MAX_DPCM_BYTES`・`NTSC_DPCM_PERIOD_TABLE`）、およびエンコーダ関数 `encode_dpcm_1bit` を収録します。

* **収録シンボル：** `DpcmVoice`, `MAX_DPCM_BYTES`, `NTSC_DPCM_PERIOD_TABLE`, `encode_dpcm_1bit`
* **再公開パス：** `dotrs_audio::DpcmVoice`, `dotrs_audio::MAX_DPCM_BYTES`, `dotrs_audio::NTSC_DPCM_PERIOD_TABLE`, `dotrs_audio::encode_dpcm_1bit`（`dotrs_audio::synth::` および `dotrs_audio_synth::` 同名）
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 関連定数

### MAX_DPCM_BYTES

```rust
pub const MAX_DPCM_BYTES: usize = 65_536;
```

DPCM サンプルデータの最大サイズ上限（64 KiB）です。

### NTSC_DPCM_PERIOD_TABLE

```rust
pub const NTSC_DPCM_PERIOD_TABLE: [u16; 16] = [
    428, 380, 340, 320, 286, 254, 226, 214, 190, 160, 142, 128, 106, 84, 72, 54,
];
```

NTSC CPU クロック `1_789_773.0` Hz の分周値テーブル（インデックス `0`〜`15`）です。

## 自由関数

### encode_dpcm_1bit

```rust
pub fn encode_dpcm_1bit(
    samples: &[f32],
    initial_level: u8,
    max_bytes: usize,
) -> Result<Vec<u8>, SynthError>
```

`f32` PCM スライスを 1-bit DPCM バイト列へ符号化します。`initial_level` は `0..=127` の範囲で指定し、範囲外は `SynthErrorKind::InvalidParameter` を返します。必要バイト数が `max_bytes.min(MAX_DPCM_BYTES)` を超過した場合は `SynthErrorKind::DataTooLarge` を返します。

## 構造体定義・内部仕様

```rust
pub struct DpcmVoice { /* 内部フィールド非公開 */ }
```

* 既定初期レベル `64`、既定プリセット番号 `15`、既定音量 `1.0`、Q32.32 位相累算（1 サンプル最大 16 ステップ）、7-bit カウンタ（±2 増減）。
* `load_sample` で事前にバッファを確保しておけば、レンダリング中のヒープ確保はゼロです。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, SynthError>` | サンプルレートを検証して構築 | [例](../../examples/synth/DpcmVoice.md#create) |
| `preset_frequency_hz` | `Result<f32, SynthError>` | プリセット番号から NTSC ビットレート周波数を計算 | [例](../../examples/synth/DpcmVoice.md#preset_frequency_hz) |
| `load_sample` | `Result<(), SynthError>` | DPCM バイト列を事前ロード | [例](../../examples/synth/DpcmVoice.md#load_sample) |
| `set_initial_level` | `Result<(), SynthError>` | 初期 7-bit レベルを設定 | [例](../../examples/synth/DpcmVoice.md#set_initial_level) |
| `set_direct_level` | `Result<(), SynthError>` | 現在の 7-bit レベルを直接更新 | [例](../../examples/synth/DpcmVoice.md#set_direct_level) |
| `current_level` | `u8` | 現在の 7-bit レベルを取得 | [例](../../examples/synth/DpcmVoice.md#current_level) |
| `set_loop` | `()` | ループ再生の有効・無効を設定 | [例](../../examples/synth/DpcmVoice.md#set_loop) |
| `is_loop_enabled` | `bool` | ループ再生が有効か取得 | [例](../../examples/synth/DpcmVoice.md#is_loop_enabled) |
| `set_volume` | `()` | 音量を設定 | [例](../../examples/synth/DpcmVoice.md#set_volume) |
| `volume` | `f32` | 現在の音量を取得 | [例](../../examples/synth/DpcmVoice.md#volume) |
| `trigger_preset` | `Result<(), SynthError>` | ロード済みデータをプリセットレートで再生 | [例](../../examples/synth/DpcmVoice.md#trigger_preset) |
| `trigger_hz` | `Result<(), SynthError>` | ロード済みデータを任意ビットレートで再生 | [例](../../examples/synth/DpcmVoice.md#trigger_hz) |
| `play_preset` | `Result<(), SynthError>` | ロードとプリセットレート再生を一括実行 | [例](../../examples/synth/DpcmVoice.md#play_preset) |
| `play_hz` | `Result<(), SynthError>` | ロードと任意ビットレート再生を一括実行 | [例](../../examples/synth/DpcmVoice.md#play_hz) |
| `current_bit_rate_hz` | `f32` | 現在のビットレート（Hz）を取得 | [例](../../examples/synth/DpcmVoice.md#current_bit_rate_hz) |
| `note_off` | `()` | 再生を停止 | [例](../../examples/synth/DpcmVoice.md#note_off) |
| `reset` | `()` | 内部状態を初期化 | [例](../../examples/synth/DpcmVoice.md#reset) |
| `is_active` | `bool` | 再生中か判定 | [例](../../examples/synth/DpcmVoice.md#is_active) |
| `next_sample` | `f32` | 次の 1 サンプルを生成 | [例](../../examples/synth/DpcmVoice.md#next_sample) |

## メソッド詳細

### create

```rust
pub fn create(sample_rate: u32) -> Result<Self, SynthError>
```

サンプルレート（`8_000` 以上 `384_000` 以下）を検証して DPCM ボイスを構築します。

### preset_frequency_hz

```rust
pub fn preset_frequency_hz(rate_index: u8) -> Result<f32, SynthError>
```

`NTSC_DPCM_PERIOD_TABLE` のインデックス（`0..=15`）に対応するビットレート（Hz）を返します。範囲外は `SynthErrorKind::InvalidParameter` です。

### load_sample

```rust
pub fn load_sample(&mut self, dpcm_bytes: &[u8]) -> Result<(), SynthError>
```

DPCM バイト列を内部バッファへロードします。`MAX_DPCM_BYTES` を超える場合は `SynthErrorKind::DataTooLarge` を返します。

### set_initial_level

```rust
pub fn set_initial_level(&mut self, level: u8) -> Result<(), SynthError>
```

トリガ時の初期 7-bit カウンタレベル（`0..=127`）を設定します。

### set_direct_level

```rust
pub fn set_direct_level(&mut self, level: u8) -> Result<(), SynthError>
```

現在の 7-bit カウンタレベル（`0..=127`）を直接書き込みます。

### current_level

```rust
pub const fn current_level(&self) -> u8
```

現在の 7-bit カウンタレベル（`0..=127`）を返します。

### set_loop

```rust
pub fn set_loop(&mut self, loop_enabled: bool)
```

サンプル終端到達時に先頭からループ再生するかどうかを設定します。

### is_loop_enabled

```rust
pub const fn is_loop_enabled(&self) -> bool
```

ループ再生が有効であれば `true` を返します。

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

### trigger_preset

```rust
pub fn trigger_preset(&mut self, rate_index: u8, loop_enabled: bool) -> Result<(), SynthError>
```

事前ロード済みデータをプリセットレート番号（`0..=15`）で再生開始します。データ未ロード時は `SynthErrorKind::InvalidParameter` を返します。

### trigger_hz

```rust
pub fn trigger_hz(&mut self, bit_rate_hz: f32, loop_enabled: bool) -> Result<(), SynthError>
```

事前ロード済みデータを任意のビットレート（Hz）で再生開始します。

### play_preset

```rust
pub fn play_preset(
    &mut self,
    dpcm_bytes: &[u8],
    rate_index: u8,
    initial_level: u8,
    loop_enabled: bool,
) -> Result<(), SynthError>
```

データのロード・初期レベル設定・プリセットレート再生を一括で実行します。空データ時は `SynthErrorKind::InvalidParameter` を返します。

### play_hz

```rust
pub fn play_hz(
    &mut self,
    dpcm_bytes: &[u8],
    bit_rate_hz: f32,
    initial_level: u8,
    loop_enabled: bool,
) -> Result<(), SynthError>
```

データのロード・初期レベル設定・任意ビットレート再生を一括で実行します。

### current_bit_rate_hz

```rust
pub const fn current_bit_rate_hz(&self) -> f32
```

現在のビットレート（Hz）を返します。

### note_off

```rust
pub fn note_off(&mut self)
```

再生を停止します。

### reset

```rust
pub fn reset(&mut self)
```

再生位置・カウンタレベル・位相状態を初期化します。

### is_active

```rust
pub const fn is_active(&self) -> bool
```

現在再生中であれば `true` を返します。

### next_sample

```rust
pub fn next_sample(&mut self) -> f32
```

次の 1 サンプルを生成して返します。

## 関連項目

* [`ChiptuneSynth`](./ChiptuneSynth.md) / [`SynthError`](./types/SynthError.md)
