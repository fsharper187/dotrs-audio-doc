[仕様トップ](../../index.md) > [sequencer](../index.md) > SequencerLoopMode ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/SequencerLoopMode.md)

# SequencerLoopMode

[`ChiptuneSequencer`](../ChiptuneSequencer.md) および [`SynthSequencer`](../SynthSequencer.md) がスコア終端に到達した際のループ動作を指定する列挙型です。

* **再エクスポート：** `dotrs_audio::SequencerLoopMode` / `dotrs_audio_synth::SequencerLoopMode`
* **定義元：** `crates/dotrs-audio-synth/src/seq/seq_common.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とバリアント

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum SequencerLoopMode {
    OneShot,
    LoopCount(u32),
    #[default]
    Infinite,
}
```

| バリアント | 動作 |
| :--- | :--- |
| `OneShot` | 終端まで 1 回再生して `SequencerState::Finished` へ遷移し、消音またはリセットします |
| `LoopCount(u32)` | 指定回数再生した時点で `Finished` へ遷移します（`0` 指定時も 1 回再生して終了） |
| `Infinite`（既定値） | `$` マスターループ開始点（未指定時は tick `0`）へ無限に折り返します |

## 関連する型

* [`SequencerState`](./SequencerState.md) — 終端到達時の遷移先状態
* [`ChiptuneSequencer`](../ChiptuneSequencer.md) / [`SynthSequencer`](../SynthSequencer.md) — 利用元シーケンサ
