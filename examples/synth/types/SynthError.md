[サンプル集トップ](../../index.md) > [synth](../index.md) > SynthError ｜ [仕様リファレンスへ戻る](../../../docs/synth/types/SynthError.md)

# SynthError コード例

## synth_error_kind_default_message

[仕様を見る](../../../docs/synth/types/SynthError.md#synth_error_kind_default_message)

```rust
use dotrs_audio::synth::SynthErrorKind;

fn demo() -> &'static str {
    SynthErrorKind::InvalidSampleRate.default_message()
}
```

## syntherror_new

[仕様を見る](../../../docs/synth/types/SynthError.md#syntherror_new)

```rust
use dotrs_audio::synth::{SynthError, SynthErrorKind};

fn demo() -> SynthError {
    SynthError::new(SynthErrorKind::InvalidParameter, "パラメータが範囲外です")
}
```

## syntherror_from_kind

[仕様を見る](../../../docs/synth/types/SynthError.md#syntherror_from_kind)

```rust
use dotrs_audio::synth::{SynthError, SynthErrorKind};

fn demo() -> SynthError {
    SynthError::from_kind(SynthErrorKind::BufferAlignment)
}
```

## syntherror_kind

[仕様を見る](../../../docs/synth/types/SynthError.md#syntherror_kind)

```rust
use dotrs_audio::synth::{SynthError, SynthErrorKind};

fn demo() -> SynthErrorKind {
    SynthError::from_kind(SynthErrorKind::InvalidNote).kind()
}
```

## syntherror_message

[仕様を見る](../../../docs/synth/types/SynthError.md#syntherror_message)

```rust
use dotrs_audio::synth::{SynthError, SynthErrorKind};

fn demo() -> &'static str {
    SynthError::from_kind(SynthErrorKind::InvalidFrequency).message()
}
```

## map_synth_error

[仕様を見る](../../../docs/synth/types/SynthError.md#map_synth_error)

```rust
use dotrs_audio::AudioError;
use dotrs_audio::synth::{SynthError, SynthErrorKind, map_synth_error};

fn demo() -> AudioError {
    let err = SynthError::from_kind(SynthErrorKind::DataTooLarge);
    map_synth_error(err)
}
```
