[サンプル集トップ](../../index.md) > [sequencer](../index.md) > SequencerQuota ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/SequencerQuota.md)

# SequencerQuota / quota_to_sequencer_quota コード例

## new

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#new)

```rust
use dotrs_audio::SequencerQuota;

pub const fn default_quota() -> SequencerQuota {
    SequencerQuota::new()
}
```

## with_max_mml_source_bytes

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#with_max_mml_source_bytes)

```rust
use dotrs_audio::SequencerQuota;

pub const fn limit_source_bytes() -> SequencerQuota {
    SequencerQuota::new().with_max_mml_source_bytes(65_536)
}
```

## with_max_sequencer_tracks

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#with_max_sequencer_tracks)

```rust
use dotrs_audio::SequencerQuota;

pub const fn limit_tracks() -> SequencerQuota {
    SequencerQuota::new().with_max_sequencer_tracks(8)
}
```

## with_max_events_per_track

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#with_max_events_per_track)

```rust
use dotrs_audio::SequencerQuota;

pub const fn limit_events() -> SequencerQuota {
    SequencerQuota::new().with_max_events_per_track(16_384)
}
```

## with_max_mml_loop_depth

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#with_max_mml_loop_depth)

```rust
use dotrs_audio::SequencerQuota;

pub const fn limit_loop_depth() -> SequencerQuota {
    SequencerQuota::new().with_max_mml_loop_depth(4)
}
```

## with_max_mml_loop_iterations

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#with_max_mml_loop_iterations)

```rust
use dotrs_audio::SequencerQuota;

pub const fn limit_loop_iterations() -> SequencerQuota {
    SequencerQuota::new().with_max_mml_loop_iterations(64)
}
```

## max_mml_source_bytes

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#max_mml_source_bytes)

```rust
use dotrs_audio::SequencerQuota;

pub const fn read_source_bytes(quota: &SequencerQuota) -> usize {
    quota.max_mml_source_bytes()
}
```

## max_sequencer_tracks

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#max_sequencer_tracks)

```rust
use dotrs_audio::SequencerQuota;

pub const fn read_max_tracks(quota: &SequencerQuota) -> usize {
    quota.max_sequencer_tracks()
}
```

## max_events_per_track

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#max_events_per_track)

```rust
use dotrs_audio::SequencerQuota;

pub const fn read_max_events(quota: &SequencerQuota) -> usize {
    quota.max_events_per_track()
}
```

## max_mml_loop_depth

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#max_mml_loop_depth)

```rust
use dotrs_audio::SequencerQuota;

pub const fn read_max_depth(quota: &SequencerQuota) -> usize {
    quota.max_mml_loop_depth()
}
```

## max_mml_loop_iterations

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#max_mml_loop_iterations)

```rust
use dotrs_audio::SequencerQuota;

pub const fn read_max_iterations(quota: &SequencerQuota) -> u32 {
    quota.max_mml_loop_iterations()
}
```

## quota_to_sequencer_quota

[仕様を見る](../../../docs/sequencer/types/SequencerQuota.md#quota_to_sequencer_quota)

```rust
use dotrs_audio::{AudioQuota, SequencerQuota, quota_to_sequencer_quota};

pub const fn convert_quota(quota: &AudioQuota) -> SequencerQuota {
    quota_to_sequencer_quota(quota)
}
```
