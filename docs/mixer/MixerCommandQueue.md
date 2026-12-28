[仕様トップ](../index.md) > [mixer](./index.md) > MixerCommandQueue ｜ [この型のコード例一覧へ](../../examples/mixer/MixerCommandQueue.md)

# MixerCommandQueue

ロックフリー SPSC（単一生産者・単一消費者）方式で [`MixerCommand`](./types/MixerCommand.md) を受け渡す `MixerCommandQueue`（消費者側）および `MixerCommandSender`（送信側）です。固定長 4 ワード（`[u64; 4]`）パケットを `AtomicU64` リングバッファへ格納し、ヒープ確保・ミューテックス待機なしでスレッド間連携を実現します。

* **再エクスポート：** `dotrs_audio::MixerCommandQueue` / `dotrs_audio::MixerCommandSender`（および `dotrs_audio::mixer::*`）
* **定義元：** `crates/dotrs-audio/src/mixer/command.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
pub struct MixerCommandQueue { /* 内部フィールド非公開 */ }
pub struct MixerCommandSender { /* 内部フィールド非公開 */ }
```

* `MixerCommandSender` は意図的に `Clone` を実装せず、単一生産者であることを型レベルで保証します。
* 実効容量は `min_capacity.checked_next_power_of_two()` で 2 の冪乗へ切り上げられ、[`AudioQuota`](../core/AudioQuota.md) の `validate_mixer_command_capacity` で事前・事後の両方が検証されます。

## 関連する補助型

* [`MixerCommand`](./types/MixerCommand.md) — 送受される 22 種の指令列挙型
* [`MixerBus`](./types/MixerBus.md) — バス制御対象
* [`ClipId`](./types/ClipId.md) / [`PatchId`](./types/PatchId.md) — 登録資産識別子
* [`VoiceHandle`](./types/VoiceHandle.md) / [`VoicePlayParams`](./types/VoicePlayParams.md) — ボイス制御・発音パラメータ
* [`SoftClipMode`](./types/MasterLimiterTypes.md) — ソフトクリッパ動作モード
* [`SfxArchetype`](../synth/types/SfxArchetype.md) — 決定論効果音アルケタイプ
* [`AudioQuota`](../core/AudioQuota.md) / [`AudioError`](../core/types/AudioError.md) — 容量検証・エラー型

## `MixerCommandQueue` 公開メソッド

### create_pair

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#create_pair)

```rust
pub fn create_pair(
    min_capacity: usize,
    quota: &AudioQuota,
) -> Result<(Self, MixerCommandSender), AudioError>
```

クォータ検証後に 2 の冪乗容量でコマンドリングを確保し、`(受信側, 送信側)` ペアを返します。

* **エラー条件：** `min_capacity` または切り上げ後の容量がクォータ上限を超える場合、または乗算・切り上げがオーバーフローする場合は [`AudioError`](../core/types/AudioError.md) を返します。

### pop

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#pop)

```rust
pub fn pop(&mut self) -> Option<MixerCommand>
```

リングバッファの先頭コマンドをロック待ちゼロで取り出します。キューが空の場合は `None` を返します。

### mixercommandqueue_capacity

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandqueue_capacity)

```rust
pub fn capacity(&self) -> usize
```

実効コマンド容量（2 の冪乗）を返します。

### mixercommandqueue_pending_commands

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandqueue_pending_commands)

```rust
pub fn pending_commands(&self) -> usize
```

未消費の滞留コマンド数を返します。

### mixercommandqueue_available_commands

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandqueue_available_commands)

```rust
pub fn available_commands(&self) -> usize
```

書き込み可能な空きコマンド数を返します。

### mixercommandqueue_dropped_commands

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandqueue_dropped_commands)

```rust
pub fn dropped_commands(&self) -> u64
```

リング満杯により破棄された累計コマンド数を返します。

## `MixerCommandSender` 公開メソッド

### send

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send)

```rust
pub fn send(&mut self, command: MixerCommand) -> Result<(), AudioError>
```

任意の [`MixerCommand`](./types/MixerCommand.md) をロック待ちゼロ・ヒープ確保ゼロで送出します。満杯時は破棄カウントを 1 加算し、`AudioErrorKind::BufferFull` を返します。

### play_patch

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#play_patch)

```rust
pub fn play_patch(
    &mut self,
    patch_id: PatchId,
    params: VoicePlayParams,
) -> Result<(), AudioError>
```

登録済み [`PatchId`](./types/PatchId.md) のシンセパッチ発音を要求します。

### play_archetype_sfx

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#play_archetype_sfx)

```rust
pub fn play_archetype_sfx(
    &mut self,
    archetype: SfxArchetype,
    seed: u64,
    params: VoicePlayParams,
) -> Result<(), AudioError>
```

[`SfxArchetype`](../synth/types/SfxArchetype.md) と決定論シードによる効果音発音を要求します。

### play_clip

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#play_clip)

```rust
pub fn play_clip(
    &mut self,
    clip_id: ClipId,
    params: VoicePlayParams,
) -> Result<(), AudioError>
```

登録済み [`ClipId`](./types/ClipId.md) の PCM クリップ再生を要求します。

### stop_voice

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#stop_voice)

```rust
pub fn stop_voice(
    &mut self,
    handle: VoiceHandle,
    fade_out_frames: u32,
) -> Result<(), AudioError>
```

