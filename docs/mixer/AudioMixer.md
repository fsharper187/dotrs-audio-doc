[仕様トップ](../index.md) > [mixer](./index.md) > AudioMixer ｜ [この型のコード例一覧へ](../../examples/mixer/AudioMixer.md)

# AudioMixer

4 バス（`Master` / `Bgm` / `Sfx` / `Ui`）・シンセ／PCM クリップボイスプール・優先度付きボイススチール・ロックフリー SPSC コマンド消費・統合 [`ChiptuneSynth`](../synth/ChiptuneSynth.md) / [`GeneralSynth`](../synth/GeneralSynth.md)・BGM シーケンサスロット・ステレオリンク [`MasterLimiter`](./MasterLimiter.md)＋ソフトクリッパ・[`AudioOutputStream`](../output/AudioOutputStream.md) 直送を統合した高水準リアルタイムミキサーです。

`#![no_std]` / `#![forbid(unsafe_code)]` で動作し、レンダリング経路（`render_interleaved` / `render_mono` / `render_frames_to_stream` / `fill_stream` / `fill_stream_up_to`）はヒープ確保ゼロ・ロック待ちゼロで実行できます。

* **再エクスポート：** `dotrs_audio::AudioMixer` / `dotrs_audio::mixer::AudioMixer`
* **定義元：** `crates/dotrs-audio/src/mixer/engine.rs`（関連 `impl`：`bgm_seq.rs`, `output.rs`, `render.rs`）
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
pub struct AudioMixer { /* 内部フィールド非公開 */ }
```

* **実装トレイト：** [`SynthSource`](../synth/types/SynthSource.md)
* **内部処理順序（1 ステレオフレーム）：**
  1. 一時停止中（`is_paused() == true`）は無音 `(0.0, 0.0)` を返す。
  2. 発音中ボイスのダッキングマスクを集約して `ChiptuneSynth` と BGM シーケンサへ反映する。
  3. BGM シーケンサ・統合 `ChiptuneSynth`・統合 `GeneralSynth`・アクティブなシンセボイス・アクティブな PCM クリップボイスを各出力先サブバスへ加算する。
  4. `Bgm` / `Sfx` / `Ui` 各サブバスにスムージング済みゲイン・パン・ミュートを適用し、`Master` バスへ合流する。
  5. `Master` バスにスムージング済みゲイン・パン・ミュートを適用する。
  6. [`MasterLimiter::process_frame`](./MasterLimiter.md#process_frame) でピークリミッタ・ソフトクリッパ・サニタイズ段を順に適用して出力する。

## 関連する補助型・関連ページ

* [`AudioMixerOptions`](./AudioMixerOptions.md) / [`MixerCommandQueue`](./MixerCommandQueue.md) / [`PcmClip`](./PcmClip.md) / [`MasterLimiter`](./MasterLimiter.md) / [`MixerWavExport`](./MixerWavExport.md)
* [`MixerBus`](./types/MixerBus.md) / [`BusConfig`](./types/BusConfig.md) / [`PanLaw`](./types/PanLaw.md)
* [`ClipId`](./types/ClipId.md) / [`LoopMode`](./types/LoopMode.md) / [`PatchId`](./types/PatchId.md)
* [`VoiceHandle`](./types/VoiceHandle.md) / [`VoicePlayParams`](./types/VoicePlayParams.md) / [`VoiceStealPolicy`](./types/VoiceStealPolicy.md)
* [`MixerCommand`](./types/MixerCommand.md) / [`SoftClipMode`](./types/MasterLimiterTypes.md)
* 他ドメイン：[`AudioQuota`](../core/AudioQuota.md) / [`AudioError`](../core/types/AudioError.md) / [`AudioOutputStream`](../output/AudioOutputStream.md) / [`AudioOutputOptions`](../output/AudioOutputOptions.md) / [`ShareMode`](../output/types/ShareMode.md) / [`AudioDeviceId`](../device/types/AudioDeviceId.md) / [`SynthPatch`](../synth/SynthPatch.md) / [`SfxArchetype`](../synth/types/SfxArchetype.md) / [`ChiptuneChannelMask`](../synth/types/ChiptuneChannelMask.md) / [`SynthError`](../synth/types/SynthError.md) / [`ChiptuneSequencer`](../sequencer/ChiptuneSequencer.md) / [`SynthSequencer`](../sequencer/SynthSequencer.md) / [`SongScore`](../sequencer/SongScore.md) / [`SequencerLoopMode`](../sequencer/types/SequencerLoopMode.md) / [`SequencerState`](../sequencer/types/SequencerState.md)

## コア・ライフサイクル・資産管理・バス・ボイス制御（`engine.rs`：55 件）

### create

[コード例を見る](../../examples/mixer/AudioMixer.md#create)

```rust
pub fn create(options: &AudioMixerOptions) -> Result<Self, AudioError>
```

オプション・クォータ・出力チャンネル数（`1` または `2` のみ）・合計ボイス数（`max_synth_voices + max_clip_voices`）を検証してミキサーを構築します。

* **エラー条件：** サンプルレート・ボイス数・コマンドキュー容量のクォータ違反、`channels` が `1` / `2` 以外、または加算オーバーフロー時。

### create_with_sender

[コード例を見る](../../examples/mixer/AudioMixer.md#create_with_sender)

```rust
pub fn create_with_sender(
    options: &AudioMixerOptions,
) -> Result<(Self, MixerCommandSender), AudioError>
```

ミキサー本体と唯一の [`MixerCommandSender`](./MixerCommandQueue.md) を同時に生成して返します。

### take_command_sender

[コード例を見る](../../examples/mixer/AudioMixer.md#take_command_sender)

```rust
pub fn take_command_sender(&mut self) -> Option<MixerCommandSender>
```

内部に保持している唯一の `MixerCommandSender` を取り出します。2 回目以降の呼び出しは `None` を返します。

### sample_rate

[コード例を見る](../../examples/mixer/AudioMixer.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

出力サンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/mixer/AudioMixer.md#channels)

```rust
pub const fn channels(&self) -> u16
```

出力チャンネル数（`1` または `2`）を返します。

### rendered_frames

[コード例を見る](../../examples/mixer/AudioMixer.md#rendered_frames)

```rust
pub const fn rendered_frames(&self) -> u64
```

これまでにレンダリングした累計フレーム数（飽和加算）を返します。一時停止中の描画はカウントされません。

### is_paused

[コード例を見る](../../examples/mixer/AudioMixer.md#is_paused)

```rust
pub const fn is_paused(&self) -> bool
```

ミキサー全体が一時停止中であれば `true` を返します。

### pause

[コード例を見る](../../examples/mixer/AudioMixer.md#pause)

```rust
pub fn pause(&mut self)
```

ミキサー全体を一時停止状態にします。描画メソッドは無音を出力します。

### resume

[コード例を見る](../../examples/mixer/AudioMixer.md#resume)

```rust
pub fn resume(&mut self)
```

一時停止を解除し、再生を再開します。

### set_paused

[コード例を見る](../../examples/mixer/AudioMixer.md#set_paused)

```rust
pub fn set_paused(&mut self, paused: bool)
```

ミキサー全体の一時停止状態を設定します。

### limiter

[コード例を見る](../../examples/mixer/AudioMixer.md#limiter)

```rust
pub const fn limiter(&self) -> &MasterLimiter
```

マスター保護段の [`MasterLimiter`](./MasterLimiter.md) への不変参照を返します。

### limiter_mut

[コード例を見る](../../examples/mixer/AudioMixer.md#limiter_mut)

```rust
pub fn limiter_mut(&mut self) -> &mut MasterLimiter
```

マスター保護段の `MasterLimiter` への可変参照を返します。

### set_limiter_enabled

[コード例を見る](../../examples/mixer/AudioMixer.md#set_limiter_enabled)

```rust
pub fn set_limiter_enabled(&mut self, enabled: bool)
```

マスターリミッタの有効／無効を切り替えます。

### soft_clip_mode

[コード例を見る](../../examples/mixer/AudioMixer.md#soft_clip_mode)

```rust
pub const fn soft_clip_mode(&self) -> SoftClipMode
```

現在の [`SoftClipMode`](./types/MasterLimiterTypes.md) を返します。

### set_soft_clip_mode

[コード例を見る](../../examples/mixer/AudioMixer.md#set_soft_clip_mode)

```rust
pub fn set_soft_clip_mode(&mut self, mode: SoftClipMode)
```

マスター保護段のソフトクリッパ動作モードを設定します。

### register_patch

[コード例を見る](../../examples/mixer/AudioMixer.md#register_patch)

```rust
pub fn register_patch(&mut self, patch: SynthPatch) -> Result<PatchId, AudioError>
```

[`SynthPatch`](../synth/SynthPatch.md) をクォータ検証のうえ登録し、[`PatchId`](./types/PatchId.md) を返します。上限超過時は `QuotaExceeded` を返します。

### replace_patch

[コード例を見る](../../examples/mixer/AudioMixer.md#replace_patch)

```rust
pub fn replace_patch(&mut self, id: PatchId, patch: SynthPatch) -> Result<(), AudioError>
```

既存 `PatchId` のパッチを差し替えます。未登録の `id` の場合は `InvalidParameter` を返します。

### patch

[コード例を見る](../../examples/mixer/AudioMixer.md#patch)

```rust
pub fn patch(&self, id: PatchId) -> Option<&SynthPatch>
```

登録済みシンセパッチへの不変参照を取得します。

### patch_count

[コード例を見る](../../examples/mixer/AudioMixer.md#patch_count)

```rust
pub fn patch_count(&self) -> usize
```

登録済みシンセパッチの件数を返します。

### register_clip

[コード例を見る](../../examples/mixer/AudioMixer.md#register_clip)

```rust
pub fn register_clip(&mut self, clip: PcmClip) -> Result<ClipId, AudioError>
```

[`PcmClip`](./PcmClip.md) をクォータ検証のうえ登録し、[`ClipId`](./types/ClipId.md) を返します。上限超過時は `QuotaExceeded` を返します。

### replace_clip

[コード例を見る](../../examples/mixer/AudioMixer.md#replace_clip)

```rust
pub fn replace_clip(&mut self, id: ClipId, clip: PcmClip) -> Result<(), AudioError>
```

既存 `ClipId` の PCM クリップを差し替えます。未登録の `id` の場合は `InvalidParameter` を返します。

### clip

[コード例を見る](../../examples/mixer/AudioMixer.md#clip)

```rust
pub fn clip(&self, id: ClipId) -> Option<&PcmClip>
```

登録済み PCM クリップへの不変参照を取得します。

### clip_count

[コード例を見る](../../examples/mixer/AudioMixer.md#clip_count)

```rust
pub fn clip_count(&self) -> usize
```

登録済み PCM クリップの件数を返します。

### chiptune_synth

[コード例を見る](../../examples/mixer/AudioMixer.md#chiptune_synth)

```rust
pub const fn chiptune_synth(&self) -> &ChiptuneSynth
```

統合 [`ChiptuneSynth`](../synth/ChiptuneSynth.md) への不変参照を返します。

### chiptune_synth_mut

[コード例を見る](../../examples/mixer/AudioMixer.md#chiptune_synth_mut)

```rust
pub fn chiptune_synth_mut(&mut self) -> &mut ChiptuneSynth
```

統合 `ChiptuneSynth` への可変参照を返します。

### set_chiptune_bus

[コード例を見る](../../examples/mixer/AudioMixer.md#set_chiptune_bus)

```rust
pub fn set_chiptune_bus(&mut self, bus: MixerBus)
```

統合 `ChiptuneSynth` の出力先バスを設定します（既定 `MixerBus::Bgm`）。

### set_chiptune_gain

[コード例を見る](../../examples/mixer/AudioMixer.md#set_chiptune_gain)

```rust
pub fn set_chiptune_gain(&mut self, gain: f32)
```

統合 `ChiptuneSynth` のゲイン（`[0.0, 2.0]` クランプ）を設定します。

### set_chiptune_pan

[コード例を見る](../../examples/mixer/AudioMixer.md#set_chiptune_pan)

```rust
pub fn set_chiptune_pan(&mut self, pan: f32)
```

統合 `ChiptuneSynth` のステレオパン（`[-1.0, 1.0]` クランプ）を設定します。

### set_chiptune_enabled

[コード例を見る](../../examples/mixer/AudioMixer.md#set_chiptune_enabled)

```rust
pub fn set_chiptune_enabled(&mut self, enabled: bool)
```

統合 `ChiptuneSynth` の描画有効／無効を切り替えます。

### set_chiptune_base_duck_mask

[コード例を見る](../../examples/mixer/AudioMixer.md#set_chiptune_base_duck_mask)

```rust
pub fn set_chiptune_base_duck_mask(&mut self, mask: ChiptuneChannelMask)
```

常時適用するベースダッキングマスクを設定し、統合 `ChiptuneSynth` へ即時反映します。発音中ボイスのダッキングマスクはこれと論理和で合成されます。

### general_synth

[コード例を見る](../../examples/mixer/AudioMixer.md#general_synth)

```rust
pub const fn general_synth(&self) -> &GeneralSynth
```

統合 [`GeneralSynth`](../synth/GeneralSynth.md) への不変参照を返します。

### general_synth_mut

[コード例を見る](../../examples/mixer/AudioMixer.md#general_synth_mut)

```rust
pub fn general_synth_mut(&mut self) -> &mut GeneralSynth
```

統合 `GeneralSynth` への可変参照を返します。

### set_general_synth_bus

[コード例を見る](../../examples/mixer/AudioMixer.md#set_general_synth_bus)

```rust
pub fn set_general_synth_bus(&mut self, bus: MixerBus)
```

統合 `GeneralSynth` の出力先バスを設定します（既定 `MixerBus::Bgm`）。

### set_general_synth_gain

[コード例を見る](../../examples/mixer/AudioMixer.md#set_general_synth_gain)

```rust
pub fn set_general_synth_gain(&mut self, gain: f32)
```

統合 `GeneralSynth` のゲイン（`[0.0, 2.0]` クランプ）を設定します。

### set_general_synth_pan

[コード例を見る](../../examples/mixer/AudioMixer.md#set_general_synth_pan)

```rust
pub fn set_general_synth_pan(&mut self, pan: f32)
```

統合 `GeneralSynth` のステレオパン（`[-1.0, 1.0]` クランプ）を設定します。

### set_general_synth_enabled

[コード例を見る](../../examples/mixer/AudioMixer.md#set_general_synth_enabled)

```rust
pub fn set_general_synth_enabled(&mut self, enabled: bool)
```

統合 `GeneralSynth` の描画有効／無効を切り替えます。

### set_bus_gain

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bus_gain)

```rust
pub fn set_bus_gain(&mut self, bus: MixerBus, gain: f32)
```

指定バスのゲイン（`[0.0, 2.0]` クランプ、スムージング対象）を設定します。

### set_bus_pan

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bus_pan)

```rust
pub fn set_bus_pan(&mut self, bus: MixerBus, pan: f32)
```

指定バスのステレオパン（`[-1.0, 1.0]` クランプ、スムージング対象）を設定します。

### set_bus_mute

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bus_mute)

```rust
pub fn set_bus_mute(&mut self, bus: MixerBus, muted: bool)
```

指定バスのミュート状態（スムージング対象）を切り替えます。

### set_bus_pitch

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bus_pitch)

```rust
pub fn set_bus_pitch(&mut self, bus: MixerBus, pitch_scale: f32)
```

指定バスに属する全ボイスの共通ピッチ倍率（`[0.125, 4.0]` クランプ）を設定します。

### bus_config

[コード例を見る](../../examples/mixer/AudioMixer.md#bus_config)

```rust
pub fn bus_config(&self, bus: MixerBus) -> BusConfig
```

指定バスの現在設定スナップショット（[`BusConfig`](./types/BusConfig.md)）を返します。

### play_patch

[コード例を見る](../../examples/mixer/AudioMixer.md#play_patch)

```rust
pub fn play_patch(&mut self, patch_id: PatchId, params: VoicePlayParams) -> Option<VoiceHandle>
```

登録済み `PatchId` をシンセボイスプールでワンショット発音します。未登録 ID またはボイス確保不可時は `None` を返します。

### play_patch_direct

[コード例を見る](../../examples/mixer/AudioMixer.md#play_patch_direct)

```rust
pub fn play_patch_direct(
    &mut self,
    patch: &SynthPatch,
    params: VoicePlayParams,
) -> Option<VoiceHandle>
```

未登録の任意の `&SynthPatch` をシンセボイスプールで直接発音します。

### play_archetype_sfx

[コード例を見る](../../examples/mixer/AudioMixer.md#play_archetype_sfx)

```rust
pub fn play_archetype_sfx(
    &mut self,
    archetype: SfxArchetype,
    seed: u64,
    params: VoicePlayParams,
) -> Option<VoiceHandle>
```

[`SfxGenerator::generate`](../synth/SfxGenerator.md) で決定論パッチを生成し、シンセボイスプールで発音します。

### play_clip

[コード例を見る](../../examples/mixer/AudioMixer.md#play_clip)

```rust
pub fn play_clip(&mut self, clip_id: ClipId, params: VoicePlayParams) -> Option<VoiceHandle>
```

登録済み `ClipId` を PCM クリップボイスプールで再生します。`Arc<[f32]>` を共有するため波形コピーは発生しません。

### is_voice_active

[コード例を見る](../../examples/mixer/AudioMixer.md#is_voice_active)

```rust
pub fn is_voice_active(&self, handle: VoiceHandle) -> bool
```

スロット世代番号の一致も含め、指定 [`VoiceHandle`](./types/VoiceHandle.md) が現在発音中かどうかを判定します。

### active_synth_voices

[コード例を見る](../../examples/mixer/AudioMixer.md#active_synth_voices)

```rust
pub fn active_synth_voices(&self) -> usize
```

アクティブなシンセボイス数を返します。

### active_clip_voices

[コード例を見る](../../examples/mixer/AudioMixer.md#active_clip_voices)

```rust
pub fn active_clip_voices(&self) -> usize
```

アクティブな PCM クリップボイス数を返します。

### active_total_voices

[コード例を見る](../../examples/mixer/AudioMixer.md#active_total_voices)

```rust
pub fn active_total_voices(&self) -> usize
```

アクティブなシンセ／クリップ総ボイス数（飽和加算）を返します。

### stop_voice

[コード例を見る](../../examples/mixer/AudioMixer.md#stop_voice)

```rust
pub fn stop_voice(&mut self, handle: VoiceHandle, fade_out_frames: u32) -> bool
```

世代番号が一致するボイスをフェードアウト付きで停止します。`fade_out_frames == 0` の場合は即時リセット／解放します。一致しない場合は `false` を返します。

### set_voice_gain

[コード例を見る](../../examples/mixer/AudioMixer.md#set_voice_gain)

```rust
pub fn set_voice_gain(&mut self, handle: VoiceHandle, gain: f32) -> bool
```

世代番号が一致するボイスのゲイン（`[0.0, 2.0]` クランプ）を更新します。

### set_voice_pan

[コード例を見る](../../examples/mixer/AudioMixer.md#set_voice_pan)

```rust
pub fn set_voice_pan(&mut self, handle: VoiceHandle, pan: f32) -> bool
```

世代番号が一致するボイスのステレオパン（`[-1.0, 1.0]` クランプ）を更新します。

### set_voice_pitch

[コード例を見る](../../examples/mixer/AudioMixer.md#set_voice_pitch)

```rust
pub fn set_voice_pitch(&mut self, handle: VoiceHandle, pitch_scale: f32) -> bool
```

世代番号が一致するボイスのピッチ倍率（`[0.125, 4.0]` クランプ）を更新します。

### stop_bus

[コード例を見る](../../examples/mixer/AudioMixer.md#stop_bus)

```rust
pub fn stop_bus(&mut self, bus: MixerBus, fade_out_frames: u32)
```

指定バスに属する全シンセ／クリップボイスを停止します。

### stop_all

[コード例を見る](../../examples/mixer/AudioMixer.md#stop_all)

```rust
pub fn stop_all(&mut self, fade_out_frames: u32)
```

全バス上の全シンセ／クリップボイスを停止します。

## BGM シーケンサ統合（`bgm_seq.rs`：16 件）

### play_bgm_mml

[コード例を見る](../../examples/mixer/AudioMixer.md#play_bgm_mml)

```rust
pub fn play_bgm_mml(
    &mut self,
    mml: &str,
    loop_mode: SequencerLoopMode,
) -> Result<(), AudioError>
```

ミキサー内部の `AudioQuota` で MML をコンパイルし、`play_bgm_score` 経由で `MixerBus::Bgm` 上の再生を開始します。

### play_bgm_synth_mml

[コード例を見る](../../examples/mixer/AudioMixer.md#play_bgm_synth_mml)

```rust
pub fn play_bgm_synth_mml(
    &mut self,
    mml: &str,
    loop_mode: SequencerLoopMode,
) -> Result<(), AudioError>
```

MML をコンパイルし、汎用 [`SynthSequencer`](../sequencer/SynthSequencer.md) として `MixerBus::Bgm` 上の再生を開始します。

### play_bgm_score

[コード例を見る](../../examples/mixer/AudioMixer.md#play_bgm_score)

```rust
pub fn play_bgm_score(
    &mut self,
    score: SongScore,
    loop_mode: SequencerLoopMode,
) -> Result<(), AudioError>
```

[`SongScore`](../sequencer/SongScore.md) を `MixerBus::Bgm` 上で再生開始します。チップチューントラックを含まず汎用シンセトラックのみを含む場合は `SynthSequencer`、それ以外は `ChiptuneSequencer` を自動選択します。

### set_bgm_chiptune_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bgm_chiptune_sequencer)

```rust
pub fn set_bgm_chiptune_sequencer(&mut self, sequencer: ChiptuneSequencer)
```

既存の [`ChiptuneSequencer`](../sequencer/ChiptuneSequencer.md) を BGM スロットへセットし、現在のテンポ倍率を適用します。

### set_bgm_synth_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bgm_synth_sequencer)

```rust
pub fn set_bgm_synth_sequencer(&mut self, sequencer: SynthSequencer)
```

既存の [`SynthSequencer`](../sequencer/SynthSequencer.md) を BGM スロットへセットし、現在のテンポ倍率を適用します。

### clear_bgm_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#clear_bgm_sequencer)

```rust
pub fn clear_bgm_sequencer(&mut self)
```

BGM シーケンサスロットを解除します。

### set_bgm_tempo_scale

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bgm_tempo_scale)

```rust
pub fn set_bgm_tempo_scale(&mut self, scale: f32)
```

音高を変えないリアルタイムテンポ倍率を設定します。非有限値・非正値は `1.0` へ戻り、それ以外は `[0.25, 4.0]` へクランプされます。

### bgm_tempo_scale

[コード例を見る](../../examples/mixer/AudioMixer.md#bgm_tempo_scale)

```rust
pub const fn bgm_tempo_scale(&self) -> f32
```

現在の BGM テンポ倍率を返します。

### pause_bgm_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#pause_bgm_sequencer)

```rust
pub fn pause_bgm_sequencer(&mut self)
```

BGM シーケンサを一時停止します。

### resume_bgm_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#resume_bgm_sequencer)

```rust
pub fn resume_bgm_sequencer(&mut self)
```

BGM シーケンサを再開します。

### restart_bgm_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#restart_bgm_sequencer)

```rust
pub fn restart_bgm_sequencer(&mut self)
```

BGM シーケンサを先頭から再生し直します。

### stop_bgm_sequencer

[コード例を見る](../../examples/mixer/AudioMixer.md#stop_bgm_sequencer)

```rust
pub fn stop_bgm_sequencer(&mut self)
```

BGM シーケンサを停止します。

### set_bgm_track_muted

[コード例を見る](../../examples/mixer/AudioMixer.md#set_bgm_track_muted)

```rust
pub fn set_bgm_track_muted(&mut self, track_index: usize, muted: bool)
```

BGM シーケンサ内の指定トラックのミュート状態を切り替えます。

### bgm_sequencer_state

[コード例を見る](../../examples/mixer/AudioMixer.md#bgm_sequencer_state)

```rust
pub fn bgm_sequencer_state(&self) -> Option<SequencerState>
```

BGM シーケンサの現在の [`SequencerState`](../sequencer/types/SequencerState.md) を返します（未セット時は `None`）。

### bgm_sequencer_tick

[コード例を見る](../../examples/mixer/AudioMixer.md#bgm_sequencer_tick)

```rust
pub fn bgm_sequencer_tick(&self) -> u64
```

BGM シーケンサの現在 tick 位置を返します（未セット時は `0`）。

### bgm_sequencer_completed_loops

[コード例を見る](../../examples/mixer/AudioMixer.md#bgm_sequencer_completed_loops)

```rust
pub fn bgm_sequencer_completed_loops(&self) -> u32
```

BGM シーケンサの累計ループ完了回数を返します（未セット時は `0`）。

## 出力ストリーム接続・デバイス・再接続（`output.rs`：17 件）

### create_with_output

[コード例を見る](../../examples/mixer/AudioMixer.md#create_with_output)

```rust
pub fn create_with_output(
    options: &AudioMixerOptions,
    output_options: &AudioOutputOptions,
) -> Result<Self, AudioError>
```

`options` のサンプルレート・チャンネル数・デバイス選択・再接続ポリシーを `output_options` に統合して [`AudioOutputStream`](../output/AudioOutputStream.md) を開き、ミキサーと接続して返します。

### open_output

[コード例を見る](../../examples/mixer/AudioMixer.md#open_output)

```rust
pub fn open_output(&mut self, output_options: &AudioOutputOptions) -> Result<(), AudioError>
```

既存ミキサーへ指定オプションの出力ストリームを開いて接続します。

### attach_output_stream

[コード例を見る](../../examples/mixer/AudioMixer.md#attach_output_stream)

```rust
pub fn attach_output_stream(&mut self, stream: AudioOutputStream)
```

既存の `AudioOutputStream` をミキサーへ接続します。

### detach_output_stream

[コード例を見る](../../examples/mixer/AudioMixer.md#detach_output_stream)

```rust
pub fn detach_output_stream(&mut self) -> Option<AudioOutputStream>
```

接続中の出力ストリームを取り外して所有権を返します。

### close_output

[コード例を見る](../../examples/mixer/AudioMixer.md#close_output)

```rust
pub fn close_output(&mut self)
```

接続中の出力ストリームを閉じて破棄します。

### output_stream

[コード例を見る](../../examples/mixer/AudioMixer.md#output_stream)

```rust
pub const fn output_stream(&self) -> Option<&AudioOutputStream>
```

接続中の出力ストリームへの不変参照を返します。

### output_stream_mut

[コード例を見る](../../examples/mixer/AudioMixer.md#output_stream_mut)

```rust
pub fn output_stream_mut(&mut self) -> Option<&mut AudioOutputStream>
```

接続中の出力ストリームへの可変参照を返します。

### fill_output

[コード例を見る](../../examples/mixer/AudioMixer.md#fill_output)

```rust
pub fn fill_output(&mut self) -> Result<usize, AudioError>
```

接続中出力ストリームの空き容量へゼロアロケーションで波形を直送します。未接続時は `DeviceUnavailable` を返します。

### fill_output_up_to

[コード例を見る](../../examples/mixer/AudioMixer.md#fill_output_up_to)

```rust
pub fn fill_output_up_to(&mut self, target_buffered_frames: usize) -> Result<usize, AudioError>
```

接続中出力ストリームの滞留フレーム数を目標値まで補充します。未接続時は `DeviceUnavailable` を返します。

### pump_output_device_frames

[コード例を見る](../../examples/mixer/AudioMixer.md#pump_output_device_frames)

```rust
pub fn pump_output_device_frames(&mut self, device_frames: usize) -> Result<usize, AudioError>
```

接続中出力ストリームのデバイス側を `device_frames` 分ポンプします。未接続時は `DeviceUnavailable` を返します。

### active_device_id

[コード例を見る](../../examples/mixer/AudioMixer.md#active_device_id)

```rust
pub fn active_device_id(&self) -> Option<&AudioDeviceId>
```

接続中出力ストリームが使用している [`AudioDeviceId`](../device/types/AudioDeviceId.md) を返します。

### active_device_name

[コード例を見る](../../examples/mixer/AudioMixer.md#active_device_name)

```rust
pub fn active_device_name(&self) -> Option<&str>
```

接続中出力ストリームが使用している出力デバイス表示名を返します。

### effective_share_mode

[コード例を見る](../../examples/mixer/AudioMixer.md#effective_share_mode)

```rust
pub fn effective_share_mode(&self) -> Option<ShareMode>
```

接続中出力ストリームの実効 [`ShareMode`](../output/types/ShareMode.md) を返します。

### is_reconnecting

[コード例を見る](../../examples/mixer/AudioMixer.md#is_reconnecting)

```rust
pub fn is_reconnecting(&self) -> bool
```

接続中出力ストリームが再接続フェーズ中かどうかを返します（未接続時は `false`）。

### reconnect_count

[コード例を見る](../../examples/mixer/AudioMixer.md#reconnect_count)

```rust
pub fn reconnect_count(&self) -> u64
```

累計再接続成功回数を返します（未接続時は `0`）。

### reconnect_attempts

[コード例を見る](../../examples/mixer/AudioMixer.md#reconnect_attempts)

```rust
pub fn reconnect_attempts(&self) -> u32
```

現在の連続再試行回数を返します（未接続時は `0`）。

### try_reconnect_now

[コード例を見る](../../examples/mixer/AudioMixer.md#try_reconnect_now)

```rust
pub fn try_reconnect_now(&mut self) -> Result<bool, AudioError>
```

接続中出力ストリームの再接続試行を即時 1 回実行します。未接続時は `DeviceUnavailable` を返します。

## レンダリング・コマンド消費・`SynthSource` 実装（`render.rs`：固有 6 件 ＋ トレイト 4 件）

### drain_commands

[コード例を見る](../../examples/mixer/AudioMixer.md#drain_commands)

```rust
pub fn drain_commands(&mut self) -> usize
```

SPSC コマンドリングの滞留コマンドをロック待ちゼロで全件消費・適用し、処理件数を返します。各 `render_*` メソッドの先頭でも自動的に呼ばれます。

### render_interleaved

[コード例を見る](../../examples/mixer/AudioMixer.md#render_interleaved)

```rust
pub fn render_interleaved(&mut self, out: &mut [f32]) -> Result<usize, AudioError>
```

ヒープ確保ゼロでインターリーブ `f32` フレームを描画し、描画フレーム数を返します。バッファ長がチャンネル数の整数倍でない場合は `InvalidDataLength` を返します。分割バッファサイズが変わっても出力ビット列は一致します。

### render_mono

[コード例を見る](../../examples/mixer/AudioMixer.md#render_mono)

```rust
pub fn render_mono(&mut self, out: &mut [f32]) -> Result<usize, AudioError>
```

ヒープ確保ゼロでモノラル `f32`（`0.5 * (L + R)`）フレームを描画し、`out.len()` を返します。

### render_frames_to_stream

[コード例を見る](../../examples/mixer/AudioMixer.md#render_frames_to_stream)

```rust
pub fn render_frames_to_stream(
    &mut self,
    stream: &mut AudioOutputStream,
    frames: usize,
) -> Result<usize, AudioError>
```

512 サンプルのスタックバッファを用い、ゼロアロケーションで `AudioOutputStream` へ直接描画・供給します。ストリーム側チャンネル数が 0 または 512 を超える場合は `InvalidChannelCount` を返します。

### fill_stream

[コード例を見る](../../examples/mixer/AudioMixer.md#fill_stream)

```rust
pub fn fill_stream(&mut self, stream: &mut AudioOutputStream) -> Result<usize, AudioError>
```

`stream.available_write_frames()` 分をゼロアロケーションで供給します。

### fill_stream_up_to

[コード例を見る](../../examples/mixer/AudioMixer.md#fill_stream_up_to)

```rust
pub fn fill_stream_up_to(
    &mut self,
    stream: &mut AudioOutputStream,
    target_buffered_frames: usize,
) -> Result<usize, AudioError>
```

滞留フレーム数が `target_buffered_frames` に達するまで不足分のみ供給します。既に目標値以上であれば `Ok(0)` を返します。

### synthsource_sample_rate

[コード例を見る](../../examples/mixer/AudioMixer.md#synthsource_sample_rate)

```rust
impl SynthSource for AudioMixer {
    fn sample_rate(&self) -> u32
}
```

[`SynthSource::sample_rate`](../synth/types/SynthSource.md) 実装。`AudioMixer::sample_rate(self)` へ委譲します。

### synthsource_channels

[コード例を見る](../../examples/mixer/AudioMixer.md#synthsource_channels)

```rust
impl SynthSource for AudioMixer {
    fn channels(&self) -> u16
}
```

`SynthSource::channels` 実装。`AudioMixer::channels(self)` へ委譲します。

### synthsource_render_frames_f32

[コード例を見る](../../examples/mixer/AudioMixer.md#synthsource_render_frames_f32)

```rust
impl SynthSource for AudioMixer {
    fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>
}
```

`render_interleaved` へ委譲し、エラー時は `SynthErrorKind::BufferAlignment` へ変換して返します。

### synthsource_render_frames_i16

[コード例を見る](../../examples/mixer/AudioMixer.md#synthsource_render_frames_i16)

```rust
impl SynthSource for AudioMixer {
    fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>
}
```

`drain_commands()` を実行したうえで、各サンプルを `sample_f32_to_i16` で決定論的に変換してインターリーブ描画します。端数がある場合は `SynthErrorKind::BufferAlignment` を返します。
