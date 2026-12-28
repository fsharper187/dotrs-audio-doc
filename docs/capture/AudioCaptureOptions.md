[仕様トップ](../index.md) > [capture](./index.md) > AudioCaptureOptions ｜ [この型のコード例一覧へ](../../examples/capture/AudioCaptureOptions.md)

# `AudioCaptureOptions`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_options.rs`
> - **公開経路**: `dotrs_audio::AudioCaptureOptions` / `dotrs_audio::capture::AudioCaptureOptions`、`dotrs_audio::MAX_CAPTURE_INPUT_GAIN`
> - **Feature 条件**: なし（既定 Feature 非依存、`default-features = false` で常時利用可能）
> - **関連補助型**: [`WindowsCaptureOptions`](./types/WindowsCaptureOptions.md)、[`LinuxCaptureOptions`](./types/LinuxCaptureOptions.md)、[`CaptureTarget`](./types/CaptureTarget.md)、[`CaptureMode`](./types/CaptureMode.md)、[`CaptureOverflowPolicy`](./types/CaptureOverflowPolicy.md)

## 概要

アプリケーション側に OS 条件分岐を書かせない 2 層オーディオ録音オプション型です。サンプルレート・チャンネル数・バッファ長・入力ゲイン・デバイス選択・自動再接続・仮想デバイスバスといった共通設定と、Windows / Linux それぞれの固有上書き設定をまとめて保持し、[`AudioCaptureStream::create`](./AudioCaptureStream.md#create) へ渡します。

## 定義 / トレイト実装

```rust
pub const MAX_CAPTURE_INPUT_GAIN: f32 = 16.0;

#[derive(Clone, Debug, PartialEq)]
pub struct AudioCaptureOptions { /* 内部フィールド非公開 */ }

impl Default for AudioCaptureOptions {
    fn default() -> Self {
        Self::new()
    }
}
```

### 既定値一覧（`AudioCaptureOptions::new()`）

| 項目 | 既定値 |
| :--- | :--- |
| `sample_rate` | `48_000` |
| `channels` | `2` |
| `buffer_frames` | `4_096` |
| `target` | `CaptureTarget::Hardware` |
| `capture_mode` | `CaptureMode::Microphone` |
| `drive_mode` | `DriveMode::EventAsync` |
| `fallback_policy` | `DeviceFallbackPolicy::ReturnError` |
| `overflow_policy` | `CaptureOverflowPolicy::DropNewest` |
| `declick_frames` | `64` |
| `input_gain` | `1.0` |
| `simulated_device_format` | `None` |
| `quota` | `AudioQuota::new()` |
| `windows` | `WindowsCaptureOptions::new()` |
| `linux` | `LinuxCaptureOptions::new()` |
| `device` | `DeviceSelector::new()`（`SystemDefault`） |
| `reconnect_policy` | `ReconnectPolicy::new()`（`Disabled`） |
| `virtual_bus` | `None` |

## 公開定数

### MAX_CAPTURE_INPUT_GAIN

```rust
pub const MAX_CAPTURE_INPUT_GAIN: f32 = 16.0;
```

- **用途**: `input_gain` に設定できる許容上限倍率を定義する公開定数です。
- **引数 / 戻り値**: `f32` 定数（`16.0`）。
- **エラー / 状態遷移**: [`validate_input_gain`](#validate_input_gain) が `0.0..=MAX_CAPTURE_INPUT_GAIN` の有限値かを検証します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#max_capture_input_gain)

## 公開メソッド一覧

### new

```rust
pub const fn new() -> Self
```

- **用途**: 上記の既定値で録音オプションを構築します。
- **引数 / 戻り値**: 引数なし。既定状態の `AudioCaptureOptions` を返します（非失敗 `const fn`）。
- **エラー / 状態遷移**: エラーを返しません。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#new)

### with_sample_rate

```rust
pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self
```

- **用途**: アプリ側の出力サンプルレート（Hz）を設定します。
- **引数 / 戻り値**: `sample_rate: u32`（Hz）。更新後の `Self` を返します。
- **エラー / 状態遷移**: 有効範囲検証は `AudioCaptureStream::create` 実行時に `AudioQuota` で行われます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_sample_rate)

### with_channels

```rust
pub const fn with_channels(mut self, channels: u16) -> Self
```

- **用途**: アプリ側の出力チャンネル数を設定します。
- **引数 / 戻り値**: `channels: u16`。更新後の `Self` を返します。
- **エラー / 状態遷移**: 有効範囲検証は `AudioCaptureStream::create` 実行時に `AudioQuota` で行われます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_channels)

