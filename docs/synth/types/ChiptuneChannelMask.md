[仕様トップ](../../index.md) > [synth](../index.md) > ChiptuneChannelMask ｜ [この型のコード例一覧へ](../../../examples/synth/types/ChiptuneChannelMask.md)

# ChiptuneChannelMask

[`ChiptuneSynth`](../ChiptuneSynth.md) のダッキング制御などに使用する 5 チャンネル用ビットマスクです。

* **再公開パス：** `dotrs_audio::ChiptuneChannelMask` / `dotrs_audio::synth::ChiptuneChannelMask` / `dotrs_audio_synth::ChiptuneChannelMask`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

## 定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub struct ChiptuneChannelMask(u8);
```

* **実装トレイト：** `core::ops::BitOr`, `core::ops::BitOrAssign`

## 関連定数（全 7 個）

| 定数名 | 値 | 対象チャンネル |
| :--- | :--- | :--- |
| `NONE` | `Self(0)` | なし（空マスク） |
| `PULSE1` | `Self(1 << 0)` | `SynthChannel::Pulse1` |
| `PULSE2` | `Self(1 << 1)` | `SynthChannel::Pulse2` |
| `TRIANGLE` | `Self(1 << 2)` | `SynthChannel::Triangle` |
| `NOISE` | `Self(1 << 3)` | `SynthChannel::Noise` |
| `DPCM` | `Self(1 << 4)` | `SynthChannel::Dpcm` |
| `ALL` | `Self(0x1F)` | 全 5 チャンネル |

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 下位 5 ビット（`bits & 0x1F`）で生成 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#new) |
| `bits` | `u8` | ビット表現を取得 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#bits) |
| `is_empty` | `bool` | マスクが空か判定 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#is_empty) |
| `contains` | `bool` | 指定マスクを全て含むか判定 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#contains) |
| `union` | `Self` | 論理和を返却 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#union) |
| `without` | `Self` | 指定ビットを除いた差集合を返却 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#without) |
| `from_channel` | `Self` | `SynthChannel` から単一ビットマスクを生成 | [例](../../../examples/synth/types/ChiptuneChannelMask.md#from_channel) |

## メソッド詳細

### new

```rust
pub const fn new(bits: u8) -> Self
```

下位 5 ビット（`bits & 0x1F`）をマスクして構築します。

### bits

```rust
pub const fn bits(self) -> u8
```

内部のビット値（`u8`）を返します。

### is_empty

```rust
pub const fn is_empty(self) -> bool
```

マスクが `NONE` であれば `true` を返します。

### contains

```rust
pub const fn contains(self, other: Self) -> bool
```

`other` の全ビットが含まれていれば `true` を返します。

### union

```rust
pub const fn union(self, other: Self) -> Self
```

`self` と `other` の和集合（ビット論理和）を返します。

### without

```rust
pub const fn without(self, other: Self) -> Self
```

`self` から `other` のビットを除外したマスクを返します。

### from_channel

```rust
pub const fn from_channel(channel: SynthChannel) -> Self
```

[`SynthChannel`](./MixModeAndChannel.md) に対応する単一チャンネルマスクを返します。

## 関連項目

* [`ChiptuneSynth`](../ChiptuneSynth.md) / [`SynthChannel`](./MixModeAndChannel.md) / [`ChiptuneSequencer`](../../sequencer/ChiptuneSequencer.md)
