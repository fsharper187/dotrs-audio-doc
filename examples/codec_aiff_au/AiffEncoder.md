[サンプル集トップ](../index.md) > [codec_aiff_au](./index.md) > AiffEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/AiffEncoder.md)

# AiffEncoder コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## aifc_version_1

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#aifc_version_1)

```rust
use dotrs_audio::codec::AIFC_VERSION_1;

// FVER チャンクが AIFCVersion1 と一致するか確認する
pub const fn is_aifc_v1(version: u32) -> bool {
    version == AIFC_VERSION_1
}
```

## ima4_packet_bytes_per_channel

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#ima4_packet_bytes_per_channel)

```rust
use dotrs_audio::codec::IMA4_PACKET_BYTES_PER_CHANNEL;

// 指定チャンネル数の ima4 1 パケットあたりバイト数を計算する
pub const fn ima4_packet_total_bytes(channels: usize) -> Option<usize> {
    channels.checked_mul(IMA4_PACKET_BYTES_PER_CHANNEL)
}
```

## ima4_samples_per_packet

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#ima4_samples_per_packet)

```rust
use dotrs_audio::codec::IMA4_SAMPLES_PER_PACKET;

// 指定フレーム数を格納するために必要な ima4 パケット数を計算する
pub const fn ima4_packet_count(frames: usize) -> usize {
    frames.div_ceil(IMA4_SAMPLES_PER_PACKET)
}
```

## create

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#create)

```rust
extern crate alloc;

use alloc::boxed::Box;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffEncoder, AiffSampleEncoding, CodecResult, CodecWriteSeek, VecWriter,
};

// VecWriter 上に 48kHz ステレオ 16-bit BE AIFF エンコーダを作成する
pub fn create_encoder(writer: &mut VecWriter) -> CodecResult<AiffEncoder<'_>> {
    let options = AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI16Be);
    let boxed: Box<dyn CodecWriteSeek + '_> = Box::new(writer);
    AiffEncoder::create(boxed, &options)
}
```

## stream_info

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#stream_info)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder};

// エンコーダに設定されたチャンネル数とサンプルレートを取得する
pub fn encoder_format(encoder: &AiffEncoder<'_>) -> (u32, u16) {
    let info = encoder.stream_info();
    (info.sample_rate, info.channels)
}
```

## written_frames

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#written_frames)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder};

// これまでに書き込んだ総フレーム数を取得する
pub fn count_written(encoder: &AiffEncoder<'_>) -> u64 {
    encoder.written_frames()
}
```

## is_finalized

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#is_finalized)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder};

// コンテナ確定済みか確認する
pub fn check_finalized(encoder: &AiffEncoder<'_>) -> bool {
    encoder.is_finalized()
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#encode_frames_f32)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder, CodecResult};

// インターリーブ f32 サンプル列を書き込む
pub fn write_f32(encoder: &mut AiffEncoder<'_>, samples: &[f32]) -> CodecResult<usize> {
    encoder.encode_frames_f32(samples)
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#encode_frames_i16)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder, CodecResult};

// インターリーブ i16 サンプル列を書き込む
pub fn write_i16(encoder: &mut AiffEncoder<'_>, samples: &[i16]) -> CodecResult<usize> {
    encoder.encode_frames_i16(samples)
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#encode_frames_i32)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder, CodecResult};

// インターリーブ左詰め i32 サンプル列を書き込む
pub fn write_i32(encoder: &mut AiffEncoder<'_>, samples: &[i32]) -> CodecResult<usize> {
    encoder.encode_frames_i32(samples)
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#encode_frames_f64)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder, CodecResult};

// インターリーブ f64 サンプル列を書き込む
pub fn write_f64(encoder: &mut AiffEncoder<'_>, samples: &[f64]) -> CodecResult<usize> {
    encoder.encode_frames_f64(samples)
}
```

## encode_silence_frames

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#encode_silence_frames)

```rust
use dotrs_audio::codec::{AiffEncoder, AudioEncoder, CodecResult};

// 指定フレーム数の無音を高速挿入する
pub fn write_silence(encoder: &mut AiffEncoder<'_>, frames: u64) -> CodecResult<u64> {
    encoder.encode_silence_frames(frames)
}
```

## finalize

[仕様を見る](../../docs/codec_aiff_au/AiffEncoder.md#finalize)

```rust
extern crate alloc;

use alloc::boxed::Box;
use alloc::vec::Vec;
use dotrs_audio::codec::{
    AiffEncodeOptions, AiffEncoder, AiffSampleEncoding, AudioEncoder, AudioStreamInfo,
    CodecResult, CodecWriteSeek, VecWriter,
};

// AIFF バイト列を最後まで書き出して確定済み情報を返す
pub fn encode_and_finalize(samples: &[i16]) -> CodecResult<(AudioStreamInfo, Vec<u8>)> {
    let options = AiffEncodeOptions::new(44_100, 1, AiffSampleEncoding::LpcmI16Be);
    let mut writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let info = {
        let boxed: Box<dyn CodecWriteSeek + '_> = Box::new(&mut writer);
        let mut encoder = AiffEncoder::create(boxed, &options)?;
        let _ = encoder.encode_frames_i16(samples)?;
        encoder.finalize()?
    };
    Ok((info, writer.into_vec()))
}
```
