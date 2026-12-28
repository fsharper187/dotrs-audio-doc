[仕様トップ](../../index.md) > [synth](../index.md) > PitchAndNote ｜ [この型のコード例一覧へ](../../../examples/synth/types/PitchAndNote.md)

# PitchAndNote

12 平均律の音名 `NoteName`、検証済み MIDI 音階ノート `Note`（`C2`〜`C7` 全 61 関連定数）、統一音程型 `Pitch`、および MIDI 周波数変換関数 `midi_to_hz` / `midi_cents_to_hz` を収録します。

* **収録シンボル：** `Note`, `NoteName`, `Pitch`, `midi_to_hz`, `midi_cents_to_hz`
* **再公開パス：** `dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio_synth::<Sym>`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## NoteName

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Ord, PartialOrd)]
pub enum NoteName {
    C,
    Cs,
    D,
    Ds,
    E,
    F,
    Fs,
    G,
    Gs,
    A,
    As,
    B,
}
```

### 異名同音関連定数（フラット別名）

| 定数名 | 値 | 説明 |
| :--- | :--- | :--- |
| `DF` | `Self::Cs` | D フラット（`Cs` の異名同音） |
| `EF` | `Self::Ds` | E フラット（`Ds` の異名同音） |
| `GF` | `Self::Fs` | G フラット（`Fs` の異名同音） |
| `AF` | `Self::Gs` | A フラット（`Gs` の異名同音） |
| `BF` | `Self::As` | B フラット（`As` の異名同音） |

### notename_semitone_offset

```rust
pub const fn semitone_offset(self) -> i32
```

`C = 0` から `B = 11` までの半音オフセットを返します。

## Note

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Ord, PartialOrd)]
pub struct Note { /* 内部フィールド非公開 */ }
```

検証済みの MIDI 音階ノート（`0..=127`、`C4` = 60、`A4` = 69 = 440.0 Hz）です。

### 関連定数全 61 個（`C2`〜`C7`）

| オクターブ | 定数と MIDI ノート番号 |
| :--- | :--- |
| オクターブ 2（36〜47） | `C2` = 36, `CS2` = 37, `D2` = 38, `DS2` = 39, `E2` = 40, `F2` = 41, `FS2` = 42, `G2` = 43, `GS2` = 44, `A2` = 45, `AS2` = 46, `B2` = 47 |
| オクターブ 3（48〜59） | `C3` = 48, `CS3` = 49, `D3` = 50, `DS3` = 51, `E3` = 52, `F3` = 53, `FS3` = 54, `G3` = 55, `GS3` = 56, `A3` = 57, `AS3` = 58, `B3` = 59 |
| オクターブ 4（60〜71） | `C4` = 60, `CS4` = 61, `D4` = 62, `DS4` = 63, `E4` = 64, `F4` = 65, `FS4` = 66, `G4` = 67, `GS4` = 68, `A4` = 69, `AS4` = 70, `B4` = 71 |
| オクターブ 5（72〜83） | `C5` = 72, `CS5` = 73, `D5` = 74, `DS5` = 75, `E5` = 76, `F5` = 77, `FS5` = 78, `G5` = 79, `GS5` = 80, `A5` = 81, `AS5` = 82, `B5` = 83 |
| オクターブ 6（84〜95） | `C6` = 84, `CS6` = 85, `D6` = 86, `DS6` = 87, `E6` = 88, `F6` = 89, `FS6` = 90, `G6` = 91, `GS6` = 92, `A6` = 93, `AS6` = 94, `B6` = 95 |
| オクターブ 7（96） | `C7` = 96 |

### note_create

```rust
pub const fn create(name: NoteName, octave: i8) -> Result<Self, SynthError>
```

音名とオクターブ番号（`C-1 = 0` から `G9 = 127`）からノートを構築します。範囲外の場合は `SynthErrorKind::InvalidNote` を返します。

### note_from_midi

```rust
pub const fn from_midi(midi_note: u8) -> Result<Self, SynthError>
```

MIDI ノート番号（`0..=127`）からノートを構築します。

### note_midi_number

```rust
pub const fn midi_number(self) -> u8
```

MIDI ノート番号（`0..=127`）を返します。

### note_octave

```rust
pub const fn octave(self) -> i8
```

オクターブ番号（`-1..=9`）を返します。

### note_name

```rust
pub const fn name(self) -> NoteName
```

音名（`NoteName`）を返します。

### note_to_hz

```rust
pub fn to_hz(self) -> f32
```

3 環境 0 ULP 決定論の周波数（Hz）を返します。

## Pitch

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum Pitch {
    Hz(f32),
    Midi(u8),
    MidiCents { midi: u8, cents: i16 },
    Note(Note),
}
```

### pitch_hz

```rust
pub const fn hz(freq_hz: f32) -> Self
```

周波数（Hz）指定の音程を生成します。

### pitch_midi

```rust
pub const fn midi(midi_note: u8) -> Self
```

MIDI ノート指定の音程を生成します。

### pitch_midi_cents

```rust
pub const fn midi_cents(midi_note: u8, cents: i16) -> Self
```

MIDI ノートとセント偏差指定の音程を生成します。

### pitch_note

```rust
pub const fn note(note: Note) -> Self
```

`Note` 指定の音程を生成します。

### pitch_to_hz

```rust
pub fn to_hz(self) -> Result<f32, SynthError>
```

音程を周波数（Hz）へ変換します。`Hz` は有限かつ `0.5..=1_000_000.0` Hz、`Midi` / `MidiCents` は MIDI `0..=127` およびセント `-1200..=1200` を検証します。

## 自由関数

### midi_to_hz

```rust
pub fn midi_to_hz(midi_note: u8) -> Result<f32, SynthError>
```

MIDI ノート番号（`0..=127`）を周波数（Hz）へ変換します。

### midi_cents_to_hz

```rust
pub fn midi_cents_to_hz(midi_note: u8, cents: i16) -> Result<f32, SynthError>
```

MIDI ノート番号（`0..=127`）とセント偏差（`-1200..=1200`）から周波数（Hz）へ変換します。

## 関連項目

* [`PulseVoice`](../PulseVoice.md) / [`TriangleVoice`](../TriangleVoice.md) / [`NoiseVoice`](../NoiseVoice.md) / [`SynthError`](./SynthError.md)
