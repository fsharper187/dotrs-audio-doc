[サンプル集トップ](../../index.md) > [output](../index.md) > LinuxBackendPolicy ｜ [仕様リファレンスへ戻る](../../../docs/output/types/LinuxBackendPolicy.md)

# LinuxBackendPolicy コード例

## basic_usage

[仕様を見る](../../../docs/output/types/LinuxBackendPolicy.md)

`LinuxBackendPolicy` の全 4 バリアントをパターンマッチで分類し、`LinuxOutputOptions` へ設定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, LinuxBackendPolicy, LinuxOutputOptions};

pub const fn describe_linux_policy(policy: LinuxBackendPolicy) -> &'static str {
    match policy {
        LinuxBackendPolicy::PulseThenAlsa => "pulse_then_alsa",
        LinuxBackendPolicy::AlsaThenPulse => "alsa_then_pulse",
        LinuxBackendPolicy::PulseSocketOnly => "pulse_socket_only",
        LinuxBackendPolicy::AlsaOnly => "alsa_only",
    }
}

pub const fn build_alsa_only_options() -> AudioOutputOptions {
    let linux = LinuxOutputOptions::new().with_backend(LinuxBackendPolicy::AlsaOnly);
    AudioOutputOptions::new().with_linux(linux)
}
```
