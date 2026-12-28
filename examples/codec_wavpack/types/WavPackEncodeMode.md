[サンプル集トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackEncodeMode ｜ [仕様リファレンスへ戻る](../../../docs/codec_wavpack/types/WavPackEncodeMode.md)

# `WavPackEncodeMode` コード例

## hybrid_bps

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeMode.md#hybrid_bps)

```rust
use dotrs_audio::codec::WavPackEncodeMode;

pub fn make_hybrid_4bps() -> WavPackEncodeMode {
    WavPackEncodeMode::hybrid_bps(4.0, true)
}
```

## hybrid_kbps

[仕様へ戻る](../../../docs/codec_wavpack/types/WavPackEncodeMode.md#hybrid_kbps)

```rust
use dotrs_audio::codec::WavPackEncodeMode;

pub fn make_hybrid_320kbps() -> WavPackEncodeMode {
    WavPackEncodeMode::hybrid_kbps(320, 48_000, 2, true)
}
```
