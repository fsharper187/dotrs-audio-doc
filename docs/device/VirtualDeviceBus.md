[仕様トップ](../index.md) > [device](./index.md) > VirtualDeviceBus ｜ [この型のコード例一覧へ](../../examples/device/VirtualDeviceBus.md)

# `VirtualDeviceBus`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/virtual_bus.rs`
> - **公開経路**: `dotrs_audio::VirtualDeviceBus` / `dotrs_audio_core::VirtualDeviceBus`
> - **Feature 条件**: なし（既定 Feature 非依存）
> - **関連型**: [`AudioDeviceInfo`](./AudioDeviceInfo.md)、[`AudioDeviceId`](./types/AudioDeviceId.md)、[`DeviceDirection`](./types/DeviceDirection.md)、[`DeviceSelector`](./DeviceSelector.md)

## 概要

3 環境（Windows / Linux glibc / Linux musl）共通のヘッドレス検証向けスレッド安全仮想ホットプラグ・デバイスバスです。物理オーディオデバイスの着脱や既定デバイス切り替え、再生出力捕捉、録音波形注入を決定論的に再現できます。

### スレッド同期と世代エポック設計

- 内部状態は `Arc<dotrs::System::Threading::Mutex<VirtualBusInner>>` で保護されており、`Clone` は `Arc::clone` によって同一バスインスタンスを共有します。`PartialEq` / `Eq` は `Arc::ptr_eq` による同一性判定、`Debug` は `"VirtualDeviceBus"` を出力します。
- 各仮想デバイスは登録時に `plug_epoch = 1` から始まり、`unplug_device` のたびに `online = false` かつ `plug_epoch` が飽和加算でインクリメントされます。`replug_device` は `online = true` へ戻すのみ（`plug_epoch` は戻さない）であるため、抜去前の旧セッションは `is_session_alive`・`append_output_samples`・`read_capture_samples` で確実に `StreamDisconnected` として検知されます。
- `register_output_device` および `register_capture_device` は `ActiveBackend::Memory`・`supports_exclusive: true` で登録します。新規デバイスが `is_default == true` の場合、同方向の既存既定デバイスは自動的に `is_default = false` へ切り替えられます。

## 定義 / トレイト実装

```rust
#[derive(Clone)]
pub struct VirtualDeviceBus { /* 内部フィールド非公開 */ }

impl fmt::Debug for VirtualDeviceBus { /* "VirtualDeviceBus" を出力 */ }
impl PartialEq for VirtualDeviceBus { /* Arc::ptr_eq */ }
impl Eq for VirtualDeviceBus {}
impl Default for VirtualDeviceBus { /* Self::new() */ }
```

## 公開メソッド一覧

### new

```rust
pub fn new() -> Self
```

- **用途**: 空の仮想デバイスバスを構築します。
- **引数 / 戻り値**: 新規の `VirtualDeviceBus`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#new)

### register_device

```rust
pub fn register_device(&self, info: AudioDeviceInfo) -> Result<AudioDeviceId, AudioError>
```

- **用途**: 仮想デバイス情報を登録し、デバイス ID を返します。
- **引数 / 戻り値**: `info: AudioDeviceInfo`。成功時は登録した `AudioDeviceId`。
- **エラー / 状態遷移**: 同一 ID 重複時は `AudioErrorKind::InvalidParameter`。`is_default == true` なら同方向の既存既定フラグを解除します。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#register_device)

### register_output_device

```rust
pub fn register_output_device(
    &self,
    id: &str,
    name: &str,
    sample_rate: u32,
    channels: u16,
    is_default: bool,
) -> Result<AudioDeviceId, AudioError>
```

- **用途**: 仮想再生デバイス（`ActiveBackend::Memory`・`supports_exclusive: true`）を簡易登録します。
- **引数 / 戻り値**: `id`・`name`・`sample_rate`・`channels`・`is_default`。成功時は `AudioDeviceId`。
- **エラー / 状態遷移**: ID 不正・重複時は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#register_output_device)

### register_capture_device

```rust
pub fn register_capture_device(
    &self,
    id: &str,
    name: &str,
    sample_rate: u32,
    channels: u16,
    is_default: bool,
) -> Result<AudioDeviceId, AudioError>
```

