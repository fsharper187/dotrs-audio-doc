[サンプル集トップ](../index.md) > [codec_aiff_au](./index.md) > AiffDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/AiffDecoder.md)

# AiffDecoder コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## open

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#open)

```rust
extern crate alloc;

use alloc::boxed::Box;
use dotrs_audio::codec::{AiffDecoder, CodecQuota, CodecReadSeek, CodecResult, SliceReader};

// バイト列から AIFF / AIFF-C デコーダを開く
pub fn open_aiff(bytes: &[u8]) -> CodecResult<AiffDecoder<'_>> {
    let quota = CodecQuota::new();
    let reader: Box<dyn CodecReadSeek + '_> = Box::new(SliceReader::new(bytes));
    AiffDecoder::open(reader, &quota)
}
```

## aiff_encoding

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#aiff_encoding)

```rust
use dotrs_audio::codec::{AiffDecoder, AiffSampleEncoding};

// 検出された AIFF / AIFF-C 固有のサンプル符号化形式を取得する
pub const fn get_encoding(decoder: &AiffDecoder<'_>) -> AiffSampleEncoding {
    decoder.aiff_encoding()
}
```

## compression_type

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#compression_type)

```rust
use dotrs_audio::codec::AiffDecoder;

// AIFC の圧縮タイプ FourCC（標準 AIFF では None）を取得する
pub const fn get_fourcc(decoder: &AiffDecoder<'_>) -> Option<[u8; 4]> {
    decoder.compression_type()
}
```

## fver_version

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#fver_version)

```rust
use dotrs_audio::codec::AiffDecoder;

// FVER チャンクが存在する場合のバージョン値を取得する
pub const fn get_fver(decoder: &AiffDecoder<'_>) -> Option<u32> {
    decoder.fver_version()
}
```

## ssnd_offset

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#ssnd_offset)

```rust
use dotrs_audio::codec::AiffDecoder;

// SSND チャンクの offset フィールド値を取得する
pub const fn get_ssnd_offset(decoder: &AiffDecoder<'_>) -> u32 {
    decoder.ssnd_offset()
}
```

## ssnd_block_size

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#ssnd_block_size)

```rust
use dotrs_audio::codec::AiffDecoder;

// SSND チャンクの blockSize フィールド値を取得する
pub const fn get_ssnd_block_size(decoder: &AiffDecoder<'_>) -> u32 {
    decoder.ssnd_block_size()
}
```

## stream_info

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#stream_info)

```rust
use dotrs_audio::codec::{AiffDecoder, AudioDecoder};

// ストリームのサンプルレートとチャンネル数を取得する
pub fn read_format(decoder: &AiffDecoder<'_>) -> (u32, u16) {
    let info = decoder.stream_info();
    (info.sample_rate, info.channels)
}
```

## position_frames

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#position_frames)

```rust
use dotrs_audio::codec::{AiffDecoder, AudioDecoder};

// 現在の再生フレーム位置を取得する
pub fn current_pos(decoder: &AiffDecoder<'_>) -> u64 {
    decoder.position_frames()
}
```

## remaining_frames

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::{AiffDecoder, AudioDecoder};

// 残りフレーム数を取得する（AIFF / AIFF-C では常に Some）
pub fn left_frames(decoder: &AiffDecoder<'_>) -> Option<u64> {
    decoder.remaining_frames()
}
```

## is_finished

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#is_finished)

```rust
use dotrs_audio::codec::{AiffDecoder, AudioDecoder};

// デコードが終端に到達しているか判定する
pub fn done(decoder: &AiffDecoder<'_>) -> bool {
    decoder.is_finished()
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#decode_frames_f32)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AiffDecoder, AudioDecoder, CodecResult};

// インターリーブ f32 バッファへ 256 フレーム復号する
pub fn read_block_f32(decoder: &mut AiffDecoder<'_>) -> CodecResult<(usize, Vec<f32>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f32; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_f32(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#decode_frames_i16)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AiffDecoder, AudioDecoder, CodecResult};

// インターリーブ i16 バッファへ 256 フレーム復号する
pub fn read_block_i16(decoder: &mut AiffDecoder<'_>) -> CodecResult<(usize, Vec<i16>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0i16; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_i16(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#decode_frames_i32)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AiffDecoder, AudioDecoder, CodecResult};

// インターリーブ左詰め i32 バッファへ 256 フレーム復号する
pub fn read_block_i32(decoder: &mut AiffDecoder<'_>) -> CodecResult<(usize, Vec<i32>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_i32(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#decode_frames_f64)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AiffDecoder, AudioDecoder, CodecResult};

// インターリーブ f64 バッファへ 256 フレーム復号する
pub fn read_block_f64(decoder: &mut AiffDecoder<'_>) -> CodecResult<(usize, Vec<f64>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f64; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_f64(&mut buf)?;
    Ok((frames, buf))
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AiffDecoder, AudioDecoder, CodecResult};

// 指定フレームへシークする（ima4 では対象パケットを先読みして位置合わせ）
pub fn seek_sample(decoder: &mut AiffDecoder<'_>, frame: u64) -> CodecResult<u64> {
    decoder.seek_to_frame(frame)
}
```

## reset

[仕様を見る](../../docs/codec_aiff_au/AiffDecoder.md#reset)

```rust
use dotrs_audio::codec::{AiffDecoder, AudioDecoder, CodecResult};

// デコーダを先頭フレーム 0 へ巻き戻す
pub fn rewind(decoder: &mut AiffDecoder<'_>) -> CodecResult<()> {
    decoder.reset()
}
```
