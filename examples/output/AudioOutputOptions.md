[サンプル集トップ](../index.md) > [output](./index.md) > AudioOutputOptions ｜ [仕様リファレンスへ戻る](../../docs/output/AudioOutputOptions.md)

# AudioOutputOptions コード例

全 OS ターゲットで OS 条件付きコンパイル属性を使わずにコンパイルできる、`AudioOutputOptions` 全 35 公開メソッド・関連関数の Panic-Free コード例集です。

## new

[仕様を見る](../../docs/output/AudioOutputOptions.md)

既定値で `AudioOutputOptions` を構築する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn default_options() -> AudioOutputOptions {
    AudioOutputOptions::new()
}
```

## with_sample_rate

[仕様を見る](../../docs/output/AudioOutputOptions.md)

アプリ側サンプルレートを 44,100 Hz に設定する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn options_44k() -> AudioOutputOptions {
    AudioOutputOptions::new().with_sample_rate(44_100)
}
```

## with_channels

[仕様を見る](../../docs/output/AudioOutputOptions.md)

アプリ側チャンネル数をモノラル（1ch）に設定する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn mono_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_channels(1)
}
```

## with_buffer_frames

[仕様を見る](../../docs/output/AudioOutputOptions.md)

内部リングバッファの最小要求フレーム数を 4,096 に設定する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn large_buffer_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_buffer_frames(4_096)
}
```

## with_target

[仕様を見る](../../docs/output/AudioOutputOptions.md)

出力ターゲットをヘッドレス検証向けの `OutputTarget::Memory` に設定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, OutputTarget};

pub const fn memory_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_target(OutputTarget::Memory)
}
```

## with_drive_mode

[仕様を見る](../../docs/output/AudioOutputOptions.md)

OS 共通の駆動モードを `DriveMode::Polling` に設定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DriveMode};

pub const fn polling_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_drive_mode(DriveMode::Polling)
}
```

## with_fallback_policy

[仕様を見る](../../docs/output/AudioOutputOptions.md)

デバイス不在・切断時に Null シンクへ退避する方針を設定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DeviceFallbackPolicy};

pub const fn fallback_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_fallback_policy(DeviceFallbackPolicy::FallbackToNull)
}
```

## with_declick_decay_frames

[仕様を見る](../../docs/output/AudioOutputOptions.md)

枯渇時の脱クリック減衰フレーム数を 128 に設定する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn soft_declick_options() -> AudioOutputOptions {
    AudioOutputOptions::new().with_declick_decay_frames(128)
}
```

## with_quota

[仕様を見る](../../docs/output/AudioOutputOptions.md)

リソース上限クォータを指定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, AudioQuota};

pub const fn quota_limited_options() -> AudioOutputOptions {
    let quota = AudioQuota::new()
        .with_max_sample_rate(96_000)
        .with_max_channels(2);
    AudioOutputOptions::new().with_quota(quota)
}
```

## with_windows

[仕様を見る](../../docs/output/AudioOutputOptions.md)

Windows 固有層オプションを非 Windows 環境でもそのまま設定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, ShareMode, WindowsBackend, WindowsOutputOptions};

pub const fn options_with_windows_layer() -> AudioOutputOptions {
    let win = WindowsOutputOptions::new()
        .with_backend(WindowsBackend::Wasapi)
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_fallback_to_shared(true);
    AudioOutputOptions::new().with_windows(win)
}
```

## with_linux

[仕様を見る](../../docs/output/AudioOutputOptions.md)

Linux 固有層オプションを非 Linux 環境でもそのまま設定する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DriveMode, LinuxBackendPolicy, LinuxOutputOptions};

pub const fn options_with_linux_layer() -> AudioOutputOptions {
    let linux = LinuxOutputOptions::new()
        .with_backend(LinuxBackendPolicy::PulseThenAlsa)
        .with_drive_mode_override(DriveMode::Polling);
    AudioOutputOptions::new().with_linux(linux)
}
```

## with_simulated_device_format

[仕様を見る](../../docs/output/AudioOutputOptions.md)

デバイス側要求フォーマットを 44,100 Hz / 2ch にシミュレートして安全弁 1 を検証する例です。

```rust
use dotrs_audio::{AudioOutputOptions, OutputTarget};

