[サンプル集トップ](../../index.md) > [sequencer](../index.md) > MmlParseError ｜ [仕様リファレンスへ戻る](../../../docs/sequencer/types/MmlParseError.md)

# MmlParseError / MmlErrorKind / map_mml_error コード例

## default_message

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#default_message)

```rust
use dotrs_audio::MmlErrorKind;

pub const fn error_text(kind: MmlErrorKind) -> &'static str {
    kind.default_message()
}
```

## mmlerrorkind_is_limit_exceeded

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#mmlerrorkind_is_limit_exceeded)

```rust
use dotrs_audio::MmlErrorKind;

pub const fn is_quota_kind(kind: MmlErrorKind) -> bool {
    kind.is_limit_exceeded()
}
```

## new

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#new)

```rust
use dotrs_audio::{MmlErrorKind, MmlParseError};

pub const fn make_error() -> MmlParseError {
    MmlParseError::new(MmlErrorKind::InvalidTempo, 0, 1, 5, 4)
}
```

## kind

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#kind)

```rust
use dotrs_audio::{MmlErrorKind, MmlParseError};

pub const fn read_kind(err: &MmlParseError) -> MmlErrorKind {
    err.kind()
}
```

## track_index

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#track_index)

```rust
use dotrs_audio::MmlParseError;

pub const fn read_track_index(err: &MmlParseError) -> usize {
    err.track_index()
}
```

## line

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#line)

```rust
use dotrs_audio::MmlParseError;

pub const fn read_line(err: &MmlParseError) -> u32 {
    err.line()
}
```

## column

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#column)

```rust
use dotrs_audio::MmlParseError;

pub const fn read_column(err: &MmlParseError) -> u32 {
    err.column()
}
```

## byte_offset

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#byte_offset)

```rust
use dotrs_audio::MmlParseError;

pub const fn read_byte_offset(err: &MmlParseError) -> usize {
    err.byte_offset()
}
```

## mmlparseerror_is_limit_exceeded

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#mmlparseerror_is_limit_exceeded)

```rust
use dotrs_audio::MmlParseError;

pub const fn is_quota_error(err: &MmlParseError) -> bool {
    err.is_limit_exceeded()
}
```

## to_synth_error

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#to_synth_error)

```rust
use dotrs_audio::{MmlParseError, SynthError};

pub const fn convert_to_synth_error(err: MmlParseError) -> SynthError {
    err.to_synth_error()
}
```

## map_mml_error

[仕様を見る](../../../docs/sequencer/types/MmlParseError.md#map_mml_error)

```rust
use dotrs_audio::{AudioError, MmlParseError, map_mml_error};

pub const fn convert_to_audio_error(err: MmlParseError) -> AudioError {
    map_mml_error(err)
}
```