### with_buffer_frames

```rust
pub const fn with_buffer_frames(mut self, buffer_frames: usize) -> Self
```

- **用途**: 録音リングバッファの最小要求フレーム数を設定します。
- **引数 / 戻り値**: `buffer_frames: usize`。更新後の `Self` を返します。
- **エラー / 状態遷移**: 実容量はストリーム構築時に 2 の冪乗へ切り上げられ、クォータ上限超過時はエラーになります。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_buffer_frames)

### with_target

```rust
pub const fn with_target(mut self, target: CaptureTarget) -> Self
```

- **用途**: 録音ターゲット種別（`Hardware` / `Memory` / `Null`）を設定します。
- **引数 / 戻り値**: `target: CaptureTarget`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_target)

### with_capture_mode

```rust
pub const fn with_capture_mode(mut self, capture_mode: CaptureMode) -> Self
```

- **用途**: 録音モード（`Microphone` / `Loopback`）を設定します。
- **引数 / 戻り値**: `capture_mode: CaptureMode`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。OS 別上書きがある場合は `effective_*_capture_mode` が優先されます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_capture_mode)

### with_drive_mode

```rust
pub const fn with_drive_mode(mut self, drive_mode: DriveMode) -> Self
```

- **用途**: 共通駆動モードを設定します。
- **引数 / 戻り値**: `drive_mode: DriveMode`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。OS 別上書きがある場合は `effective_*_drive_mode` が優先されます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_drive_mode)

### with_fallback_policy

```rust
pub const fn with_fallback_policy(mut self, fallback_policy: DeviceFallbackPolicy) -> Self
```

- **用途**: デバイス不在・切断時のフォールバック方針を設定します。
- **引数 / 戻り値**: `fallback_policy: DeviceFallbackPolicy`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_fallback_policy)

### with_overflow_policy

```rust
pub const fn with_overflow_policy(mut self, overflow_policy: CaptureOverflowPolicy) -> Self
```

- **用途**: 録音リングバッファ満杯時の破棄方針を設定します。
- **引数 / 戻り値**: `overflow_policy: CaptureOverflowPolicy`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_overflow_policy)

### with_declick_frames

```rust
pub const fn with_declick_frames(mut self, declick_frames: usize) -> Self
```

- **用途**: オーバーラン復帰境界で適用する脱クリック線形クロスフェードのフレーム数を設定します。
- **引数 / 戻り値**: `declick_frames: usize`（`0` でクロスフェード無効・サニタイズのみ）。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_declick_frames)

### with_input_gain

```rust
pub const fn with_input_gain(mut self, input_gain: f32) -> Self
```

- **用途**: 入力ゲイン倍率（`0.0..=16.0` の有限値）を設定します。
- **引数 / 戻り値**: `input_gain: f32`。更新後の `Self` を返します。
- **エラー / 状態遷移**: 本メソッドでは検証せず、`validate_input_gain` または `AudioCaptureStream::create` で範囲外・非有限値を `AudioErrorKind::InvalidParameter` として拒否します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_input_gain)

### with_simulated_device_format

```rust
pub const fn with_simulated_device_format(mut self, sample_rate: u32, channels: u16) -> Self
```

- **用途**: ヘッドレス検証用に、デバイス側の入力フォーマットをアプリ側形式と切り分けてシミュレートします。
- **引数 / 戻り値**: `sample_rate: u32`, `channels: u16`。更新後の `Self` を返します。
- **エラー / 状態遷移**: 検証は `AudioCaptureStream::create` 実行時に行われます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_simulated_device_format)

### clear_simulated_device_format

```rust
pub const fn clear_simulated_device_format(mut self) -> Self
```

- **用途**: シミュレートされたデバイス側入力フォーマット指定を解除します。
- **引数 / 戻り値**: 更新後の `Self` を返します。
- **エラー / 状態遷移**: `simulated_device_format` を `None` にします。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#clear_simulated_device_format)

### with_quota

```rust
pub const fn with_quota(mut self, quota: AudioQuota) -> Self
```

- **用途**: リソース上限クォータを設定します。
- **引数 / 戻り値**: `quota: AudioQuota`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_quota)

### with_windows

```rust
pub const fn with_windows(mut self, windows: WindowsCaptureOptions) -> Self
```

- **用途**: Windows 固有録音オプションを設定します。
- **引数 / 戻り値**: `windows: WindowsCaptureOptions`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。全 OS で常時利用できます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_windows)

### with_linux

```rust
pub const fn with_linux(mut self, linux: LinuxCaptureOptions) -> Self
```