指定 [`VoiceHandle`](./types/VoiceHandle.md) の停止（`fade_out_frames = 0` で即時停止）を要求します。

### set_voice_gain

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_voice_gain)

```rust
pub fn set_voice_gain(&mut self, handle: VoiceHandle, gain: f32) -> Result<(), AudioError>
```

指定ボイスのゲイン変更（消費時に `[0.0, 2.0]` クランプ）を要求します。

### set_voice_pan

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_voice_pan)

```rust
pub fn set_voice_pan(&mut self, handle: VoiceHandle, pan: f32) -> Result<(), AudioError>
```

指定ボイスのステレオパン変更（消費時に `[-1.0, 1.0]` クランプ）を要求します。

### set_voice_pitch

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_voice_pitch)

```rust
pub fn set_voice_pitch(
    &mut self,
    handle: VoiceHandle,
    pitch_scale: f32,
) -> Result<(), AudioError>
```

指定ボイスのピッチ倍率変更（消費時に `[0.125, 4.0]` クランプ）を要求します。

### set_bus_gain

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_bus_gain)

```rust
pub fn set_bus_gain(&mut self, bus: MixerBus, gain: f32) -> Result<(), AudioError>
```

指定バスのゲイン変更（スムージング対象）を要求します。

### set_bus_pan

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_bus_pan)

```rust
pub fn set_bus_pan(&mut self, bus: MixerBus, pan: f32) -> Result<(), AudioError>
```

指定バスのパン変更（スムージング対象）を要求します。

### set_bus_mute

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_bus_mute)

```rust
pub fn set_bus_mute(&mut self, bus: MixerBus, muted: bool) -> Result<(), AudioError>
```

指定バスのミュート切替（スムージング対象）を要求します。

### set_bus_pitch

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_bus_pitch)

```rust
pub fn set_bus_pitch(&mut self, bus: MixerBus, pitch_scale: f32) -> Result<(), AudioError>
```

指定バスの共通ピッチ倍率変更を要求します。

### stop_bus

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#stop_bus)

```rust
pub fn stop_bus(&mut self, bus: MixerBus, fade_out_frames: u32) -> Result<(), AudioError>
```

指定バス上の全シンセ／クリップボイスの停止を要求します。

### stop_all

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#stop_all)

```rust
pub fn stop_all(&mut self, fade_out_frames: u32) -> Result<(), AudioError>
```

全バス上の全シンセ／クリップボイスの停止を要求します。

### set_paused

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_paused)

```rust
pub fn set_paused(&mut self, paused: bool) -> Result<(), AudioError>
```

ミキサー全体の一時停止／再開を要求します。

### set_limiter_enabled

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_limiter_enabled)

```rust
pub fn set_limiter_enabled(&mut self, enabled: bool) -> Result<(), AudioError>
```

マスターリミッタの有効／無効切替を要求します。

### set_soft_clip_mode

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#set_soft_clip_mode)

```rust
pub fn set_soft_clip_mode(&mut self, mode: SoftClipMode) -> Result<(), AudioError>
```

ソフトクリッパ動作モードの変更を要求します。

### send_set_bgm_tempo_scale

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send_set_bgm_tempo_scale)

```rust
pub fn send_set_bgm_tempo_scale(&mut self, scale: f32) -> Result<(), AudioError>
```

BGM シーケンサのリアルタイムテンポ倍率変更（消費時に `[0.25, 4.0]` クランプ、音高不変）を要求します。

### send_pause_bgm_sequencer

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send_pause_bgm_sequencer)

```rust
pub fn send_pause_bgm_sequencer(&mut self) -> Result<(), AudioError>
```

BGM シーケンサの一時停止を要求します。

### send_resume_bgm_sequencer

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send_resume_bgm_sequencer)

```rust
pub fn send_resume_bgm_sequencer(&mut self) -> Result<(), AudioError>
```

BGM シーケンサの再開を要求します。

### send_restart_bgm_sequencer

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send_restart_bgm_sequencer)

```rust
pub fn send_restart_bgm_sequencer(&mut self) -> Result<(), AudioError>
```

BGM シーケンサの先頭からの再起動を要求します。

### send_stop_bgm_sequencer

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send_stop_bgm_sequencer)

```rust
pub fn send_stop_bgm_sequencer(&mut self) -> Result<(), AudioError>
```

BGM シーケンサの停止を要求します。

### send_set_bgm_track_muted

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#send_set_bgm_track_muted)

```rust
pub fn send_set_bgm_track_muted(
    &mut self,
    track_index: u8,
    muted: bool,
) -> Result<(), AudioError>
```

BGM シーケンサ内の指定トラック（`u8`）のミュート切替を要求します。

### mixercommandsender_capacity

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandsender_capacity)

```rust
pub fn capacity(&self) -> usize
```

実効コマンド容量（2 の冪乗）を返します。

### mixercommandsender_pending_commands

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandsender_pending_commands)

```rust
pub fn pending_commands(&self) -> usize
```

未消費の滞留コマンド数を返します。

### mixercommandsender_available_commands

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandsender_available_commands)

```rust
pub fn available_commands(&self) -> usize
```

書き込み可能な空きコマンド数を返します。

### mixercommandsender_dropped_commands

[コード例を見る](../../examples/mixer/MixerCommandQueue.md#mixercommandsender_dropped_commands)

```rust
pub fn dropped_commands(&self) -> u64
```

満杯により破棄された累計コマンド数を返します。
