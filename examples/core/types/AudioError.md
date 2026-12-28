[サンプル集トップ](../../index.md) > [core](../index.md) > AudioError ｜ [仕様リファレンスへ戻る](../../../docs/core/types/AudioError.md)

# AudioError コード例

## default_message

[仕様を見る](../../../docs/core/types/AudioError.md#default_message)

```rust
use dotrs_audio::AudioErrorKind;

pub const fn kind_message() -> &'static str {
    AudioErrorKind::InvalidSampleRate.default_message()
}
```

## new

[仕様を見る](../../../docs/core/types/AudioError.md#new)

```rust
use dotrs_audio::{AudioError, AudioErrorKind};

pub const fn custom_error() -> AudioError {
    AudioError::new(
        AudioErrorKind::InvalidParameter,
        "指定された値が許容範囲外です",
    )
}
```

## from_kind

[仕様を見る](../../../docs/core/types/AudioError.md#from_kind)

```rust
use dotrs_audio::{AudioError, AudioErrorKind};

pub const fn quota_error() -> AudioError {
    AudioError::from_kind(AudioErrorKind::QuotaExceeded)
}
```

## kind

[仕様を見る](../../../docs/core/types/AudioError.md#kind)

```rust
use dotrs_audio::{AudioError, AudioErrorKind};

pub const fn inspect_kind(err: &AudioError) -> AudioErrorKind {
    err.kind()
}
```

## message

[仕様を見る](../../../docs/core/types/AudioError.md#message)

```rust
use dotrs_audio::AudioError;

pub const fn inspect_message(err: &AudioError) -> &'static str {
    err.message()
}
```