- **用途**: Linux 固有録音オプションを設定します。
- **引数 / 戻り値**: `linux: LinuxCaptureOptions`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。全 OS で常時利用できます。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_linux)

### with_device

```rust
pub fn with_device(mut self, selector: DeviceSelector) -> Self
```

- **用途**: 録音元デバイスの選択条件を設定します。
- **引数 / 戻り値**: `selector: DeviceSelector`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_device)

### with_device_id

```rust
pub fn with_device_id(mut self, id: AudioDeviceId) -> Self
```

- **用途**: 検証済みデバイス ID で録音元デバイスを明示指定します（内部で `DeviceSelector::from_id(id)` を設定）。
- **引数 / 戻り値**: `id: AudioDeviceId`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_device_id)

### clear_device

```rust
pub fn clear_device(mut self) -> Self
```

- **用途**: デバイス選択条件を `DeviceSelector::SystemDefault` に戻します。
- **引数 / 戻り値**: 更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#clear_device)

### with_reconnect_policy

```rust
pub const fn with_reconnect_policy(mut self, policy: ReconnectPolicy) -> Self
```

- **用途**: ストリーム切断時の自動再接続ポリシーを設定します。
- **引数 / 戻り値**: `policy: ReconnectPolicy`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_reconnect_policy)

### with_virtual_bus

```rust
pub fn with_virtual_bus(mut self, bus: VirtualDeviceBus) -> Self
```

- **用途**: 決定論検証用の仮想ホットプラグ・デバイスバスを接続します。
- **引数 / 戻り値**: `bus: VirtualDeviceBus`。更新後の `Self` を返します。
- **エラー / 状態遷移**: なし。接続時は `enumerate_capture_devices_with_options` および `AudioCaptureStream::create` がこのバスを優先参照します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#with_virtual_bus)

### clear_virtual_bus

```rust
pub fn clear_virtual_bus(mut self) -> Self
```

- **用途**: 仮想ホットプラグ・デバイスバスの接続を解除します。
- **引数 / 戻り値**: 更新後の `Self` を返します。
- **エラー / 状態遷移**: `virtual_bus` を `None` にします。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#clear_virtual_bus)

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

- **用途**: アプリ側サンプルレート（Hz）を取得します。
- **引数 / 戻り値**: 現在の `sample_rate: u32`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#sample_rate)

### channels

```rust
pub const fn channels(&self) -> u16
```

- **用途**: アプリ側チャンネル数を取得します。
- **引数 / 戻り値**: 現在の `channels: u16`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#channels)

### buffer_frames

```rust
pub const fn buffer_frames(&self) -> usize
```

- **用途**: 要求バッファフレーム数を取得します。
- **引数 / 戻り値**: 現在の `buffer_frames: usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#buffer_frames)

### target

```rust
pub const fn target(&self) -> CaptureTarget
```

- **用途**: 録音ターゲット種別を取得します。
- **引数 / 戻り値**: 現在の `CaptureTarget`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#target)

### capture_mode

```rust
pub const fn capture_mode(&self) -> CaptureMode
```

- **用途**: 共通録音モードを取得します。
- **引数 / 戻り値**: 現在の `CaptureMode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#capture_mode)

### drive_mode

```rust
pub const fn drive_mode(&self) -> DriveMode
```

- **用途**: 共通駆動モードを取得します。
- **引数 / 戻り値**: 現在の `DriveMode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#drive_mode)

### fallback_policy

```rust
pub const fn fallback_policy(&self) -> DeviceFallbackPolicy
```

- **用途**: フォールバック方針を取得します。
- **引数 / 戻り値**: 現在の `DeviceFallbackPolicy`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#fallback_policy)

### overflow_policy

```rust
pub const fn overflow_policy(&self) -> CaptureOverflowPolicy
```

- **用途**: オーバーフロー方針を取得します。
- **引数 / 戻り値**: 現在の `CaptureOverflowPolicy`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#overflow_policy)

### declick_frames

```rust
pub const fn declick_frames(&self) -> usize
```

- **用途**: 脱クリックフレーム数を取得します。
- **引数 / 戻り値**: 現在の `declick_frames: usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#declick_frames)

### input_gain

```rust
pub const fn input_gain(&self) -> f32
```

- **用途**: 入力ゲイン倍率を取得します。
- **引数 / 戻り値**: 現在の `input_gain: f32`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#input_gain)

### simulated_device_format

```rust
pub const fn simulated_device_format(&self) -> Option<(u32, u16)>
```

- **用途**: シミュレートされたデバイス側入力フォーマットを取得します。
- **引数 / 戻り値**: 設定済みなら `Some((sample_rate, channels))`、未設定なら `None`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#simulated_device_format)

