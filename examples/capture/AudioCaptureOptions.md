[サンプル集トップ](../index.md) > [capture](./index.md) > AudioCaptureOptions ｜ [仕様リファレンスへ戻る](../../docs/capture/AudioCaptureOptions.md)

# `AudioCaptureOptions` コード例

## MAX_CAPTURE_INPUT_GAIN

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#max_capture_input_gain)

`MAX_CAPTURE_INPUT_GAIN` 定数を用いて入力ゲインの上限を確認する例です。

```rust
use dotrs_audio::{AudioCaptureOptions, MAX_CAPTURE_INPUT_GAIN};

fn clamp_and_apply_gain(requested: f32) -> AudioCaptureOptions {
    let safe_gain = if requested.is_finite() {
        requested.clamp(0.0, MAX_CAPTURE_INPUT_GAIN)
    } else {
        1.0
    };
    AudioCaptureOptions::new().with_input_gain(safe_gain)
}
```

## new

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#new)

既定値（48 kHz / 2 ch / 4,096 フレーム / Hardware / Microphone）でオプションを構築する例です。

```rust
use dotrs_audio::AudioCaptureOptions;

fn default_options() -> AudioCaptureOptions {
    AudioCaptureOptions::new()
}
```

## with_sample_rate

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_sample_rate)

```rust
use dotrs_audio::AudioCaptureOptions;

fn configure_rate() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_sample_rate(44_100)
}
```

## with_channels

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_channels)

```rust
use dotrs_audio::AudioCaptureOptions;

fn configure_mono() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_channels(1)
}
```

## with_buffer_frames

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_buffer_frames)

```rust
use dotrs_audio::AudioCaptureOptions;

fn configure_buffer() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_buffer_frames(2_048)
}
```

## with_target

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_target)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureTarget};

fn configure_memory_target() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_target(CaptureTarget::Memory)
}
```

## with_capture_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_capture_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureMode};

fn configure_loopback() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_capture_mode(CaptureMode::Loopback)
}
```

## with_drive_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_drive_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, DriveMode};

fn configure_polling() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_drive_mode(DriveMode::Polling)
}
```

## with_fallback_policy

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_fallback_policy)

```rust
use dotrs_audio::{AudioCaptureOptions, DeviceFallbackPolicy};

fn configure_fallback() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_fallback_policy(DeviceFallbackPolicy::FallbackToNull)
}
```

## with_overflow_policy

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_overflow_policy)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureOverflowPolicy};

fn configure_overflow() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_overflow_policy(CaptureOverflowPolicy::DropNewest)
}
```

## with_declick_frames

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_declick_frames)

```rust
use dotrs_audio::AudioCaptureOptions;

fn configure_declick() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_declick_frames(128)
}
```

## with_input_gain

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_input_gain)

```rust
use dotrs_audio::AudioCaptureOptions;

fn configure_gain() -> AudioCaptureOptions {
    AudioCaptureOptions::new().with_input_gain(2.0)
}
```

## with_simulated_device_format

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_simulated_device_format)

アプリ側 48 kHz / 2 ch に対して、デバイス側入力 44.1 kHz / 1 ch をシミュレートする例です。

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureTarget};

fn configure_simulated() -> AudioCaptureOptions {
    AudioCaptureOptions::new()
        .with_target(CaptureTarget::Memory)
        .with_sample_rate(48_000)
        .with_channels(2)
        .with_simulated_device_format(44_100, 1)
}
```

## clear_simulated_device_format

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#clear_simulated_device_format)

```rust
use dotrs_audio::AudioCaptureOptions;

fn reset_simulated() -> AudioCaptureOptions {
    AudioCaptureOptions::new()
        .with_simulated_device_format(44_100, 1)
        .clear_simulated_device_format()
}
```

## with_quota

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_quota)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioQuota};

fn configure_quota() -> AudioCaptureOptions {
    let quota = AudioQuota::new();
    AudioCaptureOptions::new().with_quota(quota)
}
```

## with_windows

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_windows)

