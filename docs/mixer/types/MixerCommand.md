[仕様トップ](../../index.md) > [mixer](../index.md) > MixerCommand ｜ [この型のコード例一覧へ](../../../examples/mixer/types/MixerCommand.md)

# MixerCommand

ロックフリー SPSC コマンドリング（[`MixerCommandQueue`](../MixerCommandQueue.md) / `MixerCommandSender`）経由でゲームスレッドや UI スレッドからオーディオレンダースレッドへ送信される指令列挙型です。内部では固定長 4 ワード（`[u64; 4]`）のパケットにパックされ、ヒープ確保・ロック待ちゼロで受け渡されます。

* **再エクスポート：** `dotrs_audio::MixerCommand` / `dotrs_audio::mixer::MixerCommand`
* **定義元：** `crates/dotrs-audio/src/mixer/command.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum MixerCommand {
    PlayPatch {
        patch_id: PatchId,
        params: VoicePlayParams,
    },
    PlayArchetypeSfx {
        archetype: SfxArchetype,
        seed: u64,
        params: VoicePlayParams,
    },
    PlayClip {
        clip_id: ClipId,
        params: VoicePlayParams,
    },
    StopVoice {
        handle: VoiceHandle,
        fade_out_frames: u32,
    },
    SetVoiceGain {
        handle: VoiceHandle,
        gain: f32,
    },
    SetVoicePan {
        handle: VoiceHandle,
        pan: f32,
    },
    SetVoicePitch {
        handle: VoiceHandle,
        pitch_scale: f32,
    },
    SetBusGain {
        bus: MixerBus,
        gain: f32,
    },
    SetBusPan {
        bus: MixerBus,
        pan: f32,
    },
    SetBusMute {
        bus: MixerBus,
        muted: bool,
    },
    SetBusPitch {
        bus: MixerBus,
        pitch_scale: f32,
    },
    StopBus {
        bus: MixerBus,
        fade_out_frames: u32,
    },
    StopAll {
        fade_out_frames: u32,
    },
    SetPaused {
        paused: bool,
    },
    SetLimiterEnabled {
        enabled: bool,
    },
    SetSoftClipMode {
        mode: SoftClipMode,
    },
    SetBgmTempoScale {
        scale: f32,
    },
    PauseBgmSequencer,
    ResumeBgmSequencer,
    RestartBgmSequencer,
    StopBgmSequencer,
    SetBgmTrackMuted {
        track_index: u8,
        muted: bool,
    },
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`

## 全 22 バリアント一覧

| # | バリアント | 説明 |
| :-: | :--- | :--- |
| 1 | `PlayPatch { patch_id, params }` | 登録済み [`PatchId`](./PatchId.md) をシンセボイスプールで発音 |
| 2 | `PlayArchetypeSfx { archetype, seed, params }` | [`SfxArchetype`](../../synth/types/SfxArchetype.md) とシードから決定論 SE を発音 |
| 3 | `PlayClip { clip_id, params }` | 登録済み [`ClipId`](./ClipId.md) を PCM クリップボイスプールで再生 |
| 4 | `StopVoice { handle, fade_out_frames }` | 指定 [`VoiceHandle`](./VoiceHandle.md) をフェードアウト停止（`0` で即時停止） |
| 5 | `SetVoiceGain { handle, gain }` | 指定ボイスのゲインを更新 |
| 6 | `SetVoicePan { handle, pan }` | 指定ボイスのステレオパンを更新 |
| 7 | `SetVoicePitch { handle, pitch_scale }` | 指定ボイスの再生ピッチ倍率を更新 |
| 8 | `SetBusGain { bus, gain }` | 指定 [`MixerBus`](./MixerBus.md) のゲインを更新（スムージング対象） |
| 9 | `SetBusPan { bus, pan }` | 指定バスのパンを更新（スムージング対象） |
| 10 | `SetBusMute { bus, muted }` | 指定バスのミュート状態を切替（スムージング対象） |
| 11 | `SetBusPitch { bus, pitch_scale }` | 指定バスの共通ピッチ倍率を更新 |
| 12 | `StopBus { bus, fade_out_frames }` | 指定バス上の全シンセ／クリップボイスを停止 |
| 13 | `StopAll { fade_out_frames }` | 全バス上の全シンセ／クリップボイスを停止 |
| 14 | `SetPaused { paused }` | ミキサー全体の一時停止／再開を切替 |
| 15 | `SetLimiterEnabled { enabled }` | マスターリミッタの有効／無効を切替 |
| 16 | `SetSoftClipMode { mode }` | [`SoftClipMode`](./MasterLimiterTypes.md) を変更 |
| 17 | `SetBgmTempoScale { scale }` | BGM シーケンサのリアルタイムテンポ倍率（`[0.25, 4.0]`、音高不変）を変更 |
| 18 | `PauseBgmSequencer` | BGM シーケンサを一時停止 |
| 19 | `ResumeBgmSequencer` | BGM シーケンサを再開 |
| 20 | `RestartBgmSequencer` | BGM シーケンサを先頭から再生し直す |
| 21 | `StopBgmSequencer` | BGM シーケンサを停止 |
| 22 | `SetBgmTrackMuted { track_index, muted }` | BGM シーケンサ内トラック（`u8`）のミュート状態を切替 |

## 関連型・リンク

* [`MixerCommandQueue`](../MixerCommandQueue.md) — `MixerCommandQueue` / `MixerCommandSender`
* [`AudioMixer`](../AudioMixer.md) — `drain_commands` および描画メソッドによる自動消費
* [`SfxArchetype`](../../synth/types/SfxArchetype.md) — 効果音アルケタイプ
* [`SoftClipMode`](./MasterLimiterTypes.md) — ソフトクリッパ動作モード
