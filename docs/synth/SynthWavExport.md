[仕様トップ](../index.md) > [synth](./index.md) > SynthWavExport ｜ [この型のコード例一覧へ](../../examples/synth/SynthWavExport.md)

# SynthWavExport

[`SynthSource`](./types/SynthSource.md) およびワンショット効果音パッチ（[`SynthPatch`](./SynthPatch.md)）を [`AudioQuota`](../core/AudioQuota.md) 事前検証付きで 16-bit LPCM / 32-bit IEEE Float WAVE へエンコードまたはファイル書き出しする関数群です。

* **再公開パス：** `dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio::synth_bridge::<Sym>`
* **Feature 条件：**
  * `encode_synth_wav_pcm16` / `encode_synth_wav_f32` / `encode_sfx_wav_pcm16` / `encode_sfx_wav_f32`：**常時有効**
  * `write_synth_wav_pcm16_file` / `write_synth_wav_f32_file` / `write_sfx_wav_pcm16_file` / `write_sfx_wav_f32_file`：**`#[cfg(feature = "fs")]`**（`default` Feature に含まれます）

## 内部仕様要点

* 16-bit LPCM WAVE は 44 バイトヘッダ（`WAVE_FORMAT_PCM = 0x0001`）、32-bit IEEE Float WAVE は 58 バイトヘッダ（`WAVE_FORMAT_IEEE_FLOAT = 0x0003`・`fact` チャンク付き）で出力します。
* 出力前に `AudioQuota::validate_sample_rate` / `validate_channels` / `validate_wav_bytes` およびオーバーフロー検査を完了します。
* `encode_synth_wav_*` は 512 サンプル固定スタックバッファでチャンク描画して逐次書き出します。
* `write_*_file` の書き込み失敗時は `AudioErrorKind::IoError` を返します。

## 関数一覧

| 関数 | Feature 条件 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_synth_wav_pcm16` | 常時有効 | `Result<Vec<u8>, AudioError>` | `SynthSource` を 16-bit LPCM WAVE へ符号化 | [例](../../examples/synth/SynthWavExport.md#encode_synth_wav_pcm16) |
| `encode_synth_wav_f32` | 常時有効 | `Result<Vec<u8>, AudioError>` | `SynthSource` を 32-bit IEEE Float WAVE へ符号化 | [例](../../examples/synth/SynthWavExport.md#encode_synth_wav_f32) |
| `write_synth_wav_pcm16_file` | `fs` | `Result<(), AudioError>` | `SynthSource` を 16-bit LPCM WAVE ファイルへ書き出し | [例](../../examples/synth/SynthWavExport.md#write_synth_wav_pcm16_file) |
| `write_synth_wav_f32_file` | `fs` | `Result<(), AudioError>` | `SynthSource` を 32-bit IEEE Float WAVE ファイルへ書き出し | [例](../../examples/synth/SynthWavExport.md#write_synth_wav_f32_file) |
| `encode_sfx_wav_pcm16` | 常時有効 | `Result<Vec<u8>, AudioError>` | 効果音パッチを 16-bit LPCM WAVE へ符号化 | [例](../../examples/synth/SynthWavExport.md#encode_sfx_wav_pcm16) |
| `encode_sfx_wav_f32` | 常時有効 | `Result<Vec<u8>, AudioError>` | 効果音パッチを 32-bit IEEE Float WAVE へ符号化 | [例](../../examples/synth/SynthWavExport.md#encode_sfx_wav_f32) |
| `write_sfx_wav_pcm16_file` | `fs` | `Result<(), AudioError>` | 効果音パッチを 16-bit LPCM WAVE ファイルへ書き出し | [例](../../examples/synth/SynthWavExport.md#write_sfx_wav_pcm16_file) |
| `write_sfx_wav_f32_file` | `fs` | `Result<(), AudioError>` | 効果音パッチを 32-bit IEEE Float WAVE ファイルへ書き出し | [例](../../examples/synth/SynthWavExport.md#write_sfx_wav_f32_file) |

## 関数詳細

### encode_synth_wav_pcm16

```rust
pub fn encode_synth_wav_pcm16(
    synth: &mut impl SynthSource,
    frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

任意の [`SynthSource`](./types/SynthSource.md) から 16-bit LPCM WAVE バイト列を直接生成します。

### encode_synth_wav_f32

```rust
pub fn encode_synth_wav_f32(
    synth: &mut impl SynthSource,
    frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

任意の [`SynthSource`](./types/SynthSource.md) から 32-bit IEEE Float WAVE バイト列（`fact` チャンク付き）を直接生成します。

### write_synth_wav_pcm16_file

```rust
#[cfg(feature = "fs")]
pub fn write_synth_wav_pcm16_file(
    path: impl AsPath,
    synth: &mut impl SynthSource,
    frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

任意の [`SynthSource`](./types/SynthSource.md) の波形を 16-bit LPCM WAVE ファイルへ書き出します。`AsPath` は `dotrs::System::IO::AsPath` です。

### write_synth_wav_f32_file

```rust
#[cfg(feature = "fs")]
pub fn write_synth_wav_f32_file(
    path: impl AsPath,
    synth: &mut impl SynthSource,
    frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

任意の [`SynthSource`](./types/SynthSource.md) の波形を 32-bit IEEE Float WAVE ファイルへ書き出します。`AsPath` は `dotrs::System::IO::AsPath` です。

### encode_sfx_wav_pcm16

```rust
pub fn encode_sfx_wav_pcm16(
    patch: &SynthPatch,
    sample_rate: u32,
    channels: u16,
    max_frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

ワンショット効果音パッチから 16-bit LPCM WAVE バイト列を生成します。

### encode_sfx_wav_f32

```rust
pub fn encode_sfx_wav_f32(
    patch: &SynthPatch,
    sample_rate: u32,
    channels: u16,
    max_frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

ワンショット効果音パッチから 32-bit IEEE Float WAVE バイト列を生成します。

### write_sfx_wav_pcm16_file

```rust
#[cfg(feature = "fs")]
pub fn write_sfx_wav_pcm16_file(
    path: impl AsPath,
    patch: &SynthPatch,
    sample_rate: u32,
    channels: u16,
    max_frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

ワンショット効果音パッチを 16-bit LPCM WAVE ファイルへ書き出します。`AsPath` は `dotrs::System::IO::AsPath` です。

### write_sfx_wav_f32_file

```rust
#[cfg(feature = "fs")]
pub fn write_sfx_wav_f32_file(
    path: impl AsPath,
    patch: &SynthPatch,
    sample_rate: u32,
    channels: u16,
    max_frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

ワンショット効果音パッチを 32-bit IEEE Float WAVE ファイルへ書き出します。`AsPath` は `dotrs::System::IO::AsPath` です。

## 関連項目

* [`CoreWavExport`](../core/CoreWavExport.md) / [`AudioQuota`](../core/AudioQuota.md) / [`AudioError`](../core/types/AudioError.md) / [`SynthSource`](./types/SynthSource.md) / [`SfxGenerator`](./SfxGenerator.md)
