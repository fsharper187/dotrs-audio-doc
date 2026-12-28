[サンプル集トップ](../../index.md) > [codec_vorbis](../index.md) > VorbisDecodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md)

# VorbisDecodeOptions コード例

## new

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#new)

```rust
use dotrs_audio::codec::VorbisDecodeOptions;

pub fn default_opts() -> (bool, bool) {
    let opts = VorbisDecodeOptions::new();
    (opts.allow_chained_streams(), opts.resync_corrupt_pages())
}
```

## with_quota

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, VorbisDecodeOptions};

pub fn set_quota() -> u32 {
    let quota = CodecQuota::new().with_max_sample_rate(96_000);
    let opts = VorbisDecodeOptions::new().with_quota(quota);
    opts.quota().max_sample_rate()
}
```

## with_allow_chained_streams

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#with_allow_chained_streams)

```rust
use dotrs_audio::codec::VorbisDecodeOptions;

pub fn disable_chained() -> bool {
    VorbisDecodeOptions::new()
        .with_allow_chained_streams(false)
        .allow_chained_streams()
}
```

## with_resync_corrupt_pages

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#with_resync_corrupt_pages)

```rust
use dotrs_audio::codec::VorbisDecodeOptions;

pub fn enable_resync() -> bool {
    VorbisDecodeOptions::new()
        .with_resync_corrupt_pages(true)
        .resync_corrupt_pages()
}
```

## quota

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#quota)

```rust
use dotrs_audio::codec::{CodecQuota, VorbisDecodeOptions};

pub fn read_quota(opts: &VorbisDecodeOptions) -> CodecQuota {
    opts.quota()
}
```

## allow_chained_streams

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#allow_chained_streams)

```rust
use dotrs_audio::codec::VorbisDecodeOptions;

pub fn read_allow_chained(opts: &VorbisDecodeOptions) -> bool {
    opts.allow_chained_streams()
}
```

## resync_corrupt_pages

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#resync_corrupt_pages)

```rust
use dotrs_audio::codec::VorbisDecodeOptions;

pub fn read_resync(opts: &VorbisDecodeOptions) -> bool {
    opts.resync_corrupt_pages()
}
```

## vorbisdecodedaudio

[仕様を見る](../../../docs/codec_vorbis/types/VorbisDecodeOptions.md#vorbisdecodedaudio)

```rust
use dotrs_audio::codec::{
    CodecQuota, CodecResult, VorbisDecodedAudio, decode_vorbis_bytes_f32_with_loop,
};

pub fn unpack_decoded(data: &[u8]) -> CodecResult<(u32, Option<u64>, usize)> {
    let quota = CodecQuota::new();
    let decoded: VorbisDecodedAudio<f32> = decode_vorbis_bytes_f32_with_loop(data, &quota)?;
    let (info, loop_info, samples) = decoded;
    Ok((info.sample_rate, loop_info.map(|l| l.start_frame), samples.len()))
}
```
