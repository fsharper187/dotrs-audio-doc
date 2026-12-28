[仕様トップ](../../index.md) > [sequencer](../index.md) > NotePitch ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/NotePitch.md)

# NotePitch

[`SeqEvent::NoteOn`](./SeqEvent.md) および [`TrackBuilder`](../SongBuilder.md) のノート追加メソッドに渡す音高・トリガ表現の列挙型です。

* **再エクスポート：** `dotrs_audio::NotePitch` / `dotrs_audio_synth::NotePitch`
* **定義元：** `crates/dotrs-audio-synth/src/seq/score.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義と全 4 バリアント

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum NotePitch {
    Midi(u8),
    FreqHz(f32),
    NoisePeriod {
        period_index: u8,
        short_mode: bool,
    },
    DpcmTrigger {
        preset_id: u8,
        rate_index: u8,
        delta_start: u8,
    },
}
```

| バリアント | 説明 |
| :--- | :--- |
| `Midi(u8)` | MIDI ノート番号（`0..=127`、例：`60` = C4、`69` = A4 / 440 Hz） |
| `FreqHz(f32)` | 直接周波数指定（Hz、`ChiptuneSequencer` では `[0.5, 192_000.0]`、`SynthSequencer` では `[1.0, 24_000.0]` にクランプ） |
| `NoisePeriod` | ノイズ周期インデックス（`0..=15`）と短周期モードフラグ（`short_mode`） |
| `DpcmTrigger` | DPCM プリセット番号（内蔵 4 種：`0`〜`3`）、レート番号（`0..=15`）、開始デルタ値（`0..=127`） |

## 関連する型

* [`SeqEvent`](./SeqEvent.md) — `NoteOn` イベントでの格納先
* [`SongBuilder` / `TrackBuilder`](../SongBuilder.md) — `step_note` / `step_note_vel` / `step_tied_note` の引数型
