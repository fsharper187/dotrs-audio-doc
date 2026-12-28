[仕様トップ](../index.md) > [capture](./index.md) > AudioCaptureStream ｜ [この型のコード例一覧へ](../../examples/capture/AudioCaptureStream.md)

# `AudioCaptureStream`

> [!NOTE]
> - **定義元**: `dotrs-audio/src/capture.rs`
> - **公開経路**: `dotrs_audio::AudioCaptureStream` / `dotrs_audio::capture::AudioCaptureStream`
> - **Feature 条件**: なし（既定 Feature 非依存、`default-features = false` で常時利用可能）
> - **関連型**: [`AudioCaptureOptions`](./AudioCaptureOptions.md)、[`CaptureRingBuffer`](./CaptureRingBuffer.md)、[`CaptureResampler`](./CaptureResampler.md)、[`CaptureTarget`](./types/CaptureTarget.md)、[`CaptureMode`](./types/CaptureMode.md)、[`CaptureOverflowPolicy`](./types/CaptureOverflowPolicy.md)、[`CaptureOverrunDeclicker`](./types/CaptureOverrunDeclicker.md)、[`AudioDeviceId`](../device/types/AudioDeviceId.md)、[`ReconnectPolicy`](../device/ReconnectPolicy.md)、[`VirtualDeviceBus`](../device/VirtualDeviceBus.md)

## 概要

録音安全弁 4 点・明示デバイス選択・自動再接続・排他モードを統合した低水準録音ストリームです。実ハードウェア入力（WASAPI / PulseSocket / ALSA）に加え、ヘッドレス検証向けの `CaptureTarget::Memory`・`VirtualDeviceBus` および無音退避先の `CaptureTarget::Null` を同一 API で扱えます。

### 重要な挙動規約

- `create` で開いた直後の状態は `StreamState::Running` です。
- `DeviceFallbackPolicy::FallbackToNull` 指定時でも、以下の 5 種の設定エラー（内部 `PalError`）はフォールバックせずそのままエラーとして返却します：`UnsupportedFormat` / `InvalidConfig`（`map_pal_error` により `AudioErrorKind::InvalidSampleRate` へ写像） / `QuotaExceeded` / `DeviceInUse` / `ExclusiveModeUnavailable`。
- `FallbackToNull` による退避時は、`active_target` が `CaptureTarget::Null`、`active_device_id` が `"null:capture"`、`active_device_name` が `"Virtual Null Capture"`、`effective_share_mode` が `ShareMode::Shared`、`hardware_buffer_frames` が `None`、`is_fallback_active()` が `true` となります。
- `read_frames_f32` / `read_frames_i16` は切断後であってもリングバッファ内に未読フレームが残っていれば先に読み出し、未読が `0` フレームかつ `StreamState::Disconnected` になった時点で `AudioErrorKind::StreamDisconnected` を返します。
- 内部のポンプ分割単位（非公開定数 `CAPTURE_PUMP_CHUNK_FRAMES`）は `512` フレームです。

## 定義 / トレイト実装

```rust
pub struct AudioCaptureStream { /* 内部フィールド非公開 */ }

impl Drop for AudioCaptureStream {
    fn drop(&mut self) {
        if self.state != StreamState::Closed {
            self.close();
        }
    }
}
```

全フィールドは非公開です。ドロップ時に未クローズであれば自動的に `self.close()` が呼び出されます。

## 公開メソッド一覧

### create

```rust
pub fn create(options: &AudioCaptureOptions) -> Result<Self, AudioError>
```

- **用途**: 録音安全弁 4 点を統合してストリームを構築します。`input_gain` 検証、アプリ形式および初期デバイス形式検証、`CaptureRingBuffer` 確保、セレクタ解決、チャンクバッファ確保を実施します。
- **引数 / 戻り値**: `options: &AudioCaptureOptions`。成功時は `StreamState::Running` の `AudioCaptureStream` を返します。
- **エラー / 状態遷移**: 入力ゲイン不正・不正フォーマット・クォータ超過・デバイス不在・排他利用不可時は対応する `AudioError` を返します。ポンプバッファ長計算の桁あふれ時は `AudioErrorKind::ArithmeticOverflow` を返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#create)

### try_reconnect_now

```rust
pub fn try_reconnect_now(&mut self) -> Result<bool, AudioError>
```

