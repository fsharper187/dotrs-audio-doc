[サンプル集トップ](../../index.md) > [output](../index.md) > OutputTarget ｜ [仕様リファレンスへ戻る](../../../docs/output/types/OutputTarget.md)

# OutputTarget コード例

## basic_usage

[仕様を見る](../../../docs/output/types/OutputTarget.md)

`OutputTarget` の全バリアントをパターンマッチで分類し、オプション構築へ渡す例です。

```rust
use dotrs_audio::{AudioOutputOptions, OutputTarget};

pub const fn describe_target(target: OutputTarget) -> &'static str {
    match target {
        OutputTarget::Hardware => "hardware",
        OutputTarget::Memory => "memory",
        OutputTarget::Null => "null",
    }
}

pub const fn memory_target_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_target(OutputTarget::Memory)
}
```
