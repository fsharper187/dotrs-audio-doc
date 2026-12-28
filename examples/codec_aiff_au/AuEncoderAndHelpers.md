[サンプル集トップ](../index.md) > [codec_aiff_au](./index.md) > AuEncoderAndHelpers ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md)

# AuEncoderAndHelpers コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## create

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#create)

```rust
extern crate alloc;

use alloc::boxed::Box;
use dotrs_audio::codec::{
    AuEncodeOptions, AuEncoder, AuSampleEncoding, CodecResult, CodecWriteSeek, VecWriter,
};

// アノテーション付き AU / SND エンコーダを作成する
pub fn create_au_encoder(writer: &mut VecWriter) -> CodecResult<AuEncoder<'_>> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be)
        .with_annotation("dotrs-audio");
    let boxed: Box<dyn CodecWriteSeek + '_> = Box::new(writer);
    AuEncoder::create(boxed, &options)
}
```

## stream_info

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#stream_info)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder};

// 出力ストリームのサンプルレートとチャンネル数を取得する
pub fn au_encoder_format(encoder: &AuEncoder<'_>) -> (u32, u16) {
    let info = encoder.stream_info();
    (info.sample_rate, info.channels)
}
```

## written_frames

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#written_frames)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder};

// 書き込み済み総フレーム数を取得する
pub fn au_written(encoder: &AuEncoder<'_>) -> u64 {
    encoder.written_frames()
}
```

## is_finalized

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#is_finalized)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder};

// 確定済みか確認する
pub fn au_is_finalized(encoder: &AuEncoder<'_>) -> bool {
    encoder.is_finalized()
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_f32)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder, CodecResult};

// f32 サンプル列を AU / SND ストリームへ書き込む
pub fn au_write_f32(encoder: &mut AuEncoder<'_>, samples: &[f32]) -> CodecResult<usize> {
    encoder.encode_frames_f32(samples)
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_i16)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder, CodecResult};

// i16 サンプル列を AU / SND ストリームへ書き込む
pub fn au_write_i16(encoder: &mut AuEncoder<'_>, samples: &[i16]) -> CodecResult<usize> {
    encoder.encode_frames_i16(samples)
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_i32)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder, CodecResult};

// 左詰め i32 サンプル列を AU / SND ストリームへ書き込む
pub fn au_write_i32(encoder: &mut AuEncoder<'_>, samples: &[i32]) -> CodecResult<usize> {
    encoder.encode_frames_i32(samples)
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_frames_f64)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder, CodecResult};

// f64 サンプル列を AU / SND ストリームへ書き込む
pub fn au_write_f64(encoder: &mut AuEncoder<'_>, samples: &[f64]) -> CodecResult<usize> {
    encoder.encode_frames_f64(samples)
}
```

## encode_silence_frames

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_silence_frames)

```rust
use dotrs_audio::codec::{AuEncoder, AudioEncoder, CodecResult};

// 指定フレーム数の無音を高速書き込みする
pub fn au_write_silence(encoder: &mut AuEncoder<'_>, frames: u64) -> CodecResult<u64> {
    encoder.encode_silence_frames(frames)
}
```

## finalize

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#finalize)

```rust
extern crate alloc;

use alloc::boxed::Box;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AuEncodeOptions, AuEncoder, AuSampleEncoding, AudioEncoder, AudioStreamInfo, CodecResult,
    CodecWriteSeek, VecWriter,
};

// AU / SND データを書き出して data_size ヘッダを確定させる
pub fn encode_and_finalize_au(samples: &[i16]) -> CodecResult<(AudioStreamInfo, Vec<u8>)> {
    let options = AuEncodeOptions::new(16_000, 1, AuSampleEncoding::G711MuLaw);
    let mut writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let info = {
        let boxed: Box<dyn CodecWriteSeek + '_> = Box::new(&mut writer);
        let mut encoder = AuEncoder::create(boxed, &options)?;
        let _ = encoder.encode_frames_i16(samples)?;
        encoder.finalize()?
    };
    Ok((info, writer.into_vec()))
}
```

## encode_au_bytes_f32

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_f32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, encode_au_bytes_f32};

// f32 波形を IEEE Float32 BE AU バイト列へ一括エンコードする
pub fn to_au_f32(samples: &[f32]) -> CodecResult<Vec<u8>> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::IeeeFloat32Be);
    encode_au_bytes_f32(samples, &options)
}
```

## encode_au_bytes_f64

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_f64)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, encode_au_bytes_f64};

// f64 波形を IEEE Float64 BE AU バイト列へ一括エンコードする
pub fn to_au_f64(samples: &[f64]) -> CodecResult<Vec<u8>> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::IeeeFloat64Be);
    encode_au_bytes_f64(samples, &options)
}
```

## encode_au_bytes_i16

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_i16)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, encode_au_bytes_i16};

// i16 波形を 16-bit BE AU バイト列へ一括エンコードする
pub fn to_au_i16(samples: &[i16]) -> CodecResult<Vec<u8>> {
    let options = AuEncodeOptions::new(44_100, 1, AuSampleEncoding::LpcmI16Be);
    encode_au_bytes_i16(samples, &options)
}
```

## encode_au_bytes_i32

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_i32)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, encode_au_bytes_i32};

// 左詰め i32 波形を 24-bit BE AU バイト列へ一括エンコードする
pub fn to_au_i24(samples: &[i32]) -> CodecResult<Vec<u8>> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI24Be);
    encode_au_bytes_i32(samples, &options)
}
```

## write_au_file_f32

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_f32)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, write_au_file_f32};

// f32 波形を AU ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_au_f32(path: impl AsPath, samples: &[f32]) -> CodecResult<()> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::IeeeFloat32Be);
    write_au_file_f32(path, samples, &options)
}
```

## write_au_file_f64

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_f64)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, write_au_file_f64};

// f64 波形を AU ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_au_f64(path: impl AsPath, samples: &[f64]) -> CodecResult<()> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::IeeeFloat64Be);
    write_au_file_f64(path, samples, &options)
}
```

## write_au_file_i16

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_i16)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, write_au_file_i16};

// i16 波形を AU ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_au_i16(path: impl AsPath, samples: &[i16]) -> CodecResult<()> {
    let options = AuEncodeOptions::new(44_100, 1, AuSampleEncoding::LpcmI16Be);
    write_au_file_i16(path, samples, &options)
}
```

## write_au_file_i32

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_i32)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecResult, write_au_file_i32};

// 左詰め i32 波形を AU ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn save_au_i32(path: impl AsPath, samples: &[i32]) -> CodecResult<()> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI32Be);
    write_au_file_i32(path, samples, &options)
}
```

## encode_au_bytes_with_options

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#encode_au_bytes_with_options)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, encode_au_bytes_with_options};

// AudioError 返却ブリッジで f32 波形を AU バイト列へ符号化する
pub fn bridge_encode_au(samples: &[f32]) -> Result<Vec<u8>, AudioError> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be);
    encode_au_bytes_with_options(samples, &options)
}
```

## write_au_file_with_options

[仕様を見る](../../docs/codec_aiff_au/AuEncoderAndHelpers.md#write_au_file_with_options)

```rust
use dotrs::System::IO::AsPath;
use dotrs_audio::AudioError;
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, write_au_file_with_options};

// AudioError 返却ブリッジで f32 波形を AU ファイルへ書き出す（要 fs Feature）
#[cfg(feature = "fs")]
pub fn bridge_write_au(path: impl AsPath, samples: &[f32]) -> Result<(), AudioError> {
    let options = AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be);
    write_au_file_with_options(path, samples, &options)
}
```
