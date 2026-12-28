[仕様トップ](../../index.md) > [synth](../index.md) > SynthWaveform ｜ [この型のコード例一覧へ](../../../examples/synth/types/SynthWaveform.md)

# SynthWaveform

[`SynthOscillator`](../SynthOscillator.md) および [`SynthPatch`](../SynthPatch.md) で使用する 6 種波形の列挙型です。

* **再公開パス：** `dotrs_audio::SynthWaveform` / `dotrs_audio::synth::SynthWaveform` / `dotrs_audio_synth::SynthWaveform`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 列挙定義

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum SynthWaveform {
    #[default]
    Sine,
    Saw,
    VariablePulse,
    Triangle,
    WhiteNoise,
    PinkNoise,
}
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Sine` | 正弦波（既定値） |
| `Saw` | のこぎり波 |
| `VariablePulse` | 可変デューティ比パルス波（PWM 対応） |
| `Triangle` | 三角波 |
| `WhiteNoise` | SplitMix64 決定論ホワイトノイズ |
| `PinkNoise` | Paul Kellet 7 段 IIR 決定論ピンクノイズ（出力ゲイン `0.18`） |

## 関連項目

* [`SynthOscillator`](../SynthOscillator.md) / [`SynthPatch`](../SynthPatch.md)
