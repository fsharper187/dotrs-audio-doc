[サンプル集トップ](../index.md) > [output](./index.md) > BackendCapabilities ｜ [仕様リファレンスへ戻る](../../docs/output/BackendCapabilities.md)

# BackendCapabilities コード例

ビルドターゲットにおける各ネイティブ出力バックエンドの実装有無を確認するコード例です。全 OS で OS 条件付きコンパイル属性を使わずにコンパイルできます。

## is_native_output_implemented

[仕様を見る](../../docs/output/BackendCapabilities.md)

ネイティブ出力バックエンド実装の有無に応じて `AudioOutputOptions` のターゲットを切り替える例です。

```rust
use dotrs_audio::{
    AudioOutputOptions, DeviceFallbackPolicy, OutputTarget, is_native_output_implemented,
};

pub const fn build_portable_options() -> AudioOutputOptions {
    if is_native_output_implemented() {
        AudioOutputOptions::new()
            .with_target(OutputTarget::Hardware)
            .with_fallback_policy(DeviceFallbackPolicy::FallbackToNull)
    } else {
        AudioOutputOptions::new().with_target(OutputTarget::Memory)
    }
}
```

## is_wasapi_output_implemented

[仕様を見る](../../docs/output/BackendCapabilities.md)

Windows WASAPI 出力実装がビルドターゲットに組み込まれているか判定する例です。

```rust
use dotrs_audio::is_wasapi_output_implemented;

pub const fn supports_wasapi() -> bool {
    is_wasapi_output_implemented()
}
```

## is_pulse_output_implemented

[仕様を見る](../../docs/output/BackendCapabilities.md)

Linux PulseAudio UNIX ソケット出力実装がビルドターゲットに組み込まれているか判定する例です。

```rust
use dotrs_audio::is_pulse_output_implemented;

pub const fn supports_pulse_socket() -> bool {
    is_pulse_output_implemented()
}
```

## is_alsa_output_implemented

[仕様を見る](../../docs/output/BackendCapabilities.md)

Linux ALSA 出力実装がビルドターゲットに組み込まれているか判定する例です。

```rust
use dotrs_audio::is_alsa_output_implemented;

pub const fn supports_alsa() -> bool {
    is_alsa_output_implemented()
}
```
