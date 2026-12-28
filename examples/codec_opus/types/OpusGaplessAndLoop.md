[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusGaplessAndLoop ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusGaplessAndLoop.md)

# OpusGaplessAndLoop コード例

各セクションは [OpusGaplessAndLoop 仕様](../../../docs/codec_opus/types/OpusGaplessAndLoop.md) の同名アンカーに対応します。

## empty

[仕様を見る](../../../docs/codec_opus/types/OpusGaplessAndLoop.md#empty)

```rust
use dotrs_audio_codec::OpusGaplessInfo;

fn example_empty() {
    let info = OpusGaplessInfo::empty();
    let _ = (info.pre_skip, info.end_trim_frames, info.valid_pcm_frames);
}
```

## encoder_delay

[仕様を見る](../../../docs/codec_opus/types/OpusGaplessAndLoop.md#encoder_delay)

```rust
use dotrs_audio_codec::OpusGaplessInfo;

fn example_encoder_delay() {
    let info = OpusGaplessInfo {
        pre_skip: 312,
        end_trim_frames: 0,
        valid_pcm_frames: Some(48_000),
    };
    let _delay = info.encoder_delay();
}
```

## resolve_for_total_frames

[仕様を見る](../../../docs/codec_opus/types/OpusGaplessAndLoop.md#resolve_for_total_frames)

```rust
use dotrs_audio_codec::OpusLoopInfo;

fn example_resolve_loop() {
    let info = OpusLoopInfo {
        start_frame: 4_800,
        end_frame: Some(96_000),
        length_frames: Some(91_200),
    };
    if let Some((start, end)) = info.resolve_for_total_frames(120_000) {
        let _len = end.saturating_sub(start);
    }
}
```
