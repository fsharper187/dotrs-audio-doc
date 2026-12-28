[サンプル集トップ](../index.md) > [codec_qoa](./index.md) > QoaDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_qoa/QoaDecoder.md)

# QoaDecoder コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## open

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#open)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, QoaDecoder, SliceReader};

// バイト列スライスから QOA デコーダを開く
pub fn open_qoa(bytes: &[u8]) -> CodecResult<QoaDecoder<SliceReader<'_>>> {
    let quota = CodecQuota::new();
    QoaDecoder::open(SliceReader::new(bytes), &quota)
}
```

## is_streaming_header

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#is_streaming_header)

```rust
use dotrs_audio::codec::QoaDecoder;

// ストリーミングヘッダモード（samples == 0）か判定する
pub const fn is_streaming<R>(decoder: &QoaDecoder<R>) -> bool {
    decoder.is_streaming_header()
}
```

## raw_header_samples

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#raw_header_samples)

```rust
use dotrs_audio::codec::QoaDecoder;

// ファイルヘッダの生の samples フィールド値を取得する
pub const fn header_samples<R>(decoder: &QoaDecoder<R>) -> u32 {
    decoder.raw_header_samples()
}
```

## into_inner

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#into_inner)

```rust
use dotrs_audio::codec::QoaDecoder;

// デコーダを消費して内部リーダーを取り出す
pub fn take_reader<R>(decoder: QoaDecoder<R>) -> R {
    decoder.into_inner()
}
```

## stream_info

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#stream_info)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecSeek, QoaDecoder};

// ストリームのサンプルレートとチャンネル数を取得する
pub fn read_qoa_format<R: CodecRead + CodecSeek>(decoder: &QoaDecoder<R>) -> (u32, u16) {
    let info = decoder.stream_info();
    (info.sample_rate, info.channels)
}
```

## position_frames

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#position_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecSeek, QoaDecoder};

// 現在のデコード位置（フレーム単位）を取得する
pub fn current_qoa_pos<R: CodecRead + CodecSeek>(decoder: &QoaDecoder<R>) -> u64 {
    decoder.position_frames()
}
```

## remaining_frames

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecSeek, QoaDecoder};

// 残りフレーム数を取得する（常に Some）
pub fn left_qoa_frames<R: CodecRead + CodecSeek>(decoder: &QoaDecoder<R>) -> Option<u64> {
    decoder.remaining_frames()
}
```

## is_finished

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#is_finished)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecSeek, QoaDecoder};

// 終端到達済みか判定する
pub fn qoa_done<R: CodecRead + CodecSeek>(decoder: &QoaDecoder<R>) -> bool {
    decoder.is_finished()
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#decode_frames_f32)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecResult, CodecSeek, QoaDecoder};

// インターリーブ f32 バッファへ 256 フレーム復号する
pub fn read_qoa_f32<R: CodecRead + CodecSeek>(
    decoder: &mut QoaDecoder<R>,
) -> CodecResult<(usize, Vec<f32>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f32; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_f32(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#decode_frames_i16)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecResult, CodecSeek, QoaDecoder};

// インターリーブ i16 バッファへ 256 フレーム復号する
pub fn read_qoa_i16<R: CodecRead + CodecSeek>(
    decoder: &mut QoaDecoder<R>,
) -> CodecResult<(usize, Vec<i16>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0i16; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_i16(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#decode_frames_i32)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecResult, CodecSeek, QoaDecoder};

// インターリーブ左詰め i32 バッファへ 256 フレーム復号する
pub fn read_qoa_i32<R: CodecRead + CodecSeek>(
    decoder: &mut QoaDecoder<R>,
) -> CodecResult<(usize, Vec<i32>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_i32(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#decode_frames_f64)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecResult, CodecSeek, QoaDecoder};

// インターリーブ f64 バッファへ 256 フレーム復号する
pub fn read_qoa_f64<R: CodecRead + CodecSeek>(
    decoder: &mut QoaDecoder<R>,
) -> CodecResult<(usize, Vec<f64>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f64; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_f64(&mut buf)?;
    Ok((frames, buf))
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecResult, CodecSeek, QoaDecoder};

// フレーム精度で指定位置へシークする
pub fn seek_qoa<R: CodecRead + CodecSeek>(
    decoder: &mut QoaDecoder<R>,
    frame: u64,
) -> CodecResult<u64> {
    decoder.seek_to_frame(frame)
}
```

## reset

[仕様を見る](../../docs/codec_qoa/QoaDecoder.md#reset)

```rust
use dotrs_audio::codec::{AudioDecoder, CodecRead, CodecResult, CodecSeek, QoaDecoder};

// デコーダを先頭フレーム 0 へ巻き戻す
pub fn rewind_qoa<R: CodecRead + CodecSeek>(decoder: &mut QoaDecoder<R>) -> CodecResult<()> {
    decoder.reset()
}
```