- **用途**: 仮想録音デバイス（`ActiveBackend::Memory`・`supports_exclusive: true`）を簡易登録します。
- **引数 / 戻り値**: `id`・`name`・`sample_rate`・`channels`・`is_default`。成功時は `AudioDeviceId`。
- **エラー / 状態遷移**: ID 不正・重複時は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#register_capture_device)

### unplug_device

```rust
pub fn unplug_device(&self, id: &AudioDeviceId) -> bool
```

- **用途**: 指定 ID を抜去状態にし `plug_epoch` を進めて稼働中セッションを切断させます。
- **引数 / 戻り値**: `id: &AudioDeviceId`。対象が見つかれば `true`、未登録なら `false`。
- **エラー / 状態遷移**: `online = false` となり、`plug_epoch` が飽和加算で 1 増加します。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#unplug_device)

### replug_device

```rust
pub fn replug_device(&self, id: &AudioDeviceId) -> bool
```

- **用途**: 指定 ID をオンライン状態へ復帰させます（`plug_epoch` は戻さないため旧セッションは切断のまま）。
- **引数 / 戻り値**: `id: &AudioDeviceId`。対象が見つかれば `true`、未登録なら `false`。
- **エラー / 状態遷移**: `online = true` になります。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#replug_device)

### set_default_device

```rust
pub fn set_default_device(&self, id: &AudioDeviceId) -> bool
```

- **用途**: 指定 ID を同方向の既定デバイスに設定します。
- **引数 / 戻り値**: `id: &AudioDeviceId`。未登録なら `false`。
- **エラー / 状態遷移**: 同方向の他デバイスの `is_default` は `false` に更新されます。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#set_default_device)

### is_device_online

```rust
pub fn is_device_online(&self, id: &AudioDeviceId) -> bool
```

- **用途**: 指定 ID が現在オンラインかどうかを返します（未登録は `false`）。
- **引数 / 戻り値**: `id: &AudioDeviceId`。`bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#is_device_online)

### is_session_alive

```rust
pub fn is_session_alive(&self, id: &AudioDeviceId, epoch: u64) -> bool
```

- **用途**: 指定 ID がオンラインかつ `plug_epoch == epoch` であるかを返します。
- **引数 / 戻り値**: `id: &AudioDeviceId`、`epoch: u64`。`bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#is_session_alive)

### enumerate_devices

```rust
pub fn enumerate_devices(&self, direction: DeviceDirection) -> Vec<AudioDeviceInfo>
```

- **用途**: 指定方向のオンライン仮想デバイス一覧を返します。
- **引数 / 戻り値**: `direction: DeviceDirection`。`Vec<AudioDeviceInfo>`。
- **エラー / 状態遷移**: オフライン（抜去中）のデバイスは含まれません。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#enumerate_devices)

### default_device

```rust
pub fn default_device(&self, direction: DeviceDirection) -> Option<AudioDeviceInfo>
```

