[仕様トップ](../../index.md) > [synth](../index.md) > SynthSource ｜ [この型のコード例一覧へ](../../../examples/synth/types/SynthSource.md)

# SynthSource

ストリーム供給および WAV 書き出しへ直結可能なシンセ音源トレイトです。

* **再公開パス：** `dotrs_audio::SynthSource` / `dotrs_audio::synth::SynthSource` / `dotrs_audio_synth::SynthSource`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## トレイト定義

```rust
pub trait SynthSource {
    fn sample_rate(&self) -> u32;
    fn channels(&self) -> u16;
    fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>;
    fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>;
}
```

## 必須メソッド

* `sample_rate(&self) -> u32`：出力サンプルレート（Hz）を返します。
* `channels(&self) -> u16`：出力チャンネル数（`1` または `2`）を返します。
* `render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError>`：ヒープ確保ゼロでインターリーブ `f32` フレームを描画し、書き込んだフレーム数を返します。
* `render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError>`：ヒープ確保ゼロで決定論量子化したインターリーブ `i16` フレームを描画し、書き込んだフレーム数を返します。

## 主な実装型

* 本ドメイン：[`ChiptuneSynth`](../ChiptuneSynth.md), [`GeneralSynth`](../GeneralSynth.md)
* 他ドメイン：[`ChiptuneSequencer`](../../sequencer/ChiptuneSequencer.md), [`SynthSequencer`](../../sequencer/SynthSequencer.md)

## 関連項目

* [`SynthWavExport`](../SynthWavExport.md) / [`SynthError`](./SynthError.md) / [`AudioOutputStream`](../../output/AudioOutputStream.md)