pub const fn simulated_resample_options() -> AudioOutputOptions {
    AudioOutputOptions::new()
        .with_sample_rate(48_000)
        .with_channels(1)
        .with_target(OutputTarget::Memory)
        .with_simulated_device_format(44_100, 2)
}
```

## clear_simulated_device_format

[仕様を見る](../../docs/output/AudioOutputOptions.md)

シミュレートされたデバイス側要求フォーマット指定を解除する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn cleared_simulation() -> AudioOutputOptions {
    AudioOutputOptions::new()
        .with_simulated_device_format(44_100, 2)
        .clear_simulated_device_format()
}
```

## with_device

[仕様を見る](../../docs/output/AudioOutputOptions.md)

表示名／ID 部分一致の `DeviceSelector` で出力デバイスを選ぶ例です。

```rust
use dotrs_audio::{AudioError, AudioOutputOptions, DeviceSelector};

pub fn options_by_name(query: &str) -> Result<AudioOutputOptions, AudioError> {
    let selector = DeviceSelector::create_by_name(query)?;
    Ok(AudioOutputOptions::new().with_device(selector))
}
```

## with_device_id

[仕様を見る](../../docs/output/AudioOutputOptions.md)

検証済み `AudioDeviceId` を用いて出力先を明示指定する例です。

```rust
use dotrs_audio::{AudioDeviceId, AudioError, AudioOutputOptions};

pub fn options_by_id(raw_id: &str) -> Result<AudioOutputOptions, AudioError> {
    let id = AudioDeviceId::create(raw_id)?;
    Ok(AudioOutputOptions::new().with_device_id(id))
}
```

## clear_device

[仕様を見る](../../docs/output/AudioOutputOptions.md)

デバイス選択条件を `DeviceSelector::SystemDefault` に戻す例です。

```rust
use dotrs_audio::{AudioOutputOptions, DeviceSelector};

pub fn reset_device_selector(options: AudioOutputOptions) -> AudioOutputOptions {
    let cleared = options.clear_device();
    let _is_default = matches!(cleared.device(), DeviceSelector::SystemDefault);
    cleared
}
```

## with_reconnect_policy

[仕様を見る](../../docs/output/AudioOutputOptions.md)

自動再接続ポリシーを組み込む例です。

```rust
use dotrs_audio::{AudioOutputOptions, DeviceFallbackPolicy, ReconnectPolicy};

pub const fn auto_reconnect_options() -> AudioOutputOptions {
    let policy = ReconnectPolicy::same_or_default()
        .with_max_attempts(5)
        .with_retry_interval_ms(50)
        .with_exhausted_fallback(DeviceFallbackPolicy::FallbackToNull);
    AudioOutputOptions::new().with_reconnect_policy(policy)
}
```

## with_virtual_bus

[仕様を見る](../../docs/output/AudioOutputOptions.md)

決定論検証用の `VirtualDeviceBus` を接続する例です。

```rust
use dotrs_audio::{AudioError, AudioOutputOptions, OutputTarget, VirtualDeviceBus};

pub fn attach_virtual_bus() -> Result<AudioOutputOptions, AudioError> {
    let bus = VirtualDeviceBus::new();
    let id = bus.register_output_device("virt:out", "Virtual Out", 48_000, 2, true)?;
    Ok(AudioOutputOptions::new()
        .with_target(OutputTarget::Memory)
        .with_device_id(id)
        .with_virtual_bus(bus))
}
```

## clear_virtual_bus

[仕様を見る](../../docs/output/AudioOutputOptions.md)

接続中の仮想デバイスバス指定を解除する例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub fn detach_virtual_bus(options: AudioOutputOptions) -> AudioOutputOptions {
    options.clear_virtual_bus()
}
```

## sample_rate

[仕様を見る](../../docs/output/AudioOutputOptions.md)

アプリ側サンプルレートを読み出す例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn read_sample_rate(options: &AudioOutputOptions) -> u32 {
    options.sample_rate()
}
```

## channels

[仕様を見る](../../docs/output/AudioOutputOptions.md)

アプリ側チャンネル数を読み出す例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn read_channels(options: &AudioOutputOptions) -> u16 {
    options.channels()
}
```

## buffer_frames

[仕様を見る](../../docs/output/AudioOutputOptions.md)

要求バッファフレーム数を読み出す例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn read_buffer_frames(options: &AudioOutputOptions) -> usize {
    options.buffer_frames()
}
```

## target

[仕様を見る](../../docs/output/AudioOutputOptions.md)