- **用途**: 指定方向のオンライン既定仮想デバイスを返します。
- **引数 / 戻り値**: `direction: DeviceDirection`。`Option<AudioDeviceInfo>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#default_device)

### resolve_device

```rust
pub fn resolve_device(
    &self,
    direction: DeviceDirection,
    selector: &DeviceSelector,
) -> Result<(AudioDeviceInfo, u64), AudioError>
```

- **用途**: 方向とセレクタからオンライン仮想デバイスと現在の接続エポックを解決します。
- **引数 / 戻り値**: `direction: DeviceDirection`、`selector: &DeviceSelector`。成功時は `(AudioDeviceInfo, plug_epoch)`。
- **エラー / 状態遷移**: 不一致時は `SystemDefault` なら `DeviceUnavailable`、他バリアントは `DeviceNotFound` を返します。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#resolve_device)

### append_output_samples

```rust
pub fn append_output_samples(
    &self,
    id: &AudioDeviceId,
    epoch: u64,
    samples: &[f32],
) -> Result<(), AudioError>
```

- **用途**: 仮想再生デバイスの捕捉バッファへサンプルを追記します。
- **引数 / 戻り値**: `id: &AudioDeviceId`、`epoch: u64`、`samples: &[f32]`。
- **エラー / 状態遷移**: 未登録・オフライン・エポック不一致時は `AudioErrorKind::StreamDisconnected` を返します。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#append_output_samples)

### captured_output_samples

```rust
pub fn captured_output_samples(&self, id: &AudioDeviceId) -> Vec<f32>
```

- **用途**: 仮想再生デバイスへ出力された全サンプル列の複製を返します（未登録は空 `Vec`）。
- **引数 / 戻り値**: `id: &AudioDeviceId`。`Vec<f32>`。
- **エラー / 状態遷移**: 内部バッファは保持されたままです。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#captured_output_samples)

### take_captured_output_samples

```rust
pub fn take_captured_output_samples(&self, id: &AudioDeviceId) -> Vec<f32>
```

- **用途**: 仮想再生デバイスへ出力されたサンプル列を取り出して空にします（未登録は空 `Vec`）。
- **引数 / 戻り値**: `id: &AudioDeviceId`。`Vec<f32>`。
- **エラー / 状態遷移**: 内部バッファは空になります。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#take_captured_output_samples)

### inject_capture_frames_f32

```rust
pub fn inject_capture_frames_f32(
    &self,
    id: &AudioDeviceId,
    samples: &[f32],
) -> Result<usize, AudioError>
```

- **用途**: 仮想録音デバイスへ `f32` フレームを注入し、注入したフレーム数を返します。
- **引数 / 戻り値**: `id: &AudioDeviceId`、`samples: &[f32]`。
- **エラー / 状態遷移**: 未登録または方向違いは `DeviceNotFound`、チャンネル数 `0` または倍数不一致は `InvalidDataLength`。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#inject_capture_frames_f32)

### inject_capture_frames_i16

```rust
pub fn inject_capture_frames_i16(
    &self,
    id: &AudioDeviceId,
    samples: &[i16],
) -> Result<usize, AudioError>
```

- **用途**: 仮想録音デバイスへ `i16` フレームを `f32` 変換して注入し、注入したフレーム数を返します。
- **引数 / 戻り値**: `id: &AudioDeviceId`、`samples: &[i16]`。
- **エラー / 状態遷移**: エラー条件は [`inject_capture_frames_f32`](#inject_capture_frames_f32) と同じです。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#inject_capture_frames_i16)

### read_capture_samples

```rust
pub fn read_capture_samples(
    &self,
    id: &AudioDeviceId,
    epoch: u64,
    out: &mut [f32],
) -> Result<usize, AudioError>
```

- **用途**: 仮想録音デバイスからサンプル列を読み出し、読めたフレーム数を返します。
- **引数 / 戻り値**: `id: &AudioDeviceId`、`epoch: u64`、`out: &mut [f32]`。
- **エラー / 状態遷移**: 切断時（未登録・オフライン・エポック不一致）は `StreamDisconnected`、`preferred_channels` が `0` なら `InvalidChannelCount`、境界異常時は `InvalidDataLength`。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#read_capture_samples)

### pending_capture_frames

```rust
pub fn pending_capture_frames(&self, id: &AudioDeviceId) -> usize
```

- **用途**: 仮想録音デバイス内の未読フレーム数を返します（未登録・チャンネル数 `0` は `0`）。
- **引数 / 戻り値**: `id: &AudioDeviceId`。`usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/device/VirtualDeviceBus.md#pending_capture_frames)

## 関連項目

- [`DeviceEnumeration`](./DeviceEnumeration.md)
- [`AudioDeviceInfo`](./AudioDeviceInfo.md)
- [`DeviceSelector`](./DeviceSelector.md)
- [`ReconnectPolicy`](./ReconnectPolicy.md)
- [`AudioDeviceId`](./types/AudioDeviceId.md)
- [`DeviceDirection`](./types/DeviceDirection.md)
- [`AudioCaptureStream`](../capture/AudioCaptureStream.md)
- [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md)
- [`CaptureResampler`](../capture/CaptureResampler.md)
- [`AudioOutputStream`](../output/AudioOutputStream.md)
- [`AudioError`](../core/types/AudioError.md)
