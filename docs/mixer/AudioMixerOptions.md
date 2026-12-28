[仕様トップ](../index.md) > [mixer](./index.md) > AudioMixerOptions ｜ [この型のコード例一覧へ](../../examples/mixer/AudioMixerOptions.md)

# AudioMixerOptions

[`AudioMixer`](./AudioMixer.md) の構築時設定を保持するビルダ型です。出力サンプルレート・チャンネル数・ボイスプール上限・SPSC コマンドリング容量・ボイススチール方針・パン則・パラメータ平滑化長・マスターリミッタ・ソフトクリッパ・統合シンセ有効フラグ・クォータ・出力デバイス選択・再接続ポリシーを一括管理します。

* **再エクスポート：** `dotrs_audio::AudioMixerOptions` / `dotrs_audio::mixer::AudioMixerOptions`
* **定義元：** `crates/dotrs-audio/src/mixer/options.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Debug, PartialEq)]
pub struct AudioMixerOptions { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`
* **トレイト実装：** `Default`（`AudioMixerOptions::new()` を返します）

## 既定値一覧

| 項目 | 既定値 |
| :--- | :--- |
| `sample_rate` | `48_000` |
| `channels` | `2` |
| `max_synth_voices` | `16` |
| `max_clip_voices` | `16` |
| `command_queue_capacity` | `256` |
| `steal_policy` | `VoiceStealPolicy::StealOldest` |
| `pan_law` | `PanLaw::ConstantPower` |
| `parameter_smoothing_frames` | `32` |
| `limiter` | `MasterLimiterConfig::new()` |
| `soft_clip_mode` | `SoftClipMode::PolynomialCubic` |
| `chiptune_enabled` | `true` |
| `general_synth_enabled` | `true` |
| `quota` | `AudioQuota::new()` |
| `device` | `DeviceSelector::new()` |
| `reconnect_policy` | `ReconnectPolicy::new()` |

## 関連する補助型

* [`VoiceStealPolicy`](./types/VoiceStealPolicy.md) — ボイススチール方針
* [`PanLaw`](./types/PanLaw.md) — ステレオ定位パン則
* [`MasterLimiterConfig` / `SoftClipMode`](./types/MasterLimiterTypes.md) — マスター保護段設定
* [`AudioQuota`](../core/AudioQuota.md) — クォータ検証設定
* [`DeviceSelector`](../device/DeviceSelector.md) / [`AudioDeviceId`](../device/types/AudioDeviceId.md) — 出力デバイス選択
* [`ReconnectPolicy`](../device/ReconnectPolicy.md) — 自動再接続ポリシー

## 公開メソッド

### new

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#new)

```rust
pub const fn new() -> Self
```

上記の既定値を持つ `AudioMixerOptions` を構築します。

### with_sample_rate

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_sample_rate)

```rust
pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self
```

出力サンプルレート（Hz）を設定します。実際の有効範囲検証は [`AudioMixer::create`](./AudioMixer.md#create) 時に `AudioQuota` で行われます。

### with_channels

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_channels)

```rust
pub const fn with_channels(mut self, channels: u16) -> Self
```

出力チャンネル数を設定します。`AudioMixer::create` が受け付ける値は `1` または `2` のみです。

### with_max_synth_voices

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_max_synth_voices)

```rust
pub const fn with_max_synth_voices(mut self, max_synth_voices: usize) -> Self
```

シンセボイスプールの最大同時発音数を設定します。`max_clip_voices` との合計が `AudioQuota::validate_mixer_voices` で検証されます。

### with_max_clip_voices

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_max_clip_voices)

```rust
pub const fn with_max_clip_voices(mut self, max_clip_voices: usize) -> Self
```

PCM クリップボイスプールの最大同時発音数を設定します。

### with_command_queue_capacity

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_command_queue_capacity)

```rust
pub const fn with_command_queue_capacity(mut self, capacity: usize) -> Self
```

内部 SPSC コマンドリングの最小容量を設定します。実際の容量は 2 の冪乗へ切り上げられます。

### with_steal_policy

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_steal_policy)

```rust
pub const fn with_steal_policy(mut self, policy: VoiceStealPolicy) -> Self
```

ボイスプール満杯時の [`VoiceStealPolicy`](./types/VoiceStealPolicy.md) を設定します。

### with_pan_law

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_pan_law)

```rust
pub const fn with_pan_law(mut self, pan_law: PanLaw) -> Self
```

全バス・全ボイスに適用する [`PanLaw`](./types/PanLaw.md) を設定します。

### with_parameter_smoothing_frames

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_parameter_smoothing_frames)

```rust
pub const fn with_parameter_smoothing_frames(mut self, frames: u32) -> Self
```

バスゲイン・パン・ミュート変更時の線形補間スムージング長（フレーム数）を設定します。`0` を指定すると即時反映されます。