```rust
use dotrs_audio::{AudioCaptureOptions, ShareMode, WindowsCaptureOptions};

fn configure_windows() -> AudioCaptureOptions {
    let win = WindowsCaptureOptions::new()
        .with_share_mode(ShareMode::Exclusive)
        .with_exclusive_fallback_to_shared(true);
    AudioCaptureOptions::new().with_windows(win)
}
```

## with_linux

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_linux)

```rust
use dotrs_audio::{AudioCaptureOptions, LinuxBackendPolicy, LinuxCaptureOptions};

fn configure_linux() -> AudioCaptureOptions {
    let linux = LinuxCaptureOptions::new().with_backend(LinuxBackendPolicy::AlsaThenPulse);
    AudioCaptureOptions::new().with_linux(linux)
}
```

## with_device

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_device)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioError, DeviceSelector};

fn configure_device_selector() -> Result<AudioCaptureOptions, AudioError> {
    let selector = DeviceSelector::create_by_name("USB Mic")?;
    Ok(AudioCaptureOptions::new().with_device(selector))
}
```

## with_device_id

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_device_id)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioDeviceId, AudioError};

fn configure_device_id() -> Result<AudioCaptureOptions, AudioError> {
    let id = AudioDeviceId::create("virt:mic-01")?;
    Ok(AudioCaptureOptions::new().with_device_id(id))
}
```

## clear_device

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#clear_device)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioDeviceId, AudioError};

fn reset_device() -> Result<AudioCaptureOptions, AudioError> {
    let id = AudioDeviceId::create("virt:mic-01")?;
    Ok(AudioCaptureOptions::new().with_device_id(id).clear_device())
}
```

## with_reconnect_policy

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_reconnect_policy)

```rust
use dotrs_audio::{AudioCaptureOptions, ReconnectPolicy};

fn configure_reconnect() -> AudioCaptureOptions {
    let policy = ReconnectPolicy::same_or_default().with_retry_interval_ms(0);
    AudioCaptureOptions::new().with_reconnect_policy(policy)
}
```

## with_virtual_bus

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#with_virtual_bus)

```rust
use dotrs_audio::{AudioCaptureOptions, VirtualDeviceBus};

fn attach_bus() -> AudioCaptureOptions {
    let bus = VirtualDeviceBus::new();
    AudioCaptureOptions::new().with_virtual_bus(bus)
}
```

## clear_virtual_bus

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#clear_virtual_bus)

```rust
use dotrs_audio::{AudioCaptureOptions, VirtualDeviceBus};

fn detach_bus() -> AudioCaptureOptions {
    let bus = VirtualDeviceBus::new();
    AudioCaptureOptions::new()
        .with_virtual_bus(bus)
        .clear_virtual_bus()
}
```

## sample_rate

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#sample_rate)

```rust
use dotrs_audio::AudioCaptureOptions;

