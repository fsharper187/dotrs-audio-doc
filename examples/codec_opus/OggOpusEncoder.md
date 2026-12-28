[サンプル集トップ](../index.md) > [codec_opus](./index.md) > OggOpusEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_opus/OggOpusEncoder.md)

# OggOpusEncoder コード例

各セクションは [OggOpusEncoder 仕様](../../docs/codec_opus/OggOpusEncoder.md) の同名メソッド見出しに対応します。

## create

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#create)

```rust
use dotrs_audio_codec::{
    AudioEncoder, CodecQuota, OggOpusEncodeOptions, OggOpusEncoder, OpusEncodeOptions, VecWriter,
};

fn example_create() {
    let quota = CodecQuota::new();
    let pkt_opts = OpusEncodeOptions::new().with_bitrate_bps(64_000);
    let opts = OggOpusEncodeOptions::new()
        .with_packet_options(pkt_opts)
        .with_vendor("dotrs-audio-demo");
    let mut writer = VecWriter::new(quota.max_memory_encode_bytes());
    let Ok(mut enc) = OggOpusEncoder::create(&mut writer, 48_000, 1, opts, quota) else {
        return;
    };
    let _ = enc.finalize();
}
```

## create_default

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#create_default)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_create_default() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 2, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let _ = enc.finalize();
}
```

## opus_head

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#opus_head)

```rust
use dotrs_audio_codec::{OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_opus_head() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let _pre_skip = enc.opus_head().pre_skip;
}
```

## opus_tags

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#opus_tags)

```rust
use dotrs_audio_codec::{OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_opus_tags() {
    let opts = OggOpusEncodeOptions::new().with_comment("TITLE", "Demo");
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(enc) = OggOpusEncoder::create_default(&mut writer, 48_000, 1, opts) else {
        return;
    };
    let _title = enc.opus_tags().get_first("TITLE");
}
```

## into_inner

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#into_inner)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_into_inner() {
    let writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    if enc.finalize().is_err() {
        return;
    }
    let _ogg_bytes = enc.into_inner().into_vec();
}
```

## stream_info

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#stream_info)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_stream_info() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(enc) =
        OggOpusEncoder::create_default(&mut writer, 44_100, 2, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let _out_rate = enc.stream_info().sample_rate;
}
```

## written_frames

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#written_frames)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_written_frames() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let pcm = [0.0f32; 960];
    if enc.encode_frames_f32(&pcm).is_err() {
        return;
    }
    let _written = enc.written_frames();
}
```

## is_finalized

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#is_finalized)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_is_finalized() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let _before = enc.is_finalized();
    if enc.finalize().is_err() {
        return;
    }
    let _after = enc.is_finalized();
}
```

## encode_frames_f32

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#encode_frames_f32)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_encode_f32() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let pcm = [0.0f32; 960];
    let _ = enc.encode_frames_f32(&pcm);
    let _ = enc.finalize();
}
```

## encode_frames_i16

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#encode_frames_i16)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_encode_i16() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let pcm = [0i16; 960];
    let _ = enc.encode_frames_i16(&pcm);
    let _ = enc.finalize();
}
```

## encode_frames_i32

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#encode_frames_i32)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_encode_i32() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let pcm = [0i32; 960];
    let _ = enc.encode_frames_i32(&pcm);
    let _ = enc.finalize();
}
```

## encode_frames_f64

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#encode_frames_f64)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_encode_f64() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let pcm = [0.0f64; 960];
    let _ = enc.encode_frames_f64(&pcm);
    let _ = enc.finalize();
}
```

## encode_silence_frames

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#encode_silence_frames)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_encode_silence() {
    let mut writer = VecWriter::new(1024 * 1024);
    let Ok(mut enc) =
        OggOpusEncoder::create_default(&mut writer, 48_000, 2, OggOpusEncodeOptions::new())
    else {
        return;
    };
    let _ = enc.encode_silence_frames(960);
    let _ = enc.finalize();
}
```

## finalize

[仕様を見る](../../docs/codec_opus/OggOpusEncoder.md#finalize)

```rust
use dotrs_audio_codec::{AudioEncoder, OggOpusEncodeOptions, OggOpusEncoder, VecWriter};

fn example_finalize() {
    let mut writer = VecWriter::new(1024 * 1024);
    {
        let Ok(mut enc) =
            OggOpusEncoder::create_default(&mut writer, 48_000, 1, OggOpusEncodeOptions::new())
        else {
            return;
        };
        let pcm = [0.0f32; 960];
        if enc.encode_frames_f32(&pcm).is_err() {
            return;
        }
        let Ok(info) = enc.finalize() else {
            return;
        };
        let _frames = info.total_frames;
    }
    let _ogg_bytes = writer.into_vec();
}
```