### with_limiter

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_limiter)

```rust
pub const fn with_limiter(mut self, limiter: MasterLimiterConfig) -> Self
```

初期 [`MasterLimiterConfig`](./types/MasterLimiterTypes.md) を設定します。

### with_soft_clip_mode

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_soft_clip_mode)

```rust
pub const fn with_soft_clip_mode(mut self, mode: SoftClipMode) -> Self
```

初期 [`SoftClipMode`](./types/MasterLimiterTypes.md) を設定します。

### with_chiptune_enabled

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_chiptune_enabled)

```rust
pub const fn with_chiptune_enabled(mut self, enabled: bool) -> Self
```

統合 [`ChiptuneSynth`](../synth/ChiptuneSynth.md) の初期描画有効／無効を設定します。

### with_general_synth_enabled

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_general_synth_enabled)

```rust
pub const fn with_general_synth_enabled(mut self, enabled: bool) -> Self
```

統合 [`GeneralSynth`](../synth/GeneralSynth.md) の初期描画有効／無効を設定します。

### with_quota

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: AudioQuota) -> Self
```

構築・パッチ登録・クリップ登録・MML コンパイルで共通利用する [`AudioQuota`](../core/AudioQuota.md) を設定します。

### with_device

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_device)

```rust
pub fn with_device(mut self, selector: DeviceSelector) -> Self
```

[`AudioMixer::create_with_output`](./AudioMixer.md#create_with_output) で使用する出力デバイス選択条件（[`DeviceSelector`](../device/DeviceSelector.md)）を設定します。

### with_device_id

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_device_id)

```rust
pub fn with_device_id(mut self, id: AudioDeviceId) -> Self
```

[`AudioDeviceId`](../device/types/AudioDeviceId.md) を `DeviceSelector::from_id(id)` として設定します。

### clear_device

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#clear_device)

```rust
pub fn clear_device(mut self) -> Self
```

明示的なデバイス指定を解除し、`DeviceSelector::SystemDefault` へ戻します。

### with_reconnect_policy

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#with_reconnect_policy)

```rust
pub const fn with_reconnect_policy(mut self, policy: ReconnectPolicy) -> Self
```

`AudioMixer::create_with_output` で出力ストリームへ引き継ぐ [`ReconnectPolicy`](../device/ReconnectPolicy.md) を設定します。

### sample_rate

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

設定済みのサンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#channels)

```rust
pub const fn channels(&self) -> u16
```

設定済みの出力チャンネル数を返します。

### max_synth_voices

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#max_synth_voices)

```rust
pub const fn max_synth_voices(&self) -> usize
```

設定済みのシンセボイスプール上限を返します。

### max_clip_voices

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#max_clip_voices)

```rust
pub const fn max_clip_voices(&self) -> usize
```

設定済みの PCM クリップボイスプール上限を返します。

### command_queue_capacity

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#command_queue_capacity)

```rust
pub const fn command_queue_capacity(&self) -> usize
```

設定済みの SPSC コマンドリング最小容量を返します。

### steal_policy

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#steal_policy)

```rust
pub const fn steal_policy(&self) -> VoiceStealPolicy
```

設定済みのボイススチール方針を返します。

### pan_law

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#pan_law)

```rust
pub const fn pan_law(&self) -> PanLaw
```

設定済みのパン則を返します。

### parameter_smoothing_frames

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#parameter_smoothing_frames)

```rust
pub const fn parameter_smoothing_frames(&self) -> u32
```

設定済みのパラメータ平滑化フレーム数を返します。

### limiter

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#limiter)

```rust
pub const fn limiter(&self) -> MasterLimiterConfig
```

設定済みのマスターリミッタ設定を返します。

### soft_clip_mode

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#soft_clip_mode)

```rust
pub const fn soft_clip_mode(&self) -> SoftClipMode
```

設定済みのソフトクリッパモードを返します。

### chiptune_enabled

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#chiptune_enabled)

```rust
pub const fn chiptune_enabled(&self) -> bool
```

統合 `ChiptuneSynth` の初期有効フラグを返します。

### general_synth_enabled

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#general_synth_enabled)

```rust
pub const fn general_synth_enabled(&self) -> bool
```

統合 `GeneralSynth` の初期有効フラグを返します。

### quota

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#quota)

```rust
pub const fn quota(&self) -> AudioQuota
```

設定済みの `AudioQuota` を返します。

### device

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#device)

```rust
pub const fn device(&self) -> &DeviceSelector
```

設定済みの `DeviceSelector` への参照を返します。

### reconnect_policy

[コード例を見る](../../examples/mixer/AudioMixerOptions.md#reconnect_policy)

```rust
pub const fn reconnect_policy(&self) -> &ReconnectPolicy
```

設定済みの `ReconnectPolicy` への参照を返します。