fn read_rate(opts: &AudioCaptureOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#channels)

```rust
use dotrs_audio::AudioCaptureOptions;

fn read_channels(opts: &AudioCaptureOptions) -> u16 {
    opts.channels()
}
```

## buffer_frames

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#buffer_frames)

```rust
use dotrs_audio::AudioCaptureOptions;

fn read_buffer_frames(opts: &AudioCaptureOptions) -> usize {
    opts.buffer_frames()
}
```

## target

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#target)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureTarget};

fn read_target(opts: &AudioCaptureOptions) -> CaptureTarget {
    opts.target()
}
```

## capture_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#capture_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureMode};

fn read_capture_mode(opts: &AudioCaptureOptions) -> CaptureMode {
    opts.capture_mode()
}
```

## drive_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#drive_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, DriveMode};

fn read_drive_mode(opts: &AudioCaptureOptions) -> DriveMode {
    opts.drive_mode()
}
```

## fallback_policy

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#fallback_policy)

```rust
use dotrs_audio::{AudioCaptureOptions, DeviceFallbackPolicy};

fn read_fallback(opts: &AudioCaptureOptions) -> DeviceFallbackPolicy {
    opts.fallback_policy()
}
```

## overflow_policy

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#overflow_policy)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureOverflowPolicy};

fn read_overflow(opts: &AudioCaptureOptions) -> CaptureOverflowPolicy {
    opts.overflow_policy()
}
```

## declick_frames

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#declick_frames)

```rust
use dotrs_audio::AudioCaptureOptions;

fn read_declick(opts: &AudioCaptureOptions) -> usize {
    opts.declick_frames()
}
```

## input_gain

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#input_gain)

```rust
use dotrs_audio::AudioCaptureOptions;

fn read_gain(opts: &AudioCaptureOptions) -> f32 {
    opts.input_gain()
}
```

## simulated_device_format

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#simulated_device_format)

```rust
use dotrs_audio::AudioCaptureOptions;

fn read_simulated(opts: &AudioCaptureOptions) -> Option<(u32, u16)> {
    opts.simulated_device_format()
}
```

## quota

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#quota)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioQuota};

fn read_quota(opts: &AudioCaptureOptions) -> &AudioQuota {
    opts.quota()
}
```

## windows

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#windows)

```rust
use dotrs_audio::{AudioCaptureOptions, WindowsCaptureOptions};

fn read_windows(opts: &AudioCaptureOptions) -> &WindowsCaptureOptions {
    opts.windows()
}
```

## linux

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#linux)

```rust
use dotrs_audio::{AudioCaptureOptions, LinuxCaptureOptions};

fn read_linux(opts: &AudioCaptureOptions) -> &LinuxCaptureOptions {
    opts.linux()
}
```

## device

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#device)

```rust
use dotrs_audio::{AudioCaptureOptions, DeviceSelector};

fn read_device(opts: &AudioCaptureOptions) -> &DeviceSelector {
    opts.device()
}
```

## reconnect_policy

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#reconnect_policy)

```rust
use dotrs_audio::{AudioCaptureOptions, ReconnectPolicy};

fn read_reconnect(opts: &AudioCaptureOptions) -> &ReconnectPolicy {
    opts.reconnect_policy()
}
```

## virtual_bus

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#virtual_bus)

```rust
use dotrs_audio::{AudioCaptureOptions, VirtualDeviceBus};

fn read_bus(opts: &AudioCaptureOptions) -> Option<&VirtualDeviceBus> {
    opts.virtual_bus()
}
```

## effective_windows_drive_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#effective_windows_drive_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, DriveMode, WindowsCaptureOptions};

fn check_windows_drive() -> DriveMode {
    let opts = AudioCaptureOptions::new()
        .with_drive_mode(DriveMode::EventAsync)
        .with_windows(WindowsCaptureOptions::new().with_drive_mode_override(DriveMode::Polling));
    opts.effective_windows_drive_mode()
}
```

## effective_linux_drive_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#effective_linux_drive_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, DriveMode, LinuxCaptureOptions};

fn check_linux_drive() -> DriveMode {
    let opts = AudioCaptureOptions::new()
        .with_drive_mode(DriveMode::EventAsync)
        .with_linux(LinuxCaptureOptions::new().with_drive_mode_override(DriveMode::Polling));
    opts.effective_linux_drive_mode()
}
```

## effective_windows_capture_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#effective_windows_capture_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureMode, WindowsCaptureOptions};

fn check_windows_capture_mode() -> CaptureMode {
    let opts = AudioCaptureOptions::new()
        .with_capture_mode(CaptureMode::Microphone)
        .with_windows(
            WindowsCaptureOptions::new().with_capture_mode_override(CaptureMode::Loopback),
        );
    opts.effective_windows_capture_mode()
}
```

## effective_linux_capture_mode

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#effective_linux_capture_mode)

```rust
use dotrs_audio::{AudioCaptureOptions, CaptureMode, LinuxCaptureOptions};

fn check_linux_capture_mode() -> CaptureMode {
    let opts = AudioCaptureOptions::new()
        .with_capture_mode(CaptureMode::Microphone)
        .with_linux(LinuxCaptureOptions::new().with_capture_mode_override(CaptureMode::Loopback));
    opts.effective_linux_capture_mode()
}
```

## validate_input_gain

[仕様を見る](../../docs/capture/AudioCaptureOptions.md#validate_input_gain)

```rust
use dotrs_audio::{AudioCaptureOptions, AudioError};

fn validate_gain_example() -> Result<f32, AudioError> {
    let opts = AudioCaptureOptions::new().with_input_gain(1.5);
    opts.validate_input_gain()
}
```
