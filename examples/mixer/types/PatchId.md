[サンプル集トップ](../../index.md) > [mixer](../index.md) > PatchId ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/PatchId.md)

# PatchId コード例

## new

[仕様を見る](../../../docs/mixer/types/PatchId.md#new)

```rust
use dotrs_audio::PatchId;

pub const LASER_PATCH: PatchId = PatchId::new(0);
```

## index

[仕様を見る](../../../docs/mixer/types/PatchId.md#index)

```rust
use dotrs_audio::PatchId;

pub const fn patch_slot_index(id: PatchId) -> usize {
    id.index()
}
```

## raw

[仕様を見る](../../../docs/mixer/types/PatchId.md#raw)

```rust
use dotrs_audio::PatchId;

pub const fn patch_raw_id(id: PatchId) -> u16 {
    id.raw()
}
```
