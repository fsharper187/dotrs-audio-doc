[仕様トップ](../../index.md) > [sequencer](../index.md) > SeqEvent ｜ [この型のコード例一覧へ](../../../examples/sequencer/types/SeqEvent.md)

# SeqEvent / TimedEvent

シーケンサが時系列順に発火する単一イベント列挙型 `SeqEvent`（全 15 バリアント）と、tick 位置を付与した `TimedEvent` のリファレンスです。

* **再エクスポート：** `dotrs_audio::{SeqEvent, TimedEvent}` / `dotrs_audio_synth::{SeqEvent, TimedEvent}`
* **定義元：** `crates/dotrs-audio-synth/src/seq/score.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 関連する型

* [`NotePitch`](./NotePitch.md) — `NoteOn` に格納する音高・トリガ表現
* [`CompiledTrack`](./CompiledTrack.md) — `TimedEvent` の格納先

## `SeqEvent` 定義（全 15 バリアント）

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum SeqEvent {
    NoteOn {
        pitch: NotePitch,
        gate_ticks: u64,
        velocity: u8,
        legato: bool,
    },
    NoteOff,
    SetTempoBpm(u16),
    SetVolume(u8),
    SetPulseDuty(u8),
    SetSynthWaveform(u8),
    SetChiptuneEnvelope {
        constant_volume: bool,
        period_or_vol: u8,
    },
    SetSynthAdsr {
        attack_ms: u16,
        decay_ms: u16,
        sustain_pct: u8,
        release_ms: u16,
    },
    SetSynthFilter {
        mode: u8,
        cutoff_hz: u16,
        q_x100: u16,
    },
    SetStereoPan(i8),
    SetVibrato {
        delay_ticks: u16,
        period_ticks: u16,
        depth_cents: u16,
    },
    SetArpeggio {
        semitone_1: i8,
        semitone_2: i8,
        step_ticks: u16,
    },
    SetDetuneCents(i16),
    SetPitchSlideCentsPerTick(i16),
    SetNoiseShortMode(bool),
}
```

| バリアント | 主な用途・範囲 |
| :--- | :--- |
| `NoteOn` | 発音開始（`pitch`, `gate_ticks`, `velocity: 0..=15`, `legato`） |
| `NoteOff` | 明示的消音 |
| `SetTempoBpm(u16)` | 曲中テンポ変更（`20..=600` BPM） |
| `SetVolume(u8)` | 音量変更（`0..=15`） |
| `SetPulseDuty(u8)` | パルス波デューティ比（`0..=3`） |
| `SetSynthWaveform(u8)` | 汎用シンセ波形（`0..=5`） |
| `SetChiptuneEnvelope` | ハードウェアエンベロープ（`constant_volume`, `period_or_vol: 0..=15`） |
| `SetSynthAdsr` | 汎用シンセ ADSR（ms / `sustain_pct: 0..=100`） |
| `SetSynthFilter` | Biquad フィルタ（`mode: 0..=3`, `cutoff_hz`, `q_x100`） |
| `SetStereoPan(i8)` | ステレオパン（`-100..=100`） |
| `SetVibrato` | ビブラート LFO（`delay_ticks`, `period_ticks`, `depth_cents`） |
| `SetArpeggio` | アルペジオ（`semitone_1: -48..=48`, `semitone_2: -48..=48`, `step_ticks`） |
| `SetDetuneCents(i16)` | デチューン（`-200..=200` セント） |
| `SetPitchSlideCentsPerTick(i16)` | ピッチスライド（`-200..=200` セント / tick） |
| `SetNoiseShortMode(bool)` | ノイズ短周期モード切替 |

## `TimedEvent` 定義と公開メソッド

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct TimedEvent {
    pub tick: u64,
    pub event: SeqEvent,
}
```

### new

[コード例を見る](../../../examples/sequencer/types/SeqEvent.md#new)

```rust
pub const fn new(tick: u64, event: SeqEvent) -> Self
```

tick 位置と `SeqEvent` から `TimedEvent` を構築します。
