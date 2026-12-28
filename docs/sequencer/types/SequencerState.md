[仕様トップ](../../index.md) > [sequencer](../index.md) > SequencerState ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/SequencerState.md)

# SequencerState

[`ChiptuneSequencer`](../ChiptuneSequencer.md) および [`SynthSequencer`](../SynthSequencer.md) の現在の再生状態を表す列挙型です。

* **再エクスポート：** `dotrs_audio::SequencerState` / `dotrs_audio_synth::SequencerState`
* **定義元：** `crates/dotrs-audio-synth/src/seq/seq_common.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とバリアント

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SequencerState {
    Playing,
    Paused,
    Stopped,
    Finished,
}
```

| バリアント | 説明 |
| :--- | :--- |
| `Playing` | 再生中。描画呼び出しごとに tick を進め音声を出力します |
| `Paused` | 一時停止中。無音を出力し tick を保持します（`resume()` で `Playing` へ復帰） |
| `Stopped` | 停止中。無音を出力し tick を保持します（`restart()` で先頭から再開） |
| `Finished` | `OneShot` または `LoopCount` の再生を完了した状態。`is_finished()` が `true` を返します |

## 関連する型

* [`SequencerLoopMode`](./SequencerLoopMode.md) — `Finished` 遷移条件を決めるモード
* [`ChiptuneSequencer`](../ChiptuneSequencer.md) / [`SynthSequencer`](../SynthSequencer.md) — 状態保持元