- **用途**: クールダウン待機をスキップして再接続試行を即時 1 回実行します。
- **引数 / 戻り値**: 接続維持・復旧成功または Null 退避完了時は `Ok(true)`、試行継続可能な失敗時は `Ok(false)` を返します。
- **エラー / 状態遷移**: `StreamState::Closed` は `StreamClosed`、`StreamState::Disconnected` は `StreamDisconnected`。`Running` / `Paused` で切断未発生なら `Ok(true)`。成功時は `reconnect_count` を飽和加算し `reconnect_attempts` を `0` にして `Running` へ復帰します。上限到達時は `exhausted_fallback` に従い `StreamDisconnected` または Null 退避（`Ok(true)`）へ遷移します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#try_reconnect_now)

### inject_memory_device_frames_f32

```rust
pub fn inject_memory_device_frames_f32(
    &mut self,
    device_interleaved: &[f32],
) -> Result<usize, AudioError>
```

- **用途**: `CaptureTarget::Memory` 時のみ、デバイス形式のインターリーブ `f32` 波形を注入して注入フレーム数を返します。
- **引数 / 戻り値**: `device_interleaved: &[f32]`（長さはデバイスチャンネル数の倍数）。注入できたフレーム数を返します。
- **エラー / 状態遷移**: `Memory` 以外は `InvalidParameter`、チャンネル数倍数不一致は `InvalidDataLength`、`Disconnected` / `Closed` は対応エラーを返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#inject_memory_device_frames_f32)

### inject_memory_device_frames_i16

```rust
pub fn inject_memory_device_frames_i16(
    &mut self,
    device_interleaved: &[i16],
) -> Result<usize, AudioError>
```

