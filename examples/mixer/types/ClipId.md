[サンプル集トップ](../../index.md) > [mixer](../index.md) > ClipId ｜ [仕様リファレンスへ戻る](../../../docs/mixer/types/ClipId.md)

# ClipId コード例

## new

[仕様を見る](../../../docs/mixer/types/ClipId.md#new)

```rust
use dotrs_audio::ClipId;

pub const UI_CLICK_CLIP: ClipId = ClipId::new(0);
```

## index

[仕様を見る](../../../docs/mixer/types/ClipId.md#index)

```rust
use dotrs_audio::ClipId;

pub const fn clip_slot_index(id: ClipId) -> usize {
    id.index()
}
```

## raw

[仕様を見る](../../../docs/mixer/types/ClipId.md#raw)

```rust
use dotrs_audio::ClipId;

pub const fn clip_raw_id(id: ClipId) -> u16 {
    id.raw()
}
```