出力ターゲット種別を読み出す例です。

```rust
use dotrs_audio::{AudioOutputOptions, OutputTarget};

pub const fn read_target(options: &AudioOutputOptions) -> OutputTarget {
    options.target()
}
```

## drive_mode

[仕様を見る](../../docs/output/AudioOutputOptions.md)

共通駆動モードを読み出す例です。

```rust
use dotrs_audio::{AudioOutputOptions, DriveMode};

pub const fn read_drive_mode(options: &AudioOutputOptions) -> DriveMode {
    options.drive_mode()
}
```

## fallback_policy

[仕様を見る](../../docs/output/AudioOutputOptions.md)

フォールバック方針を読み出す例です。

```rust
use dotrs_audio::{AudioOutputOptions, DeviceFallbackPolicy};

pub const fn read_fallback_policy(options: &AudioOutputOptions) -> DeviceFallbackPolicy {
    options.fallback_policy()
}
```

## declick_decay_frames

[仕様を見る](../../docs/output/AudioOutputOptions.md)

脱クリック減衰フレーム数を読み出す例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn read_declick_frames(options: &AudioOutputOptions) -> usize {
    options.declick_decay_frames()
}
```

## quota

[仕様を見る](../../docs/output/AudioOutputOptions.md)

クォータ設定を読み出す例です。

```rust
use dotrs_audio::{AudioOutputOptions, AudioQuota};

pub const fn read_quota(options: &AudioOutputOptions) -> AudioQuota {
    options.quota()
}
```

## windows

[仕様を見る](../../docs/output/AudioOutputOptions.md)

Windows 固有層オプションを読み出す例です。

```rust
use dotrs_audio::{AudioOutputOptions, WindowsOutputOptions};

pub const fn read_windows_layer(options: &AudioOutputOptions) -> WindowsOutputOptions {
    options.windows()
}
```

## linux

[仕様を見る](../../docs/output/AudioOutputOptions.md)

Linux 固有層オプションを読み出す例です。

```rust
use dotrs_audio::{AudioOutputOptions, LinuxOutputOptions};

pub const fn read_linux_layer(options: &AudioOutputOptions) -> LinuxOutputOptions {
    options.linux()
}
```

## simulated_device_format

[仕様を見る](../../docs/output/AudioOutputOptions.md)

シミュレートされたデバイス側要求フォーマットを読み出す例です。

```rust
use dotrs_audio::AudioOutputOptions;

pub const fn read_simulated_format(options: &AudioOutputOptions) -> Option<(u32, u16)> {
    options.simulated_device_format()
}
```

## device

[仕様を見る](../../docs/output/AudioOutputOptions.md)

現在のデバイス選択条件への参照を取得する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DeviceSelector};

pub const fn read_device_selector(options: &AudioOutputOptions) -> &DeviceSelector {
    options.device()
}
```

## reconnect_policy

[仕様を見る](../../docs/output/AudioOutputOptions.md)

現在の自動再接続ポリシーへの参照を取得する例です。

```rust
use dotrs_audio::{AudioOutputOptions, ReconnectPolicy};

pub const fn read_reconnect_policy(options: &AudioOutputOptions) -> &ReconnectPolicy {
    options.reconnect_policy()
}
```

## virtual_bus

[仕様を見る](../../docs/output/AudioOutputOptions.md)

接続中の仮想デバイスバスへの参照を取得する例です。

```rust
use dotrs_audio::{AudioOutputOptions, VirtualDeviceBus};

pub const fn read_virtual_bus(options: &AudioOutputOptions) -> Option<&VirtualDeviceBus> {
    options.virtual_bus()
}
```

## effective_windows_drive_mode

[仕様を見る](../../docs/output/AudioOutputOptions.md)

Windows 向けの上書きを適用した実効駆動モードを取得する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DriveMode};

pub const fn resolve_windows_drive(options: &AudioOutputOptions) -> DriveMode {
    options.effective_windows_drive_mode()
}
```

## effective_linux_drive_mode

[仕様を見る](../../docs/output/AudioOutputOptions.md)

Linux 向けの上書きを適用した実効駆動モードを取得する例です。

```rust
use dotrs_audio::{AudioOutputOptions, DriveMode};

pub const fn resolve_linux_drive(options: &AudioOutputOptions) -> DriveMode {
    options.effective_linux_drive_mode()
}
```
