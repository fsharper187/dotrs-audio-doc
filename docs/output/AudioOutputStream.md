[仕様トップ](../index.md) > [output](./index.md) > AudioOutputStream ｜ [この型のコード例一覧へ](../../examples/output/AudioOutputStream.md)

# AudioOutputStream

安全弁 1〜4、明示デバイス選択、自動再接続、および排他モードを統合した低水準オーディオ出力ストリームです。アプリ側の PCM 形式（常に `SampleFormat::F32`）とデバイス側の PCM 形式の差を内部レンダーパイプラインで吸収し、SPSC リングバッファ経由で出力シンクまたは仮想デバイスバスへ送出します。

* **定義元：** `dotrs-audio::stream::AudioOutputStream`（`C:\dev\dotrs-audio\crates\dotrs-audio\src\stream.rs`）
* **再エクスポート：** `dotrs_audio::AudioOutputStream`、`dotrs_audio::stream::AudioOutputStream`
* **Feature 条件：** 常時有効
* **ライセンス：** `MITNC-1.0 OR Commercial`（デュアルライセンス）

---

## 型定義・トレイト実装

```rust
pub struct AudioOutputStream { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Drop`（ドロップ時に `self.state != StreamState::Closed` であれば `self.close()` を呼び出し、再接続タイマーを破棄してシンクを閉じます）

### 内部動作と安全弁

* 内部のスタック・チャンク定数として、`PUMP_CHUNK_FRAMES = 512`（`pump_device_frames` の 1 回あたり処理フレーム上限）および `SYNTH_STACK_SAMPLES = 512`（`render_synth_frames` / `fill_from_synth` / `write_sfx_oneshot` のヒープ確保ゼロ直送用スタックバッファ長）を使用します。
* `OutputTarget::Memory` または仮想バス接続時（および Null フォールバック時）は、`pump_device_frames` を呼び出すことで安全弁 1（[StreamingResampler](../core/StreamingResampler.md) とチャンネルマッピング）、安全弁 2（[DeclickAttenuator](../core/DeclickAttenuator.md) による枯渇時の脱クリック減衰とアンダーラン記録）、安全弁 3（[SampleSanitizer](../core/SampleSanitizer.md) による NaN / Inf / 範囲外クランプ）が順に適用されます。
* ハードウェア出力時は独立したワーカースレッド上で同じレンダーパイプラインが駆動され、安全弁 4（切断・再接続・Null フォールバック）によりライフサイクルが保護されます。
* `create` 時に [DeviceFallbackPolicy](./types/DeviceFallbackPolicy.md) が `FallbackToNull` であっても、次の構成系 `PalError` はフォールバックせずにエラーのまま返されます。
  * `UnsupportedFormat`（`AudioErrorKind::UnsupportedFormat`）
  * `InvalidConfig`（`AudioErrorKind::InvalidSampleRate` に変換）
  * `QuotaExceeded`（`AudioErrorKind::QuotaExceeded`）
  * `DeviceInUse`（`AudioErrorKind::DeviceInUse`）
  * `ExclusiveModeUnavailable`（`AudioErrorKind::ExclusiveModeUnavailable`）

---

