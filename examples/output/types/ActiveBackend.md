[サンプル集トップ](../../index.md) > [output](../index.md) > ActiveBackend ｜ [仕様リファレンスへ戻る](../../../docs/output/types/ActiveBackend.md)

# ActiveBackend コード例

## basic_usage

[仕様を見る](../../../docs/output/types/ActiveBackend.md)

`ActiveBackend` の全 6 バリアントをパターンマッチで分類し、実機バックエンドかどうかを判定する例です。

```rust
use dotrs_audio::ActiveBackend;

pub const fn backend_label(backend: ActiveBackend) -> &'static str {
    match backend {
        ActiveBackend::Null => "null",
        ActiveBackend::Memory => "memory",
        ActiveBackend::Wasapi => "wasapi",
        ActiveBackend::PulseSocket => "pulse_socket",
        ActiveBackend::AlsaLib => "alsa_lib",
        ActiveBackend::AlsaIoctl => "alsa_ioctl",
    }
}

pub const fn is_hardware_backend(backend: ActiveBackend) -> bool {
    matches!(
        backend,
        ActiveBackend::Wasapi
            | ActiveBackend::PulseSocket
            | ActiveBackend::AlsaLib
            | ActiveBackend::AlsaIoctl
    )
}
```