- **用途**: `CaptureTarget::Memory` 時のみ、デバイス形式のインターリーブ `i16` 波形を注入して注入フレーム数を返します。
- **引数 / 戻り値**: `device_interleaved: &[i16]`（長さはデバイスチャンネル数の倍数）。注入できたフレーム数を返します。
- **エラー / 状態遷移**: エラー条件は [`inject_memory_device_frames_f32`](#inject_memory_device_frames_f32) と同じです。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#inject_memory_device_frames_i16)

### pending_memory_device_frames

```rust
pub fn pending_memory_device_frames(&self) -> usize
```

- **用途**: 仮想バス接続時はバス上の未処理録音フレーム数、それ以外は Memory バックエンド内の未処理フレーム数を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#pending_memory_device_frames)

### pump_device_frames

```rust
pub fn pump_device_frames(&mut self, max_device_frames: usize) -> Result<usize, AudioError>
```

- **用途**: 非ハードウェア（Memory / Null / VirtualDeviceBus）時に最大 `max_device_frames` フレームを 512 フレーム単位で汲み上げ、安全弁 1〜3 経由でリングバッファへ投入し処理済みフレーム数を返します。
- **引数 / 戻り値**: `max_device_frames: usize`。処理できたデバイスフレーム数を返します。
- **エラー / 状態遷移**: `Paused` / `Reconnecting` / `Hardware` / `max_device_frames == 0` は `Ok(0)`。`Disconnected` / `Closed` は対応エラー。仮想バス読み出し中の切断検知時は再接続または切断処理へ遷移し、そこまでの処理フレーム数を返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#pump_device_frames)

### read_frames_f32

```rust
pub fn read_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, AudioError>
```

- **用途**: アプリ形式のインターリーブ `f32` フレームをロックフリーで読み出します。
- **引数 / 戻り値**: `out_interleaved: &mut [f32]`。読み出せたアプリ形式フレーム数を返します。
- **エラー / 状態遷移**: `Closed` は `StreamClosed`。未読が `0` かつ `Disconnected` のとき `StreamDisconnected` を返します（未読が残っていれば先に読み出します）。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#read_frames_f32)

### read_frames_i16

```rust
pub fn read_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, AudioError>
```

- **用途**: アプリ形式のインターリーブ `i16` フレームを決定論変換してロックフリーで読み出します。
- **引数 / 戻り値**: `out_interleaved: &mut [i16]`。読み出せたアプリ形式フレーム数を返します。
- **エラー / 状態遷移**: エラー条件は [`read_frames_f32`](#read_frames_f32) と同じです。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#read_frames_i16)

### clear_buffer

```rust
pub fn clear_buffer(&mut self)
```

- **用途**: 内部 `CaptureRingBuffer` の未読データを空にします。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: `available_read_frames()` が `0` になります。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#clear_buffer)

### app_format

```rust
pub const fn app_format(&self) -> PcmFormat
```

- **用途**: アプリ側の出力 PCM 形式（サンプルレート・チャンネル数・`SampleFormat::F32`）を返します。
- **引数 / 戻り値**: `PcmFormat`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#app_format)

### device_format

```rust
pub const fn device_format(&self) -> PcmFormat
```

- **用途**: 現在開かれているデバイス側の入力 PCM 形式を返します。
- **引数 / 戻り値**: `PcmFormat`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#device_format)

### active_target

```rust
pub const fn active_target(&self) -> CaptureTarget
```

- **用途**: 現在稼働中の録音ターゲット種別を返します（フォールバック発生時は `CaptureTarget::Null`）。
- **引数 / 戻り値**: `CaptureTarget`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#active_target)

### active_backend

```rust
pub fn active_backend(&self) -> ActiveBackend
```

- **用途**: 実際に稼働しているバックエンド種別を返します。
- **引数 / 戻り値**: `ActiveBackend`。
- **エラー / 状態遷移**: 再接続無効かつ `FallbackToNull` でハードウェア切断検知時は `ActiveBackend::Null` を返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#active_backend)

### active_device_id

```rust
pub const fn active_device_id(&self) -> Option<&AudioDeviceId>
```

- **用途**: 現在のデバイス識別子への参照を返します。
- **引数 / 戻り値**: `Option<&AudioDeviceId>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#active_device_id)

### active_device_name

```rust
pub fn active_device_name(&self) -> Option<&str>
```

- **用途**: 現在のデバイス表示名への参照を返します。
- **引数 / 戻り値**: `Option<&str>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#active_device_name)

### effective_share_mode

```rust
pub const fn effective_share_mode(&self) -> ShareMode
```

- **用途**: 実際に適用された共有・排他モードを返します（排他失敗時の共有退避結果や仮想デバイスの排他可否を反映）。
- **引数 / 戻り値**: `ShareMode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#effective_share_mode)

### hardware_buffer_frames

```rust
pub const fn hardware_buffer_frames(&self) -> Option<u32>
```

- **用途**: ハードウェアが報告した実バッファフレーム数を返します（仮想・Null・Memory 時は `None`）。
- **引数 / 戻り値**: `Option<u32>`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#hardware_buffer_frames)

### capture_mode

```rust
pub const fn capture_mode(&self) -> CaptureMode
```

- **用途**: 構成された録音モード（`Microphone` / `Loopback`）を返します。
- **引数 / 戻り値**: `CaptureMode`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#capture_mode)

### is_fallback_active

```rust
pub const fn is_fallback_active(&self) -> bool
```

- **用途**: Null ターゲットへフォールバック稼働中かどうかを返します。
- **引数 / 戻り値**: `bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#is_fallback_active)

### is_reconnecting

```rust
pub const fn is_reconnecting(&self) -> bool
```

- **用途**: 現在 `StreamState::Reconnecting` 状態かどうかを返します。
- **引数 / 戻り値**: `bool`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#is_reconnecting)

### reconnect_count

```rust
pub const fn reconnect_count(&self) -> u64
```

- **用途**: 再接続に成功した累計回数を返します（飽和加算）。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#reconnect_count)

### reconnect_attempts

```rust
pub const fn reconnect_attempts(&self) -> u32
```

- **用途**: 現在の再接続サイクルにおける失敗試行回数を返します（成功時に `0` リセット）。
- **引数 / 戻り値**: `u32`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#reconnect_attempts)

### state

```rust
pub fn state(&self) -> StreamState
```

- **用途**: 現在のストリーム状態を返します。
- **引数 / 戻り値**: `StreamState`。
- **エラー / 状態遷移**: ハードウェア切断検知かつ再接続無効・`ReturnError` 時は `StreamState::Disconnected` を返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#state)

### pause

```rust
pub fn pause(&mut self) -> Result<(), AudioError>
```

- **用途**: 録音を一時停止します。
- **引数 / 戻り値**: 成功時は `Ok(())`。
- **エラー / 状態遷移**: `Running` は `Paused` へ遷移しバックエンドも一時停止。`Paused` / `Reconnecting` は no-op で `Ok(())`。`Disconnected` / `Closed` は対応エラーを返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#pause)

### resume

```rust
pub fn resume(&mut self) -> Result<(), AudioError>
```

- **用途**: 一時停止状態から録音を再開します。
- **引数 / 戻り値**: 成功時は `Ok(())`。
- **エラー / 状態遷移**: `Paused` でバックエンド再開後も `Paused` のままなら `Running` へ遷移。`Running` / `Reconnecting` は `Ok(())`。`Disconnected` / `Closed` は対応エラーを返します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#resume)

### close

```rust
pub fn close(&mut self)
```

- **用途**: ストリームを `StreamState::Closed` へ遷移し、再接続タイマー破棄およびバックエンドクローズを行います。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: 複数回呼び出しても安全です。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#close)

### simulate_disconnect

```rust
pub fn simulate_disconnect(&mut self)
```

- **用途**: 切断検知フローを決定論的に発火させます。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: `Closed` 時は no-op。再接続有効なら `Reconnecting`、無効時は `fallback_policy` に従い `Disconnected` または Null 退避へ遷移します。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#simulate_disconnect)

### available_read_frames

```rust
pub fn available_read_frames(&self) -> usize
```

- **用途**: リングバッファから現在読み出し可能なアプリ形式フレーム数を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#available_read_frames)

### buffered_frames

```rust
pub fn buffered_frames(&self) -> usize
```

- **用途**: [`available_read_frames`](#available_read_frames) の別名です。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#buffered_frames)

### available_write_frames

```rust
pub fn available_write_frames(&self) -> usize
```

- **用途**: リングバッファに現在書き込み可能な空きフレーム数を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#available_write_frames)

### buffer_capacity_frames

```rust
pub const fn buffer_capacity_frames(&self) -> usize
```

- **用途**: リングバッファの実容量フレーム数（2 の冪乗へ切り上げ済み）を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#buffer_capacity_frames)

### buffer_fill_ratio

```rust
pub fn buffer_fill_ratio(&self) -> f32
```

- **用途**: リングバッファの充填率を返します。
- **引数 / 戻り値**: `0.0..=1.0` の `f32`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#buffer_fill_ratio)

### captured_device_frames

```rust
pub fn captured_device_frames(&self) -> u64
```

- **用途**: バックエンド捕捉フレーム数と仮想バス捕捉フレーム数の合計を飽和加算で返します。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#captured_device_frames)

### captured_app_frames

```rust
pub fn captured_app_frames(&self) -> u64
```

- **用途**: アプリ側リングバッファへ書き込まれた累計フレーム数を返します。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#captured_app_frames)

### overrun_frames

```rust
pub fn overrun_frames(&self) -> u64
```

- **用途**: オーバーランにより破棄された累計フレーム数を返します。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/AudioCaptureStream.md#overrun_frames)

## 関連項目

- [`AudioCaptureOptions`](./AudioCaptureOptions.md)
- [`CaptureRingBuffer`](./CaptureRingBuffer.md)
- [`CaptureResampler`](./CaptureResampler.md)
- [`CaptureTarget`](./types/CaptureTarget.md)
- [`CaptureMode`](./types/CaptureMode.md)
- [`CaptureOverflowPolicy`](./types/CaptureOverflowPolicy.md)
- [`CaptureOverrunDeclicker`](./types/CaptureOverrunDeclicker.md)
- [`DeviceEnumeration`](../device/DeviceEnumeration.md)
- [`ReconnectPolicy`](../device/ReconnectPolicy.md)
- [`VirtualDeviceBus`](../device/VirtualDeviceBus.md)
- [`AudioOutputStream`](../output/AudioOutputStream.md)
- [`StreamState`](../output/types/StreamState.md)
- [`ActiveBackend`](../output/types/ActiveBackend.md)
- [`ShareMode`](../output/types/ShareMode.md)
- [`DeviceFallbackPolicy`](../output/types/DeviceFallbackPolicy.md)
- [`PcmFormat`](../core/PcmFormat.md)
- [`CoreWavExport`](../core/CoreWavExport.md)
- [`AudioError`](../core/types/AudioError.md)
- [`AudioMixer`](../mixer/AudioMixer.md)