## 公開メソッド・関連関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, AudioError>` | オプションに基づき出力ストリームを構築 | [例](../../examples/output/AudioOutputStream.md#create) |
| `try_reconnect_now` | `Result<bool, AudioError>` | クールダウンを待たず再接続を即時 1 回試行 | [例](../../examples/output/AudioOutputStream.md#try_reconnect_now) |
| `write_frames_f32` | `Result<usize, AudioError>` | インターリーブ `f32` フレームを書き込み | [例](../../examples/output/AudioOutputStream.md#write_frames_f32) |
| `write_frames_i16` | `Result<usize, AudioError>` | インターリーブ `i16` フレームを書き込み | [例](../../examples/output/AudioOutputStream.md#write_frames_i16) |
| `render_synth_frames` | `Result<usize, AudioError>` | `SynthSource` から最大 `max_frames` をヒープ確保ゼロで直送 | [例](../../examples/output/AudioOutputStream.md#render_synth_frames) |
| `fill_from_synth` | `Result<usize, AudioError>` | 目標滞留フレーム数までの不足分を `SynthSource` から補充 | [例](../../examples/output/AudioOutputStream.md#fill_from_synth) |
| `write_sfx_oneshot` | `Result<usize, AudioError>` | ワンショット SE パッチをヒープ確保ゼロで直送 | [例](../../examples/output/AudioOutputStream.md#write_sfx_oneshot) |
| `pump_device_frames` | `Result<usize, AudioError>` | 安全弁 1〜3 を通して指定フレームをシンク／仮想バスへ送出 | [例](../../examples/output/AudioOutputStream.md#pump_device_frames) |
| `app_format` | `PcmFormat` | アプリ側 PCM フォーマットを取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#app_format) |
| `device_format` | `PcmFormat` | 稼働中のデバイス側 PCM フォーマットを取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#device_format) |
| `active_target` | `OutputTarget` | 現在の出力ターゲット種別を取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#active_target) |
| `active_backend` | `ActiveBackend` | 実際に稼働しているバックエンド種別を取得 | [例](../../examples/output/AudioOutputStream.md#active_backend) |
| `active_device_id` | `Option<&AudioDeviceId>` | 接続中デバイスの検証済み ID を取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#active_device_id) |
| `active_device_name` | `Option<&str>` | 接続中デバイスの表示名を取得 | [例](../../examples/output/AudioOutputStream.md#active_device_name) |
| `effective_share_mode` | `ShareMode` | 実際に確定した共有・排他モードを取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#effective_share_mode) |
| `hardware_buffer_frames` | `Option<u32>` | ハードウェア側バッファフレーム数を取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#hardware_buffer_frames) |
| `is_fallback_active` | `bool` | Null フォールバック退避中か判定（`const fn`） | [例](../../examples/output/AudioOutputStream.md#is_fallback_active) |
| `is_reconnecting` | `bool` | 再接続中状態か判定（`const fn`） | [例](../../examples/output/AudioOutputStream.md#is_reconnecting) |
| `reconnect_count` | `u64` | 累計再接続成功回数を取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#reconnect_count) |
| `reconnect_attempts` | `u32` | 現在の再接続シーケンスでの失敗試行回数を取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#reconnect_attempts) |
| `state` | `StreamState` | 現在のライフサイクル状態を取得 | [例](../../examples/output/AudioOutputStream.md#state) |
| `pause` | `()` | `Running` 状態から一時停止へ遷移 | [例](../../examples/output/AudioOutputStream.md#pause) |
| `resume` | `()` | `Paused` 状態から再生状態へ再開 | [例](../../examples/output/AudioOutputStream.md#resume) |
| `close` | `()` | ストリームを閉じる（冪等） | [例](../../examples/output/AudioOutputStream.md#close) |
| `simulate_disconnect` | `()` | テスト・決定論検証用に切断／再接続遷移を強制発生 | [例](../../examples/output/AudioOutputStream.md#simulate_disconnect) |
| `buffered_frames` | `usize` | リングバッファ内の読み出し待ちフレーム数を取得 | [例](../../examples/output/AudioOutputStream.md#buffered_frames) |
| `available_write_frames` | `usize` | リングバッファ内の空き書き込みフレーム数を取得 | [例](../../examples/output/AudioOutputStream.md#available_write_frames) |
| `buffer_capacity_frames` | `usize` | リングバッファ実容量（2 の冪乗）フレーム数を取得（`const fn`） | [例](../../examples/output/AudioOutputStream.md#buffer_capacity_frames) |
| `buffer_fill_ratio` | `f32` | リングバッファ充填率（`0.0..=1.0`）を取得 | [例](../../examples/output/AudioOutputStream.md#buffer_fill_ratio) |
| `rendered_device_frames` | `u64` | シンク側で累計レンダリングされたフレーム数を取得 | [例](../../examples/output/AudioOutputStream.md#rendered_device_frames) |
| `underrun_frames` | `u64` | 安全弁 2 が記録した累計アンダーランフレーム数を取得 | [例](../../examples/output/AudioOutputStream.md#underrun_frames) |
| `captured_device_samples` | `&[f32]` | 捕捉済みのデバイス側インターリーブサンプル参照を取得 | [例](../../examples/output/AudioOutputStream.md#captured_device_samples) |
| `take_captured_device_samples` | `Vec<f32>` | 捕捉済みサンプル列を取り出して内部バッファを空化 | [例](../../examples/output/AudioOutputStream.md#take_captured_device_samples) |

---

## 公開メソッド・関連関数詳細

### create

```rust
pub fn create(options: &AudioOutputOptions) -> Result<Self, AudioError>
```

指定された [AudioOutputOptions](./AudioOutputOptions.md) で出力ストリームを構築します。

* アプリ側フォーマット（常に `SampleFormat::F32`）と初期デバイス側フォーマット（`simulated_device_format()` が指定されていればその値、未指定ならアプリ側と同一）、および [PcmRingBuffer](../core/PcmRingBuffer.md) をクォータ検証付きで構築します。
* 仮想バスまたは `options.target()` の出力先を開きます。オープンエラーが非フォールバック構成エラー（`UnsupportedFormat`, `InvalidConfig`, `QuotaExceeded`, `DeviceInUse`, `ExclusiveModeUnavailable`）でない場合、かつ `DeviceFallbackPolicy::FallbackToNull` のときは Null シンク（デバイス ID `"null:output"`、表示名 `"Virtual Null Output"`、共有モード `ShareMode::Shared`）へ退避し、`is_fallback_active() == true` となります。
* チャンクバッファ長 `512 * device_channels` の乗算が桁あふれした場合は `AudioErrorKind::ArithmeticOverflow` を返します。
* 戻り値エラー：クォータ超過・不正なサンプルレートやチャンネル数・構成エラー・`ReturnError` 方針時のオープン失敗（[AudioError](../core/types/AudioError.md)）。
* コード例：[create の使用例](../../examples/output/AudioOutputStream.md#create)

### try_reconnect_now

```rust
pub fn try_reconnect_now(&mut self) -> Result<bool, AudioError>
```

クールダウン待機をスキップして、[ReconnectPolicy](../device/ReconnectPolicy.md) のモードに従い再接続を即時 1 回試行します。

* `StreamState::Closed` の場合は `AudioErrorKind::StreamClosed`、`StreamState::Disconnected` の場合は `AudioErrorKind::StreamDisconnected` を返します。
* `Running` または `Paused` で切断が検知されない場合は再接続を行わず `Ok(true)` を返します。
* 再接続成功時は `device_chunk_buf` を新デバイスチャンネル数に合わせて再調整し、`fallback_active` を `false`、`reconnect_attempts` を `0`、`reconnect_count` を `+1`、状態を `Running` へ遷移させて `Ok(true)` を返します。
* 失敗時は `reconnect_attempts` を加算します。`max_attempts()` に到達した場合は `exhausted_fallback()` に従い、`ReturnError` なら `Disconnected` へ遷移して `Err(StreamDisconnected)`、`FallbackToNull` なら Null シンクへ退避して `Ok(true)` を返します。未到達であればタイマーを再始動して `Ok(false)` を返します。
* コード例：[try_reconnect_now の使用例](../../examples/output/AudioOutputStream.md#try_reconnect_now)

### write_frames_f32

```rust
pub fn write_frames_f32(&mut self, interleaved: &[f32]) -> Result<usize, AudioError>
```

切断同期と状態検証を行ったうえで、アプリ形式のインターリーブ `f32` フレーム列を内部リングバッファへ書き込みます。

* `app_format().channels() == 0` または `interleaved.len() % channels != 0` の場合は `AudioErrorKind::InvalidDataLength` を返します。
* `Disconnected` / `Closed` 状態ではそれぞれ `StreamDisconnected` / `StreamClosed` を返します。`Running` / `Paused` / `Reconnecting` の各状態では書き込み可能です。
* 戻り値：実際にリングバッファへ書き込まれたフレーム数。
* コード例：[write_frames_f32 の使用例](../../examples/output/AudioOutputStream.md#write_frames_f32)

### write_frames_i16

```rust
pub fn write_frames_i16(&mut self, interleaved: &[i16]) -> Result<usize, AudioError>
```

切断同期と状態検証を行ったうえで、アプリ形式のインターリーブ `i16` フレーム列を内部で `f32` に変換しつつリングバッファへ書き込みます。

* チャンネル境界検証（`InvalidDataLength`）および状態エラー条件（`StreamDisconnected` / `StreamClosed`）は `write_frames_f32` と同一です。
* 戻り値：実際にリングバッファへ書き込まれたフレーム数。
* コード例：[write_frames_i16 の使用例](../../examples/output/AudioOutputStream.md#write_frames_i16)

### render_synth_frames

```rust
pub fn render_synth_frames(
    &mut self,
    synth: &mut impl SynthSource,
    max_frames: usize,
) -> Result<usize, AudioError>
```

任意の [SynthSource](../synth/types/SynthSource.md) から、リングバッファ空き容量と `max_frames` の最小値だけを `512` サンプルのスタックバッファ経由でヒープ確保ゼロ直送します。

* `synth.channels() != app_format.channels()`、または `512 / channels == 0` の場合は `AudioErrorKind::InvalidChannelCount` を返します。
* `channels == 0` または `max_frames == 0` の場合は `Ok(0)` を返します。
* `SynthSource` が返した `SynthError` は `map_synth_error` で [AudioError](../core/types/AudioError.md) へ変換して返します。
* 戻り値：実際にリングバッファへ書き込まれたフレーム数。
* コード例：[render_synth_frames の使用例](../../examples/output/AudioOutputStream.md#render_synth_frames)

### fill_from_synth

```rust
pub fn fill_from_synth(
    &mut self,
    synth: &mut impl SynthSource,
    target_buffered_frames: usize,
) -> Result<usize, AudioError>
```

現在の `buffered_frames()` が `target_buffered_frames` 未満のとき、その不足分だけ [SynthSource](../synth/types/SynthSource.md) からヒープ確保ゼロ直送で自動補充します。

* 既に `buffered_frames() >= target_buffered_frames` であれば何もせず `Ok(0)` を返します。
* チャンネル数不一致は `AudioErrorKind::InvalidChannelCount` を返します。
* コード例：[fill_from_synth の使用例](../../examples/output/AudioOutputStream.md#fill_from_synth)

### write_sfx_oneshot

```rust
pub fn write_sfx_oneshot(
    &mut self,
    patch: &SynthPatch,
    max_frames: usize,
) -> Result<usize, AudioError>
```

ワンショット効果音用の [SynthPatch](../synth/SynthPatch.md) を `SynthVoice::trigger_oneshot(patch)` で鳴らし、`512` サンプルのスタックバッファ経由でモノラル波形を全アプリチャンネルへ複製してリングバッファへ直送します。

* `patch.adsr().sustain_hold_secs().is_none()` の場合は、`max_frames.saturating_mul(3) / 4` フレーム目で自動的に `note_off()` を発火させてリリースフェーズへ移行します。
* `channels == 0` または `max_frames == 0` の場合は `Ok(0)`、`512 / channels == 0` の場合は `AudioErrorKind::InvalidChannelCount` を返します。
* ボイスが終了するか、空き容量・`max_frames` の上限に達した時点で終了し、書き込んだフレーム数を返します。
* コード例：[write_sfx_oneshot の使用例](../../examples/output/AudioOutputStream.md#write_sfx_oneshot)

### pump_device_frames

```rust
pub fn pump_device_frames(&mut self, device_frames: usize) -> Result<usize, AudioError>
```

`OutputTarget::Memory`、`OutputTarget::Null`、または仮想バス出力時に、指定されたデバイス側フレーム数を安全弁 1〜3 を通してシンク／仮想バスへ送出します。

* 呼び出し前に切断同期と自動再接続判定を実行します。
* `Running` 以外の状態のうち、`Paused` と `Reconnecting` では `Ok(0)`、`Disconnected` は `StreamDisconnected`、`Closed` は `StreamClosed` を返します。
* `active_target() == OutputTarget::Hardware`（独立スレッド駆動）または `device_frames == 0` のときは `Ok(0)` を返します。
* 仮想バスへの書き込みで `StreamDisconnected` が返された場合は切断／再接続遷移を行い、その時点までに書き込み済みのフレーム数を `Ok(total_written)` として返します。
* コード例：[pump_device_frames の使用例](../../examples/output/AudioOutputStream.md#pump_device_frames)

### app_format

```rust
pub const fn app_format(&self) -> PcmFormat
```

アプリ側の [PcmFormat](../core/PcmFormat.md)（常に `SampleFormat::F32`）を返します。

* コード例：[app_format の使用例](../../examples/output/AudioOutputStream.md#app_format)

### device_format

```rust
pub const fn device_format(&self) -> PcmFormat
```

実際に稼働しているデバイス側の [PcmFormat](../core/PcmFormat.md) を返します。再接続やデバイス切り替えで変更される場合があります。

* コード例：[device_format の使用例](../../examples/output/AudioOutputStream.md#device_format)

### active_target

```rust
pub const fn active_target(&self) -> OutputTarget
```

現在の [OutputTarget](./types/OutputTarget.md) を返します。Null フォールバック退避中は `OutputTarget::Null` になります。

* コード例：[active_target の使用例](../../examples/output/AudioOutputStream.md#active_target)

### active_backend

```rust
pub fn active_backend(&self) -> ActiveBackend
```

現在実際に稼働している [ActiveBackend](./types/ActiveBackend.md) を返します。ハードウェア出力が切断済みで、再接続無効かつ `DeviceFallbackPolicy::FallbackToNull` の即時判定時は `ActiveBackend::Null` を返します。

* コード例：[active_backend の使用例](../../examples/output/AudioOutputStream.md#active_backend)

### active_device_id

```rust
pub const fn active_device_id(&self) -> Option<&AudioDeviceId>
```

接続中デバイスの検証済み [AudioDeviceId](../device/types/AudioDeviceId.md) への参照を返します。未取得の場合は `None` です。

* コード例：[active_device_id の使用例](../../examples/output/AudioOutputStream.md#active_device_id)

### active_device_name

```rust
pub fn active_device_name(&self) -> Option<&str>
```

接続中デバイスの表示名を返します。未取得の場合は `None` です。

* コード例：[active_device_name の使用例](../../examples/output/AudioOutputStream.md#active_device_name)

### effective_share_mode

```rust
pub const fn effective_share_mode(&self) -> ShareMode
```

実際に確定した [ShareMode](./types/ShareMode.md) を返します。排他モード失敗時の共有モード自動退避や Null 退避が発生した場合は `ShareMode::Shared` になります。

* コード例：[effective_share_mode の使用例](../../examples/output/AudioOutputStream.md#effective_share_mode)

### hardware_buffer_frames

```rust
pub const fn hardware_buffer_frames(&self) -> Option<u32>
```

ハードウェア出力時のバッファフレーム数を返します。`OutputTarget::Memory`、`OutputTarget::Null`、および仮想バス出力では `None` です。

* コード例：[hardware_buffer_frames の使用例](../../examples/output/AudioOutputStream.md#hardware_buffer_frames)

### is_fallback_active

```rust
pub const fn is_fallback_active(&self) -> bool
```

Null シンクへのフォールバック退避中であるかを返します。

* コード例：[is_fallback_active の使用例](../../examples/output/AudioOutputStream.md#is_fallback_active)

### is_reconnecting

```rust
pub const fn is_reconnecting(&self) -> bool
```

現在の状態が `StreamState::Reconnecting` であるかを返します。

* コード例：[is_reconnecting の使用例](../../examples/output/AudioOutputStream.md#is_reconnecting)

### reconnect_count

```rust
pub const fn reconnect_count(&self) -> u64
```

ストリーム生成以降の累計再接続成功回数を返します。

* コード例：[reconnect_count の使用例](../../examples/output/AudioOutputStream.md#reconnect_count)

### reconnect_attempts

```rust
pub const fn reconnect_attempts(&self) -> u32
```

現在の再接続シーケンスにおける失敗試行回数を返します。再接続成功時または新たな切断遷移時に `0` へ戻ります。

* コード例：[reconnect_attempts の使用例](../../examples/output/AudioOutputStream.md#reconnect_attempts)

### state

```rust
pub fn state(&self) -> StreamState
```

現在の [StreamState](./types/StreamState.md) を返します。ハードウェア出力が切断済みで、`Closed` でも `Reconnecting` でもなく、再接続無効かつ `DeviceFallbackPolicy::ReturnError` の即時判定時は `StreamState::Disconnected` を返します。

* コード例：[state の使用例](../../examples/output/AudioOutputStream.md#state)

### pause

```rust
pub fn pause(&mut self)
```

切断同期を実行した後、`StreamState::Running` であれば `StreamState::Paused` へ遷移し、内部シンクを一時停止します。

* コード例：[pause の使用例](../../examples/output/AudioOutputStream.md#pause)

### resume

```rust
pub fn resume(&mut self)
```

切断同期を実行した後、`StreamState::Paused` であれば内部シンクを再開し、切断が発生していなければ `StreamState::Running` へ戻します。

* コード例：[resume の使用例](../../examples/output/AudioOutputStream.md#resume)

### close

```rust
pub fn close(&mut self)
```

状態を `StreamState::Closed` へ遷移させ、再接続タイマーを破棄して内部シンクを閉じます。複数回呼び出しても安全な冪等操作です。

* コード例：[close の使用例](../../examples/output/AudioOutputStream.md#close)

### simulate_disconnect

```rust
pub fn simulate_disconnect(&mut self)
```

テストおよび決定論検証のために、切断遷移（再接続有効時は `Reconnecting`、無効時は方針に従い `Disconnected` または Null 退避）を強制発生させます。

* コード例：[simulate_disconnect の使用例](../../examples/output/AudioOutputStream.md#simulate_disconnect)

### buffered_frames

```rust
pub fn buffered_frames(&self) -> usize
```

内部リングバッファ内の読み出し待ちフレーム数を返します。

* コード例：[buffered_frames の使用例](../../examples/output/AudioOutputStream.md#buffered_frames)

### available_write_frames

```rust
pub fn available_write_frames(&self) -> usize
```

内部リングバッファ内の空き書き込み可能フレーム数を返します。

* コード例：[available_write_frames の使用例](../../examples/output/AudioOutputStream.md#available_write_frames)

### buffer_capacity_frames

```rust
pub const fn buffer_capacity_frames(&self) -> usize
```

内部リングバッファの実容量フレーム数（2 の冪乗に切り上げられた値）を返します。

* コード例：[buffer_capacity_frames の使用例](../../examples/output/AudioOutputStream.md#buffer_capacity_frames)

### buffer_fill_ratio

```rust
pub fn buffer_fill_ratio(&self) -> f32
```

内部リングバッファの充填率を `0.0..=1.0` の範囲で返します。

* コード例：[buffer_fill_ratio の使用例](../../examples/output/AudioOutputStream.md#buffer_fill_ratio)

### rendered_device_frames

```rust
pub fn rendered_device_frames(&self) -> u64
```

シンク側で累計レンダリングされたデバイス側フレーム数を返します。Null フォールバック時にも退避前の累計値は引き継がれます。

* コード例：[rendered_device_frames の使用例](../../examples/output/AudioOutputStream.md#rendered_device_frames)

### underrun_frames

```rust
pub fn underrun_frames(&self) -> u64
```

安全弁 2（[DeclickAttenuator](../core/DeclickAttenuator.md)）が記録した累計アンダーランフレーム数を返します。

* コード例：[underrun_frames の使用例](../../examples/output/AudioOutputStream.md#underrun_frames)

### captured_device_samples

```rust
pub fn captured_device_samples(&self) -> &[f32]
```

`OutputTarget::Memory` で捕捉済みのデバイス側インターリーブサンプル参照を返します（Memory 以外のシンクでは空スライスです）。仮想バス経由の捕捉サンプルは [VirtualDeviceBus](../device/VirtualDeviceBus.md) 側からも確認できます。

* コード例：[captured_device_samples の使用例](../../examples/output/AudioOutputStream.md#captured_device_samples)

### take_captured_device_samples

```rust
pub fn take_captured_device_samples(&mut self) -> Vec<f32>
```

`OutputTarget::Memory` で捕捉済みのデバイス側インターリーブサンプル列を取り出し、内部バッファを空にします（Memory 以外では空の `Vec` を返します）。

* コード例：[take_captured_device_samples の使用例](../../examples/output/AudioOutputStream.md#take_captured_device_samples)

---

## 関連項目

* 出力オプション：[AudioOutputOptions](./AudioOutputOptions.md)
* 対になる入力ストリーム：[AudioCaptureStream](../capture/AudioCaptureStream.md)
* 仮想ホットプラグ検証：[VirtualDeviceBus](../device/VirtualDeviceBus.md)
* ミキサー接続：[AudioMixer](../mixer/AudioMixer.md)
* シーケンサ接続：[ChiptuneSequencer](../sequencer/ChiptuneSequencer.md)、[SynthSequencer](../sequencer/SynthSequencer.md)
* デコーダ接続：[DecoderStreamBridge](../codec/DecoderStreamBridge.md)
