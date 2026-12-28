[仕様トップ](../index.md) > [output](./index.md) > AudioOutputOptions ｜ [この型のコード例一覧へ](../../examples/output/AudioOutputOptions.md)

# AudioOutputOptions

アプリケーション側に OS 条件分岐を書かせない 2 層オーディオ出力オプションです。共通設定層に加え、[WindowsOutputOptions](./types/WindowsOutputOptions.md) および [LinuxOutputOptions](./types/LinuxOutputOptions.md) を内包し、全 OS ターゲットで常時コンパイルできます。

* **定義元：** `dotrs-audio-core::options::AudioOutputOptions`（`C:\dev\dotrs-audio\crates\dotrs-audio-core\src\options.rs`）
* **再エクスポート：** `dotrs_audio::AudioOutputOptions`、`dotrs_audio_core::options::AudioOutputOptions`
* **Feature 条件：** 常時有効（全 OS 共通コンパイル）
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct AudioOutputOptions { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `Eq`, `PartialEq`
* **トレイト実装：** `Default`（`Default::default()` は `AudioOutputOptions::new()` と等価）

### 既定値（全 14 フィールド非公開）

| フィールド名 | 型 | 既定値 |
| :--- | :--- | :--- |
| `sample_rate` | `u32` | `48_000` |
| `channels` | `u16` | `2` |
| `buffer_frames` | `usize` | `2_048` |
| `target` | [OutputTarget](./types/OutputTarget.md) | `OutputTarget::Hardware` |
| `drive_mode` | [DriveMode](./types/DriveMode.md) | `DriveMode::EventAsync` |
| `fallback_policy` | [DeviceFallbackPolicy](./types/DeviceFallbackPolicy.md) | `DeviceFallbackPolicy::ReturnError` |
| `declick_decay_frames` | `usize` | `64` |
| `quota` | [AudioQuota](../core/AudioQuota.md) | `AudioQuota::new()` |
| `windows` | [WindowsOutputOptions](./types/WindowsOutputOptions.md) | `WindowsOutputOptions::new()` |
| `linux` | [LinuxOutputOptions](./types/LinuxOutputOptions.md) | `LinuxOutputOptions::new()` |
| `simulated_device_format` | `Option<(u32, u16)>` | `None` |
| `device` | [DeviceSelector](../device/DeviceSelector.md) | `DeviceSelector::new()`（`SystemDefault`） |
| `reconnect_policy` | [ReconnectPolicy](../device/ReconnectPolicy.md) | `ReconnectPolicy::new()` |
| `virtual_bus` | `Option<VirtualDeviceBus>` | `None` |

---

## 公開メソッド・関連関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定値で構築（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#new) |
| `with_sample_rate` | `Self` | アプリ側サンプルレートを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_sample_rate) |
| `with_channels` | `Self` | アプリ側チャンネル数を設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_channels) |
| `with_buffer_frames` | `Self` | 最小要求バッファフレーム数を設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_buffer_frames) |
| `with_target` | `Self` | 出力ターゲットを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_target) |
| `with_drive_mode` | `Self` | 共通駆動モードを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_drive_mode) |
| `with_fallback_policy` | `Self` | フォールバック方針を設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_fallback_policy) |
| `with_declick_decay_frames` | `Self` | 脱クリック減衰長を設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_declick_decay_frames) |
| `with_quota` | `Self` | リソース上限クォータを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_quota) |
| `with_windows` | `Self` | Windows 固有オプションを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_windows) |
| `with_linux` | `Self` | Linux 固有オプションを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_linux) |
| `with_simulated_device_format` | `Self` | ヘッドレス検証用デバイス要求形式を設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_simulated_device_format) |
| `clear_simulated_device_format` | `Self` | デバイス要求形式シミュレーションを解除（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#clear_simulated_device_format) |
| `with_device` | `Self` | 出力先デバイス選択条件を設定 | [例](../../examples/output/AudioOutputOptions.md#with_device) |
| `with_device_id` | `Self` | 検証済み ID で出力先デバイスを明示指定 | [例](../../examples/output/AudioOutputOptions.md#with_device_id) |
| `clear_device` | `Self` | デバイス選択を `SystemDefault` に戻す | [例](../../examples/output/AudioOutputOptions.md#clear_device) |
| `with_reconnect_policy` | `Self` | 自動再接続ポリシーを設定（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#with_reconnect_policy) |
| `with_virtual_bus` | `Self` | 仮想デバイスバスを接続 | [例](../../examples/output/AudioOutputOptions.md#with_virtual_bus) |
| `clear_virtual_bus` | `Self` | 仮想デバイスバス接続を解除 | [例](../../examples/output/AudioOutputOptions.md#clear_virtual_bus) |
| `sample_rate` | `u32` | アプリ側サンプルレートを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#sample_rate) |
| `channels` | `u16` | アプリ側チャンネル数を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#channels) |
| `buffer_frames` | `usize` | 要求バッファフレーム数を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#buffer_frames) |
| `target` | `OutputTarget` | 出力ターゲットを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#target) |
| `drive_mode` | `DriveMode` | 共通駆動モードを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#drive_mode) |
| `fallback_policy` | `DeviceFallbackPolicy` | フォールバック方針を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#fallback_policy) |
| `declick_decay_frames` | `usize` | 脱クリック減衰フレーム数を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#declick_decay_frames) |
| `quota` | `AudioQuota` | クォータ設定を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#quota) |
| `windows` | `WindowsOutputOptions` | Windows 固有オプションを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#windows) |
| `linux` | `LinuxOutputOptions` | Linux 固有オプションを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#linux) |
| `simulated_device_format` | `Option<(u32, u16)>` | デバイス要求形式シミュレーションを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#simulated_device_format) |
| `device` | `&DeviceSelector` | デバイス選択条件参照を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#device) |
| `reconnect_policy` | `&ReconnectPolicy` | 自動再接続ポリシー参照を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#reconnect_policy) |
| `virtual_bus` | `Option<&VirtualDeviceBus>` | 仮想デバイスバス参照を取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#virtual_bus) |
| `effective_windows_drive_mode` | `DriveMode` | Windows 向け実効駆動モードを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#effective_windows_drive_mode) |
| `effective_linux_drive_mode` | `DriveMode` | Linux 向け実効駆動モードを取得（`const fn`） | [例](../../examples/output/AudioOutputOptions.md#effective_linux_drive_mode) |

---

## 公開メソッド・関連関数詳細

### new

```rust
pub const fn new() -> Self
```

上記の既定値で `AudioOutputOptions` を構築します。

* コード例：[new の使用例](../../examples/output/AudioOutputOptions.md#new)

### with_sample_rate

```rust
pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self
```

アプリ側サンプルレート（Hz）を設定します。妥当性検証は [AudioOutputStream::create](./AudioOutputStream.md#create) 実行時にクォータと照合されます。

* コード例：[with_sample_rate の使用例](../../examples/output/AudioOutputOptions.md#with_sample_rate)

### with_channels

```rust
pub const fn with_channels(mut self, channels: u16) -> Self
```

アプリ側チャンネル数を設定します。

* コード例：[with_channels の使用例](../../examples/output/AudioOutputOptions.md#with_channels)

### with_buffer_frames

```rust
pub const fn with_buffer_frames(mut self, buffer_frames: usize) -> Self
```

内部リングバッファの最小要求フレーム数を設定します。実際の容量は 2 の冪乗に切り上げられます。

* コード例：[with_buffer_frames の使用例](../../examples/output/AudioOutputOptions.md#with_buffer_frames)

### with_target

```rust
pub const fn with_target(mut self, target: OutputTarget) -> Self
```

出力ターゲット（[OutputTarget](./types/OutputTarget.md)）を設定します。

* コード例：[with_target の使用例](../../examples/output/AudioOutputOptions.md#with_target)

### with_drive_mode

```rust
pub const fn with_drive_mode(mut self, drive_mode: DriveMode) -> Self
```

OS 共通の既定駆動モード（[DriveMode](./types/DriveMode.md)）を設定します。OS 固有オプションに上書き設定がある場合はそちらが優先されます。

* コード例：[with_drive_mode の使用例](../../examples/output/AudioOutputOptions.md#with_drive_mode)

### with_fallback_policy

```rust
pub const fn with_fallback_policy(mut self, fallback_policy: DeviceFallbackPolicy) -> Self
```

デバイス不在・切断時のフォールバック方針（[DeviceFallbackPolicy](./types/DeviceFallbackPolicy.md)）を設定します。

* コード例：[with_fallback_policy の使用例](../../examples/output/AudioOutputOptions.md#with_fallback_policy)

### with_declick_decay_frames

```rust
pub const fn with_declick_decay_frames(mut self, declick_decay_frames: usize) -> Self
```

枯渇時脱クリック減衰（[DeclickAttenuator](../core/DeclickAttenuator.md)）のフレーム数を設定します。

* コード例：[with_declick_decay_frames の使用例](../../examples/output/AudioOutputOptions.md#with_declick_decay_frames)

### with_quota

```rust
pub const fn with_quota(mut self, quota: AudioQuota) -> Self
```

リソース上限クォータ（[AudioQuota](../core/AudioQuota.md)）を設定します。

* コード例：[with_quota の使用例](../../examples/output/AudioOutputOptions.md#with_quota)

### with_windows

```rust
pub const fn with_windows(mut self, windows: WindowsOutputOptions) -> Self
```

Windows 固有層オプション（[WindowsOutputOptions](./types/WindowsOutputOptions.md)）を設定します。非 Windows 環境でもそのままコンパイルできます。

* コード例：[with_windows の使用例](../../examples/output/AudioOutputOptions.md#with_windows)

### with_linux

```rust
pub const fn with_linux(mut self, linux: LinuxOutputOptions) -> Self
```

Linux 固有層オプション（[LinuxOutputOptions](./types/LinuxOutputOptions.md)）を設定します。非 Linux 環境でもそのままコンパイルできます。

* コード例：[with_linux の使用例](../../examples/output/AudioOutputOptions.md#with_linux)

### with_simulated_device_format

```rust
pub const fn with_simulated_device_format(mut self, sample_rate: u32, channels: u16) -> Self
```

ヘッドレス検証用に、デバイス側要求フォーマットを `(sample_rate, channels)` としてシミュレートします。アプリ側と異なるレートやチャンネル数を指定して安全弁 1 を検証できます。

* コード例：[with_simulated_device_format の使用例](../../examples/output/AudioOutputOptions.md#with_simulated_device_format)

### clear_simulated_device_format

```rust
pub const fn clear_simulated_device_format(mut self) -> Self
```

シミュレートされたデバイス側要求フォーマットを `None` に戻します。

* コード例：[clear_simulated_device_format の使用例](../../examples/output/AudioOutputOptions.md#clear_simulated_device_format)

### with_device

```rust
pub fn with_device(mut self, selector: DeviceSelector) -> Self
```

出力先デバイスの選択条件（[DeviceSelector](../device/DeviceSelector.md)）を設定します。

* コード例：[with_device の使用例](../../examples/output/AudioOutputOptions.md#with_device)

### with_device_id

```rust
pub fn with_device_id(mut self, id: AudioDeviceId) -> Self
```

検証済みデバイス ID（[AudioDeviceId](../device/types/AudioDeviceId.md)）を `DeviceSelector::from_id(id)` で出力先に指定します。

* コード例：[with_device_id の使用例](../../examples/output/AudioOutputOptions.md#with_device_id)

### clear_device

```rust
pub fn clear_device(mut self) -> Self
```

デバイス選択条件を `DeviceSelector::SystemDefault` に戻します。

* コード例：[clear_device の使用例](../../examples/output/AudioOutputOptions.md#clear_device)

### with_reconnect_policy

```rust
pub const fn with_reconnect_policy(mut self, policy: ReconnectPolicy) -> Self
```

ストリーム切断時の自動再接続ポリシー（[ReconnectPolicy](../device/ReconnectPolicy.md)）を設定します。

* コード例：[with_reconnect_policy の使用例](../../examples/output/AudioOutputOptions.md#with_reconnect_policy)

### with_virtual_bus

```rust
pub fn with_virtual_bus(mut self, bus: VirtualDeviceBus) -> Self
```

決定論ホットプラグ検証用の仮想デバイスバス（[VirtualDeviceBus](../device/VirtualDeviceBus.md)）を接続します。

* コード例：[with_virtual_bus の使用例](../../examples/output/AudioOutputOptions.md#with_virtual_bus)

### clear_virtual_bus

```rust
pub fn clear_virtual_bus(mut self) -> Self
```

接続中の仮想デバイスバス指定を `None` に戻します。

* コード例：[clear_virtual_bus の使用例](../../examples/output/AudioOutputOptions.md#clear_virtual_bus)

### sample_rate

```rust
pub const fn sample_rate(&self) -> u32
```

アプリ側サンプルレート（Hz）を返します。

* コード例：[sample_rate の使用例](../../examples/output/AudioOutputOptions.md#sample_rate)

### channels

```rust
pub const fn channels(&self) -> u16
```

アプリ側チャンネル数を返します。

* コード例：[channels の使用例](../../examples/output/AudioOutputOptions.md#channels)

### buffer_frames

```rust
pub const fn buffer_frames(&self) -> usize
```

要求バッファフレーム数を返します。

* コード例：[buffer_frames の使用例](../../examples/output/AudioOutputOptions.md#buffer_frames)

### target

```rust
pub const fn target(&self) -> OutputTarget
```

出力ターゲット種別を返します。

* コード例：[target の使用例](../../examples/output/AudioOutputOptions.md#target)

### drive_mode

```rust
pub const fn drive_mode(&self) -> DriveMode
```

共通駆動モードを返します。

* コード例：[drive_mode の使用例](../../examples/output/AudioOutputOptions.md#drive_mode)

### fallback_policy

```rust
pub const fn fallback_policy(&self) -> DeviceFallbackPolicy
```

デバイス不在・切断時のフォールバック方針を返します。

* コード例：[fallback_policy の使用例](../../examples/output/AudioOutputOptions.md#fallback_policy)

### declick_decay_frames

```rust
pub const fn declick_decay_frames(&self) -> usize
```

枯渇時脱クリック減衰フレーム数を返します。

* コード例：[declick_decay_frames の使用例](../../examples/output/AudioOutputOptions.md#declick_decay_frames)

### quota

```rust
pub const fn quota(&self) -> AudioQuota
```

リソース上限クォータ設定を返します。

* コード例：[quota の使用例](../../examples/output/AudioOutputOptions.md#quota)

### windows

```rust
pub const fn windows(&self) -> WindowsOutputOptions
```

Windows 固有層オプションを返します。

* コード例：[windows の使用例](../../examples/output/AudioOutputOptions.md#windows)

### linux

```rust
pub const fn linux(&self) -> LinuxOutputOptions
```

Linux 固有層オプションを返します。

* コード例：[linux の使用例](../../examples/output/AudioOutputOptions.md#linux)

### simulated_device_format

```rust
pub const fn simulated_device_format(&self) -> Option<(u32, u16)>
```

シミュレートされたデバイス側要求フォーマットを返します。未設定時は `None` です。

* コード例：[simulated_device_format の使用例](../../examples/output/AudioOutputOptions.md#simulated_device_format)

### device

```rust
pub const fn device(&self) -> &DeviceSelector
```

現在のデバイス選択条件への参照を返します。

* コード例：[device の使用例](../../examples/output/AudioOutputOptions.md#device)

### reconnect_policy

```rust
pub const fn reconnect_policy(&self) -> &ReconnectPolicy
```

現在の自動再接続ポリシーへの参照を返します。

* コード例：[reconnect_policy の使用例](../../examples/output/AudioOutputOptions.md#reconnect_policy)

### virtual_bus

```rust
pub const fn virtual_bus(&self) -> Option<&VirtualDeviceBus>
```

接続中の仮想デバイスバスへの参照を返します。未接続時は `None` です。

* コード例：[virtual_bus の使用例](../../examples/output/AudioOutputOptions.md#virtual_bus)

### effective_windows_drive_mode

```rust
pub const fn effective_windows_drive_mode(&self) -> DriveMode
```

`self.windows.effective_drive_mode(self.drive_mode)` の結果を返します。Windows 向け上書きがあればその値、なければ共通駆動モードになります。

* コード例：[effective_windows_drive_mode の使用例](../../examples/output/AudioOutputOptions.md#effective_windows_drive_mode)

### effective_linux_drive_mode

```rust
pub const fn effective_linux_drive_mode(&self) -> DriveMode
```

`self.linux.effective_drive_mode(self.drive_mode)` の結果を返します。Linux 向け上書きがあればその値、なければ共通駆動モードになります。

* コード例：[effective_linux_drive_mode の使用例](../../examples/output/AudioOutputOptions.md#effective_linux_drive_mode)

---

## 関連項目

* 出力ストリーム：[AudioOutputStream](./AudioOutputStream.md)
* OS 固有オプション：[WindowsOutputOptions](./types/WindowsOutputOptions.md)、[LinuxOutputOptions](./types/LinuxOutputOptions.md)
* 対比する入力オプション：[AudioCaptureOptions](../capture/AudioCaptureOptions.md)
