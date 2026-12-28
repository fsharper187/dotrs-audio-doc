[仕様トップ](../index.md) > [core](./index.md) > CoreWavExport ｜ [この型のコード例一覧へ](../../examples/core/CoreWavExport.md)

# CoreWavExport

外部クレートに依存せず、[`AudioQuota`](./AudioQuota.md) の検証を通した最小非圧縮 RIFF WAVE バイト列の生成およびファイル書き出しを行う自由関数群です。汎用コーデックによるエンコードとは異なり、固定ヘッダ構成で軽量に PCM WAV を出力できます。

- **定義元：** `dotrs-audio-core::wav::{encode_wav_pcm16, encode_wav_pcm16_from_f32, encode_wav_f32, write_wav_pcm16_file, write_wav_pcm16_from_f32_file, write_wav_f32_file}`
- **再エクスポート：** `dotrs_audio::*`（`write_wav_*_file` の 3 関数は `#[cfg(feature = "fs")]`）
- **パス引数型：** `AsPath` は `dotrs::System::IO::AsPath` です。

---

## 公開関数一覧

| 名前 | Feature 条件 | 形式・ヘッダ長 | コード例 |
| :--- | :--- | :--- | :--- |
| `encode_wav_pcm16` | 常時 | 16-bit LPCM（`0x0001`）・44 バイト | [例](../../examples/core/CoreWavExport.md#encode_wav_pcm16) |
| `encode_wav_pcm16_from_f32` | 常時 | 16-bit LPCM（`0x0001`）・44 バイト（`f32` から量子化） | [例](../../examples/core/CoreWavExport.md#encode_wav_pcm16_from_f32) |
| `encode_wav_f32` | 常時 | 32-bit IEEE Float（`0x0003`）・58 バイト（`fact` 付き） | [例](../../examples/core/CoreWavExport.md#encode_wav_f32) |
| `write_wav_pcm16_file` | `#[cfg(feature = "fs")]` | 16-bit LPCM をファイル出力 | [例](../../examples/core/CoreWavExport.md#write_wav_pcm16_file) |
| `write_wav_pcm16_from_f32_file` | `#[cfg(feature = "fs")]` | `f32` から 16-bit LPCM をファイル出力 | [例](../../examples/core/CoreWavExport.md#write_wav_pcm16_from_f32_file) |
| `write_wav_f32_file` | `#[cfg(feature = "fs")]` | 32-bit IEEE Float をファイル出力 | [例](../../examples/core/CoreWavExport.md#write_wav_f32_file) |

---

## 関数詳細

### encode_wav_pcm16

[コード例を見る](../../examples/core/CoreWavExport.md#encode_wav_pcm16)

```rust
pub fn encode_wav_pcm16(
    samples: &[i16],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

16-bit LPCM（形式タグ `0x0001`、`fmt ` チャンク 16 バイト、総ヘッダ 44 バイト）の最小 RIFF WAVE バイト列をリトルエンディアンで生成します。

- **検証・エラー条件：**
  - `sample_rate` / `channels` 検証失敗：`InvalidSampleRate` / `InvalidChannelCount` / `QuotaExceeded`
  - `samples.len() % channels != 0`：`AudioErrorKind::InvalidDataLength`
  - 総バイト数が `quota.max_wav_bytes()` 超過：`AudioErrorKind::QuotaExceeded`
  - `block_align`・`byte_rate`・`data_bytes`・`total_bytes`・`u32`/`u16` 変換の桁あふれ：`AudioErrorKind::ArithmeticOverflow`

### encode_wav_pcm16_from_f32

[コード例を見る](../../examples/core/CoreWavExport.md#encode_wav_pcm16_from_f32)

```rust
pub fn encode_wav_pcm16_from_f32(
    samples: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

各 `f32` サンプルへ [`sample_f32_to_i16`](./PcmFormat.md#sample_f32_to_i16)（安全弁 3＋決定論丸め量子化）を適用し、16-bit LPCM WAVE（総ヘッダ 44 バイト）を生成します。検証・エラー条件は `encode_wav_pcm16` と同一です。

### encode_wav_f32

[コード例を見る](../../examples/core/CoreWavExport.md#encode_wav_f32)

```rust
pub fn encode_wav_f32(
    samples: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

32-bit IEEE Float（形式タグ `0x0003`、`fmt ` チャンク 18 バイト＋拡張サイズ `0`＋`fact` チャンク 4 バイト、総ヘッダ 58 バイト）の RIFF WAVE バイト列を生成します。

- `fact` チャンクにはフレーム数（`samples.len() / channels`）を `u32` として格納します。
- 各サンプルには [`sanitize_sample_f32`](./SampleSanitizer.md#sanitize_sample_f32) を適用してからビット列をリトルエンディアン出力します。
- `frames` が `u32::MAX` を超える場合も `AudioErrorKind::ArithmeticOverflow` を返します。

### write_wav_pcm16_file

[コード例を見る](../../examples/core/CoreWavExport.md#write_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
pub fn write_wav_pcm16_file(
    path: impl AsPath,
    samples: &[i16],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_wav_pcm16` の結果を `dotrs::System::IO::File::write_all_bytes` で `path`（`dotrs::System::IO::AsPath`）へ書き出します。エンコード失敗時はその `AudioError`、ファイル書き込み失敗時は `AudioErrorKind::IoError`（`"WAV ファイルの書き出しに失敗しました"`）を返します。

### write_wav_pcm16_from_f32_file

[コード例を見る](../../examples/core/CoreWavExport.md#write_wav_pcm16_from_f32_file)

```rust
#[cfg(feature = "fs")]
pub fn write_wav_pcm16_from_f32_file(
    path: impl AsPath,
    samples: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_wav_pcm16_from_f32` の結果を `dotrs::System::IO::File::write_all_bytes` で `path`（`dotrs::System::IO::AsPath`）へ書き出します。ファイル書き込み失敗時は `AudioErrorKind::IoError` を返します。

### write_wav_f32_file

[コード例を見る](../../examples/core/CoreWavExport.md#write_wav_f32_file)

```rust
#[cfg(feature = "fs")]
pub fn write_wav_f32_file(
    path: impl AsPath,
    samples: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_wav_f32` の結果を `dotrs::System::IO::File::write_all_bytes` で `path`（`dotrs::System::IO::AsPath`）へ書き出します。ファイル書き込み失敗時は `AudioErrorKind::IoError` を返します。

---

## 関連項目

- [AudioQuota](./AudioQuota.md)
- [PcmFormat](./PcmFormat.md)
- [SampleSanitizer](./SampleSanitizer.md)
- [AudioEncoder](../codec/AudioEncoder.md)（最小非圧縮 WAV 書き出しと汎用エンコーダの使い分け）
