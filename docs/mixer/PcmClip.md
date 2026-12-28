[仕様トップ](../index.md) > [mixer](./index.md) > PcmClip ｜ [この型のコード例一覧へ](../../examples/mixer/PcmClip.md)

# PcmClip

`Arc<[f32]>` によって不変共有される、クォータ検証・サニタイズ済みの PCM オーディオクリップです。`clone()` のコストは参照カウントの加算のみであるため、登録済みクリップを複数ボイスで同時再生しても波形データのコピーは発生しません。

* **再エクスポート：** `dotrs_audio::PcmClip` / `dotrs_audio::mixer::PcmClip`
* **定義元：** `crates/dotrs-audio/src/mixer/clip.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Debug)]
pub struct PcmClip { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`
* **正規化ルール：**
  * 入力サンプルレート・チャンネル数・サンプル数は [`AudioQuota`](../core/AudioQuota.md) で事前検証されます。
  * 3ch 以上の多チャンネル入力は `map_frame_channels` で決定論的にステレオ 2ch へダウンミックスされます。
  * 全サンプルは [`sanitize_sample_f32`](../core/SampleSanitizer.md) によってサニタイズされます。

## 関連する補助型

* [`ClipId`](./types/ClipId.md) — ミキサー登録時の識別子
* [`LoopMode` / `LoopRange`](./types/LoopMode.md) — 再生時のループ方式
* [`AudioQuota`](../core/AudioQuota.md) / [`AudioError`](../core/types/AudioError.md) — クォータ検証・エラー型
* [`SynthPatch`](../synth/SynthPatch.md) — 事前レンダリング元パッチ

## 公開メソッド

### create_from_f32

[コード例を見る](../../examples/mixer/PcmClip.md#create_from_f32)

```rust
pub fn create_from_f32(
    samples: &[f32],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

インターリーブ `f32` サンプル配列から `PcmClip` を構築します。

* **エラー条件：**
  * `sample_rate` / `channels` / `samples.len()`（および 3ch 以上のダウンミックス後要素数）がクォータ違反の場合
  * `channels == 0` または `samples.len() % channels != 0` の場合（`InvalidDataLength`）

### create_from_i16

[コード例を見る](../../examples/mixer/PcmClip.md#create_from_i16)

```rust
pub fn create_from_i16(
    samples: &[i16],
    sample_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

インターリーブ `i16` サンプル配列を `sample_i16_to_f32` で変換したうえで `create_from_f32` へ委譲して構築します。

### create_from_sfx_patch

[コード例を見る](../../examples/mixer/PcmClip.md#create_from_sfx_patch)

```rust
pub fn create_from_sfx_patch(
    patch: &SynthPatch,
    sample_rate: u32,
    max_frames: usize,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

[`SynthPatch`](../synth/SynthPatch.md) を `render_sfx_mono` で事前レンダリングし、モノラル 1ch のワンショット `PcmClip` を構築します。

### sample_rate

[コード例を見る](../../examples/mixer/PcmClip.md#sample_rate)

```rust
pub const fn sample_rate(&self) -> u32
```

クリップのサンプルレート（Hz）を返します。

### channels

[コード例を見る](../../examples/mixer/PcmClip.md#channels)

```rust
pub const fn channels(&self) -> u16
```

クリップのチャンネル数を返します。3ch 以上の入力は構築時にダウンミックスされるため、常に `1` または `2` です。

### frames

[コード例を見る](../../examples/mixer/PcmClip.md#frames)

```rust
pub const fn frames(&self) -> usize
```

クリップの総フレーム数を返します。

### samples

[コード例を見る](../../examples/mixer/PcmClip.md#samples)

```rust
pub fn samples(&self) -> &[f32]
```

サニタイズ済みのインターリーブ `f32` サンプルスライスを返します。
