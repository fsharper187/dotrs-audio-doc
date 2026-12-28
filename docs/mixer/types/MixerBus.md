[仕様トップ](../../index.md) > [mixer](../index.md) > MixerBus ｜ [この型のコード例一覧へ](../../../examples/mixer/types/MixerBus.md)

# MixerBus

リアルタイムミキサーにおける 4 系統のオーディオバスを識別する列挙型です。BGM・効果音・UI 通知音をそれぞれ独立したサブバスとして制御し、最終的に `Master` バスへ合流させたうえでマスター保護段（リミッタ＋ソフトクリッパ）へ渡します。

* **再エクスポート：** `dotrs_audio::MixerBus` / `dotrs_audio::mixer::MixerBus`
* **定義元：** `crates/dotrs-audio/src/mixer/bus.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq, Hash)]
pub enum MixerBus {
    Master,
    Bgm,
    #[default]
    Sfx,
    Ui,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`, `Hash`
* **既定値：** `MixerBus::Sfx`

## バリアント一覧

| バリアント | 役割 | 処理順序・用途 |
| :--- | :--- | :--- |
| `Master` | マスターバス | 全サブバス（`Bgm` / `Sfx` / `Ui`）の合流後、[`MasterLimiter`](../MasterLimiter.md) の直前でゲイン・パン・ミュートを適用 |
| `Bgm` | BGM サブバス | 統合 [`ChiptuneSynth`](../../synth/ChiptuneSynth.md)・[`GeneralSynth`](../../synth/GeneralSynth.md)・BGM シーケンサの既定出力先 |
| `Sfx` | 効果音サブバス | [`VoicePlayParams`](./VoicePlayParams.md) の既定出力先（`#[default]`） |
| `Ui` | UI 通知音サブバス | 決定音・警告音・通知クリック音などを BGM / ゲーム効果音から独立して調整するためのサブバス |

## 関連定数

### ALL

```rust
pub const ALL: [Self; 4] = [Self::Master, Self::Bgm, Self::Sfx, Self::Ui];
```

全 4 バスの列挙配列です。全バスに対して一括で [`BusConfig`](./BusConfig.md) を取得したり、初期設定を適用したりする際に利用します。

## 関連型・リンク

* [`AudioMixer`](../AudioMixer.md) — `set_bus_gain` / `set_bus_pan` / `set_bus_mute` / `set_bus_pitch` / `stop_bus` / `bus_config`
* [`BusConfig`](./BusConfig.md) — バス単位のゲイン・パン・ミュート・ピッチ倍率スナップショット
* [`VoicePlayParams`](./VoicePlayParams.md) — 発音時の出力先バス指定
* [`MixerCommand`](./MixerCommand.md) — SPSC コマンドリング経由のバス制御
