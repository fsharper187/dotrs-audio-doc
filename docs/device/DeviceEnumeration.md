[仕様トップ](../index.md) > [device](./index.md) > DeviceEnumeration ｜ [この型のコード例一覧へ](../../examples/device/DeviceEnumeration.md)

# `DeviceEnumeration`

> [!NOTE]
> - **定義元**: `dotrs-audio/src/devices.rs`
> - **公開経路**: `dotrs_audio` 直下および `dotrs_audio::devices` に公開再エクスポート
> - **Feature 条件**: なし（既定 Feature 非依存、`default-features = false` で常時利用可能）
> - **関連型**: [`AudioDeviceInfo`](./AudioDeviceInfo.md)、[`DeviceDirection`](./types/DeviceDirection.md)、[`AudioOutputOptions`](../output/AudioOutputOptions.md)、[`AudioCaptureOptions`](../capture/AudioCaptureOptions.md)

## 概要

再生（Output）および録音（Capture）オーディオデバイスの列挙とシステム既定デバイスの取得を行う 7 件の自由関数群です。

### 共通挙動

- ハードウェア列挙では同一 `AudioDeviceId` の重複が除去されます。デバイス不在時はエラーではなく `Ok(Vec::new())` または `Ok(None)` を返します。
- `enumerate_output_devices_with_options` および `enumerate_capture_devices_with_options` は、仮想デバイスバスが接続されている場合はそのバスのオンラインデバイス一覧を最優先で返し、未接続時はターゲット種別（`Hardware` / `Memory` / `Null`）に応じた一覧を返します。
- `Memory` ターゲット時は `"memory:output"`（`"Virtual Memory Output"`）または `"memory:capture"`（`"Virtual Memory Capture"`）、`Null` ターゲット時は `"null:output"`（`"Virtual Null Output"`）または `"null:capture"`（`"Virtual Null Capture"`）の仮想既定デバイス 1 件を返します。推奨フォーマットには `simulated_device_format()` が設定されていればその値、未指定時は `options.sample_rate()` / `options.channels()` が設定されます。

## 公開関数一覧

### enumerate_devices

```rust
pub fn enumerate_devices(direction: DeviceDirection) -> Result<Vec<AudioDeviceInfo>, AudioError>
```

- **用途**: 指定方向のハードウェアオーディオデバイス一覧を取得します（Linux 方針は `LinuxBackendPolicy::PulseThenAlsa` 固定）。
- **引数 / 戻り値**: `direction: DeviceDirection`。重複除去済みの `Vec<AudioDeviceInfo>` を返します。
- **エラー / 状態遷移**: デバイス不在時は `Ok(Vec::new())` を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#enumerate_devices)

### enumerate_output_devices

```rust
pub fn enumerate_output_devices() -> Result<Vec<AudioDeviceInfo>, AudioError>
```

- **用途**: 再生（`DeviceDirection::Output`）ハードウェアデバイス一覧を取得します。
- **引数 / 戻り値**: 引数なし。不在時は `Ok(Vec::new())`。
- **エラー / 状態遷移**: `enumerate_devices(DeviceDirection::Output)` へ委譲します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#enumerate_output_devices)

### enumerate_capture_devices

```rust
pub fn enumerate_capture_devices() -> Result<Vec<AudioDeviceInfo>, AudioError>
```

- **用途**: 録音（`DeviceDirection::Capture`）ハードウェアデバイス一覧を取得します。
- **引数 / 戻り値**: 引数なし。不在時は `Ok(Vec::new())`。
- **エラー / 状態遷移**: `enumerate_devices(DeviceDirection::Capture)` へ委譲します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#enumerate_capture_devices)

### default_output_device

```rust
pub fn default_output_device() -> Result<Option<AudioDeviceInfo>, AudioError>
```

- **用途**: システム既定の再生（Output）デバイスを返します。
- **引数 / 戻り値**: 引数なし。見つかれば `Ok(Some(info))`、不在時は `Ok(None)`。
- **エラー / 状態遷移**: `enumerate_output_devices()` の結果から `is_default()` が `true` の先頭要素を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#default_output_device)

### default_capture_device

```rust
pub fn default_capture_device() -> Result<Option<AudioDeviceInfo>, AudioError>
```

- **用途**: システム既定の録音（Capture）デバイスを返します。
- **引数 / 戻り値**: 引数なし。見つかれば `Ok(Some(info))`、不在時は `Ok(None)`。
- **エラー / 状態遷移**: `enumerate_capture_devices()` の結果から `is_default()` が `true` の先頭要素を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#default_capture_device)

### enumerate_output_devices_with_options

```rust
pub fn enumerate_output_devices_with_options(
    options: &AudioOutputOptions,
) -> Result<Vec<AudioDeviceInfo>, AudioError>
```

- **用途**: 出力オプション（仮想デバイスバス／ターゲット／Linux 方針）に従って再生デバイス一覧を取得します。
- **引数 / 戻り値**: `options: &AudioOutputOptions`。
- **エラー / 状態遷移**: 仮想バス接続時はバス一覧を返し、未接続かつ `Hardware` 時は `options.linux().backend()` 方針でハードウェアを列挙します。`Memory` / `Null` 時は仮想既定デバイス 1 件を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#enumerate_output_devices_with_options)

### enumerate_capture_devices_with_options

```rust
pub fn enumerate_capture_devices_with_options(
    options: &AudioCaptureOptions,
) -> Result<Vec<AudioDeviceInfo>, AudioError>
```

- **用途**: 録音オプション（仮想デバイスバス／ターゲット／Linux 方針）に従って録音デバイス一覧を取得します。
- **引数 / 戻り値**: `options: &AudioCaptureOptions`。
- **エラー / 状態遷移**: 仮想バス接続時はバス一覧を返し、未接続かつ `Hardware` 時は `options.linux().backend()` 方針でハードウェアを列挙します。`Memory` / `Null` 時は仮想既定デバイス 1 件を返します。
- **コード例**: [コード例へ](../../examples/device/DeviceEnumeration.md#enumerate_capture_devices_with_options)

## 関連項目

- [`AudioDeviceInfo`](./AudioDeviceInfo.md)
- [`DeviceSelector`](./DeviceSelector.md)
- [`VirtualDeviceBus`](./VirtualDeviceBus.md)
- [`DeviceDirection`](./types/DeviceDirection.md)
- [`AudioOutputOptions`](../output/AudioOutputOptions.md)
- [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md)
- [`LinuxCaptureOptions`](../capture/types/LinuxCaptureOptions.md)
- [`CaptureTarget`](../capture/types/CaptureTarget.md)
- [`LinuxBackendPolicy`](../output/types/LinuxBackendPolicy.md)
- [`BackendCapabilities`](../output/BackendCapabilities.md)
- [`AudioError`](../core/types/AudioError.md)
