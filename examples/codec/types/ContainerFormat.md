[サンプル集トップ](../../index.md) > [codec](../index.md) > ContainerFormat ｜ [仕様リファレンスへ戻る](../../../docs/codec/types/ContainerFormat.md)

# ContainerFormat コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec/types/ContainerFormat.md)

```rust
use dotrs_audio::codec::ContainerFormat;

fn describe_container(fmt: ContainerFormat) -> (&'static str, bool, bool) {
    (fmt.as_str(), fmt.is_wave_family(), fmt.is_aiff_family())
}
```
