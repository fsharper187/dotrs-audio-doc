[仕様トップ](../../index.md) > [mixer](../index.md) > VoicePlayParams ｜ [この型のコード例一覧へ](../../../examples/mixer/types/VoicePlayParams.md)

# VoicePlayParams

シンセパッチ・アルケタイプ効果音・PCM クリップを発音する際の共通パラメータ値型です。出力先バス・ゲイン・ステレオパン・ピッチ倍率・優先度・ループモード・[`ChiptuneSynth`](../../synth/ChiptuneSynth.md) ダッキングマスク・フェードイン長をまとめて指定できます。

* **再エクスポート：** `dotrs_audio::VoicePlayParams` / `dotrs_audio::mixer::VoicePlayParams`
* **定義元：** `crates/dotrs-audio/src/mixer/voice_pool.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct VoicePlayParams { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`
* **トレイト実装：** `Default`（`VoicePlayParams::new()` を返します）
* **既定値：** `bus = MixerBus::Sfx`, `gain = 1.0`, `pan = 0.0`, `pitch_scale = 1.0`, `priority = 128`, `loop_mode = LoopMode::OneShot`, `chiptune_duck_mask = ChiptuneChannelMask::NONE`, `fade_in_frames = 0`

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定パラメータを構築（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#new) |
| `with_bus` | `Self` | 出力先サブバスを設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_bus) |
| `with_gain` | `Self` | ゲインを `[0.0, 2.0]` へクランプ設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_gain) |
| `with_pan` | `Self` | ステレオパンを `[-1.0, 1.0]` へクランプ設定 | [例](../../../examples/mixer/types/VoicePlayParams.md#with_pan) |
| `with_pitch_scale` | `Self` | 再生ピッチ倍率を `[0.125, 4.0]` へクランプ設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_pitch_scale) |
| `with_priority` | `Self` | ボイス優先度（大きいほど高優先度）を設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_priority) |
| `with_loop_mode` | `Self` | PCM クリップのループモードを設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_loop_mode) |
| `with_chiptune_duck` | `Self` | 発音中に一時ダッキングするチャンネルマスクを設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_chiptune_duck) |
| `with_fade_in_frames` | `Self` | 発音開始時の線形フェードイン長を設定（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#with_fade_in_frames) |
| `bus` | `MixerBus` | 出力先バスを取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#bus) |
| `gain` | `f32` | ゲインを取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#gain) |
| `pan` | `f32` | ステレオパンを取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#pan) |
| `pitch_scale` | `f32` | ピッチ倍率を取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#pitch_scale) |
| `priority` | `u8` | 優先度を取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#priority) |
| `loop_mode` | `LoopMode` | ループモードを取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#loop_mode) |
| `chiptune_duck_mask` | `ChiptuneChannelMask` | ダッキングマスクを取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#chiptune_duck_mask) |
| `fade_in_frames` | `u32` | フェードイン長を取得（`const fn`） | [例](../../../examples/mixer/types/VoicePlayParams.md#fade_in_frames) |

## メソッド詳細

### new

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#new)

```rust
pub const fn new() -> Self
```

既定値（`MixerBus::Sfx`, `gain = 1.0`, `pan = +0.0`, `pitch_scale = 1.0`, `priority = 128`, `LoopMode::OneShot`, ダッキングなし, `fade_in_frames = 0`）で構築します。

### with_bus

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_bus)

```rust
pub const fn with_bus(mut self, bus: MixerBus) -> Self
```

出力先の [`MixerBus`](./MixerBus.md) を指定します。

### with_gain

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_gain)

```rust
pub const fn with_gain(mut self, gain: f32) -> Self
```

ボイスゲインを設定します。非有限値・負値は `+0.0`、`2.0` 超過は `2.0` にクランプされます。

### with_pan

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_pan)

```rust
pub fn with_pan(mut self, pan: f32) -> Self
```

ステレオパンを設定します。非有限値・`-0.0` は `+0.0` に正規化され、`[-1.0, 1.0]` にクランプされます。

### with_pitch_scale

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_pitch_scale)

```rust
pub const fn with_pitch_scale(mut self, pitch_scale: f32) -> Self
```

再生ピッチ倍率を設定します。非有限値・非正値は `1.0` に戻り、それ以外は `[0.125, 4.0]` にクランプされます。実行時はバス共通ピッチ倍率と乗算されます。

### with_priority

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_priority)

```rust
pub const fn with_priority(mut self, priority: u8) -> Self
```

ボイススチール時に比較される優先度を設定します。値が大きいほど奪われにくくなります。

### with_loop_mode

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_loop_mode)

```rust
pub const fn with_loop_mode(mut self, loop_mode: LoopMode) -> Self
```

PCM クリップ再生時の [`LoopMode`](./LoopMode.md) を指定します。シンセボイス発音時は無視されます。

### with_chiptune_duck

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_chiptune_duck)

```rust
pub const fn with_chiptune_duck(mut self, mask: ChiptuneChannelMask) -> Self
```

当該ボイスが発音中のあいだ一時的にダッキングする [`ChiptuneChannelMask`](../../synth/types/ChiptuneChannelMask.md) を設定します。

### with_fade_in_frames

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#with_fade_in_frames)

```rust
pub const fn with_fade_in_frames(mut self, frames: u32) -> Self
```

発音開始時の線形フェードイン長（フレーム数）を設定します。`0` で即時最大ゲインから開始します。

### bus

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#bus)

```rust
pub const fn bus(self) -> MixerBus
```

設定済みの出力先バスを返します。

### gain

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#gain)

```rust
pub const fn gain(self) -> f32
```

クランプ済みのボイスゲインを返します。

### pan

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#pan)

```rust
pub const fn pan(self) -> f32
```

クランプ済みのステレオパンを返します。

### pitch_scale

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#pitch_scale)

```rust
pub const fn pitch_scale(self) -> f32
```

クランプ済みの再生ピッチ倍率を返します。

### priority

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#priority)

```rust
pub const fn priority(self) -> u8
```

ボイス優先度を返します。

### loop_mode

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#loop_mode)

```rust
pub const fn loop_mode(self) -> LoopMode
```

ループモードを返します。

### chiptune_duck_mask

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#chiptune_duck_mask)

```rust
pub const fn chiptune_duck_mask(self) -> ChiptuneChannelMask
```

ダッキング対象のチャンネルマスクを返します。

### fade_in_frames

[コード例を見る](../../../examples/mixer/types/VoicePlayParams.md#fade_in_frames)

```rust
pub const fn fade_in_frames(self) -> u32
```

フェードイン長（フレーム数）を返します。

## 関連型・リンク

* [`AudioMixer`](../AudioMixer.md) — `play_patch` / `play_patch_direct` / `play_archetype_sfx` / `play_clip`
* [`MixerCommand`](./MixerCommand.md) — SPSC コマンド経由での発音指定
* [`ChiptuneChannelMask`](../../synth/types/ChiptuneChannelMask.md) — チップチューン音源のダッキングマスク
* [`LoopMode`](./LoopMode.md) — PCM クリップのループモード
