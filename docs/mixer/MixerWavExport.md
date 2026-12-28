[仕様トップ](../index.md) > [mixer](./index.md) > MixerWavExport ｜ [この型のコード例一覧へ](../../examples/mixer/MixerWavExport.md)

# MixerWavExport

[`AudioMixer`](./AudioMixer.md) のレンダリング結果を標準 WAVE フォーマット（16-bit LPCM または `fact` チャンク付き 32-bit IEEE Float）へ決定論的にエンコード・ファイル書き出しする自由関数群です。描画前にサンプルレート・チャンネル数・データ長・総バイト数を [`AudioQuota`](../core/AudioQuota.md) で厳密検証し、512 サンプル単位のスタックバッファで分割レンダリングします。

* **再エクスポート：** `dotrs_audio::encode_mixer_wav_pcm16`, `dotrs_audio::encode_mixer_wav_f32`（`fs` 有効時は `write_mixer_wav_pcm16_file`, `write_mixer_wav_f32_file` も含む。`dotrs_audio::mixer::*` からも参照可能）
* **定義元：** `crates/dotrs-audio/src/mixer/wav_export.rs`
* **必要な Cargo Feature：** `encode_*` は常時有効、`write_*_file` は `#[cfg(feature = "fs")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

## フォーマット仕様

| 関数 | WAVE フォーマット | ヘッダ長 | フォーマットタグ | Feature |
| :--- | :--- | :---: | :---: | :--- |
| `encode_mixer_wav_pcm16` | 16-bit LPCM（`sample_f32_to_i16` 変換） | 44 バイト | `WAVE_FORMAT_PCM = 0x0001` | 常時有効 |
| `encode_mixer_wav_f32` | 32-bit IEEE Float（`fact` チャンク付き） | 58 バイト | `WAVE_FORMAT_IEEE_FLOAT = 0x0003` | 常時有効 |
| `write_mixer_wav_pcm16_file` | 16-bit LPCM ファイル書き出し | 44 バイト | `WAVE_FORMAT_PCM = 0x0001` | `feature = "fs"` |
| `write_mixer_wav_f32_file` | 32-bit IEEE Float ファイル書き出し | 58 バイト | `WAVE_FORMAT_IEEE_FLOAT = 0x0003` | `feature = "fs"` |

> [!NOTE]
> 既存の生 PCM 配列やバッファを WAVE 化したい場合は [`CoreWavExport`](../core/CoreWavExport.md) を利用してください。

## 公開関数

### encode_mixer_wav_pcm16

[コード例を見る](../../examples/mixer/MixerWavExport.md#encode_mixer_wav_pcm16)

```rust
pub fn encode_mixer_wav_pcm16(
    mixer: &mut AudioMixer,
    frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

`mixer` から `frames` フレームをレンダリングし、44 バイトヘッダの 16-bit LPCM WAVE バイト列として返します。

* **エラー条件：** サンプルレート・チャンネル数・総 WAV バイト数が `quota` を超過する場合、または `u32` / `u16` / `usize` 演算がオーバーフローする場合は [`AudioError`](../core/types/AudioError.md) を返します。

### encode_mixer_wav_f32

[コード例を見る](../../examples/mixer/MixerWavExport.md#encode_mixer_wav_f32)

```rust
pub fn encode_mixer_wav_f32(
    mixer: &mut AudioMixer,
    frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

`mixer` から `frames` フレームをレンダリングし、58 バイトヘッダ（`fact` チャンク付き）の 32-bit IEEE Float WAVE バイト列として返します。

### write_mixer_wav_pcm16_file

[コード例を見る](../../examples/mixer/MixerWavExport.md#write_mixer_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
pub fn write_mixer_wav_pcm16_file(
    path: impl AsPath,
    mixer: &mut AudioMixer,
    frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_mixer_wav_pcm16` でエンコードした結果を `dotrs::System::IO::File::write_all_bytes` 経由で `path` へ書き出します。I/O 失敗時は `AudioErrorKind::IoError` を返します。

### write_mixer_wav_f32_file

[コード例を見る](../../examples/mixer/MixerWavExport.md#write_mixer_wav_f32_file)

```rust
#[cfg(feature = "fs")]
pub fn write_mixer_wav_f32_file(
    path: impl AsPath,
    mixer: &mut AudioMixer,
    frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_mixer_wav_f32` でエンコードした結果を `dotrs::System::IO::File::write_all_bytes` 経由で `path` へ書き出します。I/O 失敗時は `AudioErrorKind::IoError` を返します。

## 関連リンク

* [`AudioMixer`](./AudioMixer.md) — 描画元ミキサー
* [`AudioQuota`](../core/AudioQuota.md) — WAV バイト上限・フォーマット検証
* [`CoreWavExport`](../core/CoreWavExport.md) — 既存 PCM データ向けの低水準 WAV 書き出し