### quota

```rust
pub const fn quota(&self) -> &AudioQuota
```

- **用途**: クォータ設定への参照を取得します。
- **引数 / 戻り値**: `&AudioQuota`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#quota)

### windows

```rust
pub const fn windows(&self) -> &WindowsCaptureOptions
```

- **用途**: Windows 固有オプションへの参照を取得します。
- **引数 / 戻り値**: `&WindowsCaptureOptions`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#windows)

### linux

```rust
pub const fn linux(&self) -> &LinuxCaptureOptions
```

- **用途**: Linux 固有オプションへの参照を取得します。
- **引数 / 戻り値**: `&LinuxCaptureOptions`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#linux)

### device

```rust
pub const fn device(&self) -> &DeviceSelector
```

- **用途**: 現在のデバイス選択条件への参照を取得します。
- **引数 / 戻り値**: `&DeviceSelector`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#device)

### reconnect_policy

```rust
pub const fn reconnect_policy(&self) -> &ReconnectPolicy
```

- **用途**: 現在の自動再接続ポリシーへの参照を取得します。
- **引数 / 戻り値**: `&ReconnectPolicy`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#reconnect_policy)

### virtual_bus

```rust
pub const fn virtual_bus(&self) -> Option<&VirtualDeviceBus>
```

- **用途**: 接続中の仮想デバイスバスへの参照を取得します。
- **引数 / 戻り値**: 接続済みなら `Some(&VirtualDeviceBus)`、未接続なら `None`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#virtual_bus)

### effective_windows_drive_mode

```rust
pub const fn effective_windows_drive_mode(&self) -> DriveMode
```

- **用途**: Windows 向け上書きを適用した実効駆動モードを返します。
- **引数 / 戻り値**: 上書きがあればその値、なければ `self.drive_mode()`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#effective_windows_drive_mode)

### effective_linux_drive_mode

```rust
pub const fn effective_linux_drive_mode(&self) -> DriveMode
```

- **用途**: Linux 向け上書きを適用した実効駆動モードを返します。
- **引数 / 戻り値**: 上書きがあればその値、なければ `self.drive_mode()`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#effective_linux_drive_mode)

### effective_windows_capture_mode

```rust
pub const fn effective_windows_capture_mode(&self) -> CaptureMode
```

- **用途**: Windows 向け上書きを適用した実効録音モードを返します。
- **引数 / 戻り値**: 上書きがあればその値、なければ `self.capture_mode()`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#effective_windows_capture_mode)

### effective_linux_capture_mode

```rust
pub const fn effective_linux_capture_mode(&self) -> CaptureMode
```

- **用途**: Linux 向け上書きを適用した実効録音モードを返します。
- **引数 / 戻り値**: 上書きがあればその値、なければ `self.capture_mode()`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#effective_linux_capture_mode)

### validate_input_gain

```rust
pub const fn validate_input_gain(&self) -> Result<f32, AudioError>
```

- **用途**: `input_gain` が `0.0..=MAX_CAPTURE_INPUT_GAIN` の有限値かを検証します。
- **引数 / 戻り値**: 有効なら `Ok(input_gain)`、違反時は `Err(AudioError)`。
- **エラー / 状態遷移**: `NaN`・`±Inf`・負値・`16.0` 超過の場合は `AudioErrorKind::InvalidParameter` を返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureOptions.md#validate_input_gain)

## 関連項目

- [`AudioCaptureStream`](./AudioCaptureStream.md)
- [`WindowsCaptureOptions`](./types/WindowsCaptureOptions.md)
- [`LinuxCaptureOptions`](./types/LinuxCaptureOptions.md)
- [`CaptureTarget`](./types/CaptureTarget.md)
- [`CaptureMode`](./types/CaptureMode.md)
- [`CaptureOverflowPolicy`](./types/CaptureOverflowPolicy.md)
- [`DeviceEnumeration`](../device/DeviceEnumeration.md)
- [`DeviceSelector`](../device/DeviceSelector.md)
- [`AudioDeviceId`](../device/types/AudioDeviceId.md)
- [`ReconnectPolicy`](../device/ReconnectPolicy.md)
- [`VirtualDeviceBus`](../device/VirtualDeviceBus.md)
- [`AudioQuota`](../core/AudioQuota.md)
- [`AudioError`](../core/types/AudioError.md)
- [`DriveMode`](../output/types/DriveMode.md)
- [`DeviceFallbackPolicy`](../output/types/DeviceFallbackPolicy.md)
