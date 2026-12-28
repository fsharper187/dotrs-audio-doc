[サンプル集トップ](../index.md) > [codec_aiff_au](./index.md) > AuDecoder ｜ [仕様リファレンスへ戻る](../../docs/codec_aiff_au/AuDecoder.md)

# AuDecoder コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## au_magic

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#au_magic)

```rust
use dotrs_audio::codec::AU_MAGIC;

// 先頭 4 バイトが AU / SND マジック値 ".snd" と一致するか判定する
pub const fn is_au_magic(header: [u8; 4]) -> bool {
    u32::from_be_bytes(header) == AU_MAGIC
}
```

## au_header_min_bytes

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#au_header_min_bytes)

```rust
use dotrs_audio::codec::AU_HEADER_MIN_BYTES;

// data_offset が最小ヘッダ長以上か確認する
pub const fn has_valid_offset(data_offset: u32) -> bool {
    data_offset >= AU_HEADER_MIN_BYTES
}
```

## au_unknown_size

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#au_unknown_size)

```rust
use dotrs_audio::codec::AU_UNKNOWN_SIZE;

// data_size フィールドが長さ未定ストリームを表すか判定する
pub const fn is_unknown_length(raw_data_size: u32) -> bool {
    raw_data_size == AU_UNKNOWN_SIZE
}
```

## open

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#open)

```rust
extern crate alloc;

use alloc::boxed::Box;
use dotrs_audio::codec::{AuDecoder, CodecQuota, CodecReadSeek, CodecResult, SliceReader};

// バイト列から AU / SND デコーダを開く
pub fn open_au(bytes: &[u8]) -> CodecResult<AuDecoder<'_>> {
    let quota = CodecQuota::new();
    let reader: Box<dyn CodecReadSeek + '_> = Box::new(SliceReader::new(bytes));
    AuDecoder::open(reader, &quota)
}
```

## annotation_bytes

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#annotation_bytes)

```rust
use dotrs_audio::codec::AuDecoder;

// 末尾 NUL パディング除去済みのアノテーションバイト列を取得する
pub fn read_annot_bytes(decoder: &AuDecoder<'_>) -> &[u8] {
    decoder.annotation_bytes()
}
```

## annotation_str

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#annotation_str)

```rust
use dotrs_audio::codec::AuDecoder;

// アノテーションを UTF-8 文字列として取得する（非 UTF-8 時は None）
pub fn read_annot_str(decoder: &AuDecoder<'_>) -> Option<&str> {
    decoder.annotation_str()
}
```

## au_encoding

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#au_encoding)

```rust
use dotrs_audio::codec::{AuDecoder, AuSampleEncoding};

// AU 固有のサンプル符号化種別を取得する
pub const fn get_au_encoding(decoder: &AuDecoder<'_>) -> AuSampleEncoding {
    decoder.au_encoding()
}
```

## raw_data_size

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#raw_data_size)

```rust
use dotrs_audio::codec::AuDecoder;

// ヘッダの生の data_size フィールド値を取得する
pub const fn get_raw_data_size(decoder: &AuDecoder<'_>) -> u32 {
    decoder.raw_data_size()
}
```

## stream_info

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#stream_info)

```rust
use dotrs_audio::codec::{AuDecoder, AudioDecoder};

// ストリームのサンプルレートとチャンネル数を取得する
pub fn read_au_format(decoder: &AuDecoder<'_>) -> (u32, u16) {
    let info = decoder.stream_info();
    (info.sample_rate, info.channels)
}
```

## position_frames

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#position_frames)

```rust
use dotrs_audio::codec::{AuDecoder, AudioDecoder};

// 現在のデコード位置（フレーム単位）を取得する
pub fn current_au_pos(decoder: &AuDecoder<'_>) -> u64 {
    decoder.position_frames()
}
```

## remaining_frames

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#remaining_frames)

```rust
use dotrs_audio::codec::{AuDecoder, AudioDecoder};

// 残りフレーム数を取得する（長さ未定かつ stream_len 不明時は None）
pub fn left_au_frames(decoder: &AuDecoder<'_>) -> Option<u64> {
    decoder.remaining_frames()
}
```

## is_finished

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#is_finished)

```rust
use dotrs_audio::codec::{AuDecoder, AudioDecoder};

// 終端到達済みか判定する
pub fn au_done(decoder: &AuDecoder<'_>) -> bool {
    decoder.is_finished()
}
```

## decode_frames_f32

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#decode_frames_f32)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AuDecoder, AudioDecoder, CodecResult};

// インターリーブ f32 バッファへ 256 フレーム復号する
pub fn read_au_f32(decoder: &mut AuDecoder<'_>) -> CodecResult<(usize, Vec<f32>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f32; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_f32(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_i16

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#decode_frames_i16)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AuDecoder, AudioDecoder, CodecResult};

// インターリーブ i16 バッファへ 256 フレーム復号する
pub fn read_au_i16(decoder: &mut AuDecoder<'_>) -> CodecResult<(usize, Vec<i16>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0i16; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_i16(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_i32

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#decode_frames_i32)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AuDecoder, AudioDecoder, CodecResult};

// インターリーブ左詰め i32 バッファへ 256 フレーム復号する
pub fn read_au_i32(decoder: &mut AuDecoder<'_>) -> CodecResult<(usize, Vec<i32>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0i32; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_i32(&mut buf)?;
    Ok((frames, buf))
}
```

## decode_frames_f64

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#decode_frames_f64)

```rust
extern crate alloc;

use alloc::vec;
use alloc::vec::Vec;
use dotrs_audio::codec::{AuDecoder, AudioDecoder, CodecResult};

// インターリーブ f64 バッファへ 256 フレーム復号する
pub fn read_au_f64(decoder: &mut AuDecoder<'_>) -> CodecResult<(usize, Vec<f64>)> {
    let channels = decoder.stream_info().channels as usize;
    let mut buf = vec![0.0f64; 256usize.saturating_mul(channels)];
    let frames = decoder.decode_frames_f64(&mut buf)?;
    Ok((frames, buf))
}
```

## seek_to_frame

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#seek_to_frame)

```rust
use dotrs_audio::codec::{AuDecoder, AudioDecoder, CodecResult};

// 指定フレームへシークする
pub fn seek_au(decoder: &mut AuDecoder<'_>, frame: u64) -> CodecResult<u64> {
    decoder.seek_to_frame(frame)
}
```

## reset

[仕様を見る](../../docs/codec_aiff_au/AuDecoder.md#reset)

```rust
use dotrs_audio::codec::{AuDecoder, AudioDecoder, CodecResult};

// デコーダを先頭フレーム 0 へ巻き戻す
pub fn rewind_au(decoder: &mut AuDecoder<'_>) -> CodecResult<()> {
    decoder.reset()
}
```
