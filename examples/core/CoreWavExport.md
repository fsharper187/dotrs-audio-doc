[サンプル集トップ](../index.md) > [core](./index.md) > CoreWavExport ｜ [仕様リファレンスへ戻る](../../docs/core/CoreWavExport.md)

# CoreWavExport コード例

## encode_wav_pcm16

[仕様を見る](../../docs/core/CoreWavExport.md#encode_wav_pcm16)

```rust
use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioQuota, encode_wav_pcm16};

pub fn build_pcm16_wav() -> Result<Vec<u8>, AudioError> {
    let samples = [0i16, 0, 16_384, -16_384];
    let quota = AudioQuota::new();
    encode_wav_pcm16(&samples, 48_000, 2, &quota)
}
```

## encode_wav_pcm16_from_f32

[仕様を見る](../../docs/core/CoreWavExport.md#encode_wav_pcm16_from_f32)

```rust
use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioQuota, encode_wav_pcm16_from_f32};

pub fn build_pcm16_wav_from_f32() -> Result<Vec<u8>, AudioError> {
    let samples = [0.0f32, 0.5, -0.5, f32::NAN];
    let quota = AudioQuota::new();
    encode_wav_pcm16_from_f32(&samples, 48_000, 2, &quota)
}
```

## encode_wav_f32

[仕様を見る](../../docs/core/CoreWavExport.md#encode_wav_f32)

32-bit IEEE Float（`fact` チャンク付き・ヘッダ 58 バイト）を生成する例です。

```rust
use alloc::vec::Vec;
use dotrs_audio::{AudioError, AudioQuota, encode_wav_f32};

pub fn build_f32_wav() -> Result<Vec<u8>, AudioError> {
    let samples = [0.25f32, -0.25, 1.5, f32::INFINITY];
    let quota = AudioQuota::new();
    encode_wav_f32(&samples, 48_000, 2, &quota)
}
```

## write_wav_pcm16_file

[仕様を見る](../../docs/core/CoreWavExport.md#write_wav_pcm16_file)

`fs` Feature 有効時に、`dotrs::System::IO::AsPath` 経由でファイルへ書き出す例です。

```rust
#[cfg(feature = "fs")]
pub fn save_pcm16_wav(
    path: impl dotrs::System::IO::AsPath,
    samples: &[i16],
) -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::write_wav_pcm16_file(path, samples, 48_000, 2, &quota)
}
```

## write_wav_pcm16_from_f32_file

[仕様を見る](../../docs/core/CoreWavExport.md#write_wav_pcm16_from_f32_file)

`fs` Feature 有効時に、`f32` サンプル列を量子化して 16-bit LPCM WAVE ファイルへ書き出す例です。

```rust
#[cfg(feature = "fs")]
pub fn save_pcm16_wav_from_f32(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::write_wav_pcm16_from_f32_file(path, samples, 48_000, 2, &quota)
}
```

## write_wav_f32_file

[仕様を見る](../../docs/core/CoreWavExport.md#write_wav_f32_file)

`fs` Feature 有効時に、32-bit IEEE Float WAVE ファイルへ書き出す例です。

```rust
#[cfg(feature = "fs")]
pub fn save_f32_wav(
    path: impl dotrs::System::IO::AsPath,
    samples: &[f32],
) -> Result<(), dotrs_audio::AudioError> {
    let quota = dotrs_audio::AudioQuota::new();
    dotrs_audio::write_wav_f32_file(path, samples, 48_000, 2, &quota)
}
```
