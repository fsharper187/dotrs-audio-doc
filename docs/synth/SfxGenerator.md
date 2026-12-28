[仕様トップ](../index.md) > [synth](./index.md) > SfxGenerator ｜ [この型のコード例一覧へ](../../examples/synth/SfxGenerator.md)

# SfxGenerator

決定論的ワンショット効果音（SE）のプリセットビルダー `SfxPatchBuilder`、シード駆動生成器 `SfxGenerator`、描画上限フレーム数定数 `MAX_SFX_RENDER_FRAMES`、および描画関数 `render_sfx_mono` / `render_sfx_interleaved` / `render_sfx_with_quota` を収録します。

* **収録シンボル：** `SfxGenerator`, `SfxPatchBuilder`, `MAX_SFX_RENDER_FRAMES`, `render_sfx_mono`, `render_sfx_interleaved`, `render_sfx_with_quota`
* **再公開パス：**
  * `SfxGenerator` / `SfxPatchBuilder` / `MAX_SFX_RENDER_FRAMES` / `render_sfx_mono` / `render_sfx_interleaved`：`dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio_synth::<Sym>`
  * `render_sfx_with_quota`：`dotrs_audio::render_sfx_with_quota` / `dotrs_audio::synth::render_sfx_with_quota` / `dotrs_audio::synth_bridge::render_sfx_with_quota`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 関連定数

### MAX_SFX_RENDER_FRAMES

```rust
pub const MAX_SFX_RENDER_FRAMES: usize = 3_840_000;
```

ワンショット効果音レンダリングで許可される最大フレーム数です。

## SfxPatchBuilder

```rust
pub struct SfxPatchBuilder;
```

周波数クランプ `[20.0, 16_000.0]` Hz、継続時間クランプ `[0.01, 10.0]` 秒（非有限時は `0.15` 秒）を適用して定番効果音パッチを構築します。

### sfxpatchbuilder_blip

```rust
pub fn blip(freq_hz: f32, duration_secs: f32) -> SynthPatch
```

短い通知・決定向けのブリップ音パッチを生成します。

### sfxpatchbuilder_chime

```rust
pub fn chime(base_freq_hz: f32, interval_semitones: f32, duration_secs: f32) -> SynthPatch
```

2 段階音程のチャイム音パッチを生成します。

### sfxpatchbuilder_sweep_up

```rust
pub fn sweep_up(start_freq_hz: f32, end_freq_hz: f32, duration_secs: f32) -> SynthPatch
```

上昇ピッチスイープ効果音パッチを生成します。

### sfxpatchbuilder_sweep_down

```rust
pub fn sweep_down(start_freq_hz: f32, end_freq_hz: f32, duration_secs: f32) -> SynthPatch
```

下降ピッチスイープ効果音パッチを生成します。

### sfxpatchbuilder_laser

```rust
pub fn laser(start_freq_hz: f32, end_freq_hz: f32, duration_secs: f32) -> SynthPatch
```

高速下降ピッチのレーザー効果音パッチを生成します。

### sfxpatchbuilder_impact

```rust
pub fn impact(punch_freq_hz: f32, cutoff_hz: f32, duration_secs: f32) -> SynthPatch
```

低域アタック＋フィルタ付きインパクト効果音パッチを生成します。

### sfxpatchbuilder_noise_burst

```rust
pub fn noise_burst(
    use_pink_noise: bool,
    filter_mode: BiquadMode,
    start_cutoff_hz: f32,
    end_cutoff_hz: f32,
    duration_secs: f32,
) -> SynthPatch
```

ホワイトまたはピンクノイズとフィルタスイープを組み合わせたノイズバーストパッチを生成します。

### sfxpatchbuilder_alert

```rust
pub fn alert(freq_hz: f32, mod_rate_hz: f32, duration_secs: f32) -> SynthPatch
```

周期変調を伴うアラート・警告音パッチを生成します。

## SfxGenerator

```rust
pub struct SfxGenerator;
```

### sfxgenerator_generate

```rust
pub fn generate(archetype: SfxArchetype, seed: u64) -> SynthPatch
```

[`SfxArchetype`](./types/SfxArchetype.md) と決定論シード値から効果音パッチを生成します。同一入力からは全環境で同一パッチが得られます。

### sfxgenerator_mutate

```rust
pub fn mutate(base: &SynthPatch, seed: u64, amount: f32) -> SynthPatch
```

基準パッチ `base` をシード値と変化量 `amount`（`[0.0, 1.0]` クランプ）に従って決定論的に変異させます。

## 自由関数

### render_sfx_mono

```rust
pub fn render_sfx_mono(
    patch: &SynthPatch,
    sample_rate: u32,
    max_frames: usize,
) -> Result<Vec<f32>, SynthError>
```

ワンショット効果音パッチをモノラル `f32` PCM へ描画します。`sustain_hold_secs` が `None` の場合は `max_frames * 3 / 4` フレーム目で自動的に `note_off` を実行し、上限到達時に発音中であれば末尾最大 64 サンプルを `+0.0` へフェードアウトします。

### render_sfx_interleaved

```rust
pub fn render_sfx_interleaved(
    patch: &SynthPatch,
    sample_rate: u32,
    channels: u16,
    max_frames: usize,
) -> Result<Vec<f32>, SynthError>
```

チャンネル数（`1` または `2`）を指定してインターリーブ `f32` PCM へ描画します。

### render_sfx_with_quota

```rust
pub fn render_sfx_with_quota(
    patch: &SynthPatch,
    sample_rate: u32,
    channels: u16,
    max_frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<f32>, AudioError>
```

[`AudioQuota`](../core/AudioQuota.md) による事前検証（`f32` WAVE 相当 58 バイトヘッダ込み容量・サンプルレート・チャンネル数・オーバーフロー検査）を行ったうえでインターリーブ `f32` PCM へ描画します。エラー時は [`AudioError`](../core/types/AudioError.md) を返します。

## 関連項目

* [`SfxArchetype`](./types/SfxArchetype.md) / [`SynthPatch`](./SynthPatch.md) / [`SynthWavExport`](./SynthWavExport.md) / [`AudioQuota`](../core/AudioQuota.md) / [`AudioMixer`](../mixer/AudioMixer.md)
