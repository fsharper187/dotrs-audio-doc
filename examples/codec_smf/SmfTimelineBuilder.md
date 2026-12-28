[サンプル集トップ](../index.md) > [codec_smf](./index.md) > SmfTimelineBuilder ｜ [仕様リファレンスへ戻る](../../docs/codec_smf/SmfTimelineBuilder.md)

# `SmfTimelineBuilder` コード例

## build_smf_timeline

[仕様へ戻る](../../docs/codec_smf/SmfTimelineBuilder.md#build_smf_timeline)

```rust
use dotrs_audio::codec::{CodecQuota, SmfFile, SmfTimeline, build_smf_timeline};

pub fn compile_timeline(smf: &SmfFile) -> Option<SmfTimeline> {
    let quota = CodecQuota::new();
    build_smf_timeline(smf, 48_000, &quota).ok()
}
```

## smf_tick_to_frame_single_tempo

[仕様へ戻る](../../docs/codec_smf/SmfTimelineBuilder.md#smf_tick_to_frame_single_tempo)

```rust
use dotrs_audio::codec::{
    SMF_DEFAULT_TEMPO_US_PER_QN, SmfTimeDivision, smf_tick_to_frame_single_tempo,
};

pub fn convert_quarter_notes_to_frame() -> Option<u64> {
    let div = SmfTimeDivision::TicksPerQuarter(480);
    smf_tick_to_frame_single_tempo(div, 960, SMF_DEFAULT_TEMPO_US_PER_QN, 48_000).ok()
}
```
