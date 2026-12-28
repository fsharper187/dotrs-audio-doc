[仕様トップ](../../index.md) > [synth](../index.md) > SfxArchetype ｜ [この型のコード例一覧へ](../../../examples/synth/types/SfxArchetype.md)

# SfxArchetype

[`SfxGenerator::generate`](../SfxGenerator.md#sfxgenerator_generate) で使用する効果音アーキタイプ分類の列挙型です。

* **再公開パス：** `dotrs_audio::SfxArchetype` / `dotrs_audio::synth::SfxArchetype` / `dotrs_audio_synth::SfxArchetype`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 列挙定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SfxArchetype {
    Blip,
    Chime,
    SweepUp,
    SweepDown,
    Laser,
    Impact,
    NoiseBurst,
    Alert,
}
```

## 関連定数

```rust
pub const ALL: [Self; 8] = [
    Self::Blip,
    Self::Chime,
    Self::SweepUp,
    Self::SweepDown,
    Self::Laser,
    Self::Impact,
    Self::NoiseBurst,
    Self::Alert,
];
```

## バリアント一覧

| バリアント | 説明 |
| :--- | :--- |
| `Blip` | 短い通知・決定向けのブリップ音 |
| `Chime` | 2 段階音程のチャイム音 |
| `SweepUp` | 上昇ピッチスイープ音 |
| `SweepDown` | 下降ピッチスイープ音 |
| `Laser` | 高速下降ピッチのレーザー音 |
| `Impact` | 低域アタック＋フィルタ付きインパクト音 |
| `NoiseBurst` | フィルタスイープ付きノイズバースト音 |
| `Alert` | 周期変調を伴うアラート・警告音 |

## 関連項目

* [`SfxGenerator`](../SfxGenerator.md) / [`SynthPatch`](../SynthPatch.md)
