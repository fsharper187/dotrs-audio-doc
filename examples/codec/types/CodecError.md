[サンプル集トップ](../../index.md) > [codec](../index.md) > CodecError ｜ [仕様リファレンスへ戻る](../../../docs/codec/types/CodecError.md)

# CodecError コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec/types/CodecError.md)

```rust
use dotrs_audio::codec::{CodecError, CodecErrorKind, CodecResult};

fn check_nonzero_rate(sample_rate: u32) -> CodecResult<u32> {
    if sample_rate == 0 {
        return Err(CodecError::from_kind(CodecErrorKind::InvalidSampleRate));
    }
    if sample_rate > 384_000 {
        return Err(CodecError::new(
            CodecErrorKind::QuotaExceeded,
            "サンプルレートが上限を超過しています",
        ));
    }
    Ok(sample_rate)
}

fn describe_error(err: CodecError) -> (CodecErrorKind, &'static str, &'static str) {
    (err.kind(), err.message(), err.kind().default_message())
}
```

## map_codec_error

[仕様を見る](../../../docs/codec/types/CodecError.md#map_codec_error)

```rust
use dotrs_audio::AudioError;
use dotrs_audio::codec::{CodecError, CodecErrorKind, map_codec_error};

fn to_core_error() -> AudioError {
    let err = CodecError::from_kind(CodecErrorKind::UnexpectedEof);
    map_codec_error(err)
}
```
