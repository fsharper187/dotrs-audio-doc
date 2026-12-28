[サンプル集トップ](../index.md) > [codec_qoa](./index.md) > QoaEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_qoa/QoaEncoder.md)

# QoaEncoder コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## create

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#create)

```rust
use dotrs_audio::codec::{CodecResult, QoaEncodeOptions, QoaEncoder, VecWriter};

// 48kHz ステレオの静的ヘッダモード QOA エンコーダを作成する
pub fn create_qoa(writer: VecWriter) -> CodecResult<QoaEncoder<VecWriter>> {
    let options = QoaEncodeOptions::new(48_000, 2);
    QoaEncoder::create(writer, &options)
}
```

## into_inner

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#into_inner)

```rust
use dotrs_audio::codec::QoaEncoder;

// エンコーダを消費して内部ライターを取り出す
pub fn finish_writer<W>(encoder: QoaEncoder<W>) -> W {
    encoder.into_inner()
}
```

## stream_info

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#stream_info)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecSeek, CodecWrite, QoaEncoder};

// 出力ストリームのサンプルレートとチャンネル数を取得する
pub fn qoa_encoder_format<W: CodecWrite + CodecSeek>(encoder: &QoaEncoder<W>) -> (u32, u16) {
    let info = encoder.stream_info();
    (info.sample_rate, info.channels)
}
```

## written_frames

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#written_frames)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecSeek, CodecWrite, QoaEncoder};

// 書き込み済み総フレーム数を取得する
pub fn qoa_written<W: CodecWrite + CodecSeek>(encoder: &QoaEncoder<W>) -> u64 {
    encoder.written_frames()
}
```

## is_finalized

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#is_finalized)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecSeek, CodecWrite, QoaEncoder};

// 確定済みか確認する
pub fn qoa_is_finalized<W: CodecWrite + CodecSeek>(encoder: &QoaEncoder<W>) -> bool {
    encoder.is_finalized()
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#encode_frames_f32)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult, CodecSeek, CodecWrite, QoaEncoder};

// f32 サンプル列を i16 変換して符号化する
pub fn qoa_write_f32<W: CodecWrite + CodecSeek>(
    encoder: &mut QoaEncoder<W>,
    samples: &[f32],
) -> CodecResult<usize> {
    encoder.encode_frames_f32(samples)
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#encode_frames_i16)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult, CodecSeek, CodecWrite, QoaEncoder};

// i16 サンプル列を符号化する
pub fn qoa_write_i16<W: CodecWrite + CodecSeek>(
    encoder: &mut QoaEncoder<W>,
    samples: &[i16],
) -> CodecResult<usize> {
    encoder.encode_frames_i16(samples)
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#encode_frames_i32)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult, CodecSeek, CodecWrite, QoaEncoder};

// 左詰め i32 サンプル列を i16 変換して符号化する
pub fn qoa_write_i32<W: CodecWrite + CodecSeek>(
    encoder: &mut QoaEncoder<W>,
    samples: &[i32],
) -> CodecResult<usize> {
    encoder.encode_frames_i32(samples)
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#encode_frames_f64)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult, CodecSeek, CodecWrite, QoaEncoder};

// f64 サンプル列を i16 変換して符号化する
pub fn qoa_write_f64<W: CodecWrite + CodecSeek>(
    encoder: &mut QoaEncoder<W>,
    samples: &[f64],
) -> CodecResult<usize> {
    encoder.encode_frames_f64(samples)
}
```

## encode_silence_frames

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#encode_silence_frames)

```rust
use dotrs_audio::codec::{AudioEncoder, CodecResult, CodecSeek, CodecWrite, QoaEncoder};

// 指定フレーム数の無音を書き込む
pub fn qoa_write_silence<W: CodecWrite + CodecSeek>(
    encoder: &mut QoaEncoder<W>,
    frames: u64,
) -> CodecResult<u64> {
    encoder.encode_silence_frames(frames)
}
```

## finalize

[仕様を見る](../../docs/codec_qoa/QoaEncoder.md#finalize)

```rust
extern crate alloc;

use alloc::vec::Vec;
use dotrs_audio::codec::{
    AudioEncoder, AudioStreamInfo, CodecResult, QoaEncodeOptions, QoaEncoder, VecWriter,
};

// QOA データを符号化して確定し、バイト列を取り出す
pub fn encode_and_finalize_qoa(samples: &[i16]) -> CodecResult<(AudioStreamInfo, Vec<u8>)> {
    let options = QoaEncodeOptions::new(44_100, 1);
    let writer = VecWriter::new(options.quota().max_memory_encode_bytes());
    let mut encoder = QoaEncoder::create(writer, &options)?;
    let _ = encoder.encode_frames_i16(samples)?;
    let info = encoder.finalize()?;
    Ok((info, encoder.into_inner().into_vec()))
}
```
