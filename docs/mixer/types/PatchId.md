[仕様トップ](../../index.md) > [mixer](../index.md) > PatchId ｜ [この型のコード例一覧へ](../../../examples/mixer/types/PatchId.md)

# PatchId

[`AudioMixer`](../AudioMixer.md) に登録された [`SynthPatch`](../../synth/SynthPatch.md) を参照するための軽量識別子（`u16` ニュータイプ）です。[`AudioMixer::register_patch`](../AudioMixer.md#register_patch) の戻り値として発行されます。

* **再エクスポート：** `dotrs_audio::PatchId` / `dotrs_audio::mixer::PatchId`
* **定義元：** `crates/dotrs-audio/src/mixer/voice_pool.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Hash)]
pub struct PatchId(pub u16);
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Hash`

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 数値識別子から `PatchId` を構築（`const fn`） | [例](../../../examples/mixer/types/PatchId.md#new) |
| `index` | `usize` | 内部テーブルの添字相当の値を返却（`const fn`） | [例](../../../examples/mixer/types/PatchId.md#index) |
| `raw` | `u16` | 生の `u16` 識別子値を返却（`const fn`） | [例](../../../examples/mixer/types/PatchId.md#raw) |

## メソッド詳細

### new

[コード例を見る](../../../examples/mixer/types/PatchId.md#new)

```rust
pub const fn new(id: u16) -> Self
```

数値識別子 `id` から `PatchId` を生成します。

### index

[コード例を見る](../../../examples/mixer/types/PatchId.md#index)

```rust
pub const fn index(self) -> usize
```

内部配列インデックス（`self.0 as usize`）を返します。

### raw

[コード例を見る](../../../examples/mixer/types/PatchId.md#raw)

```rust
pub const fn raw(self) -> u16
```

保持している生の `u16` 値を返します。

## 関連型・リンク

* [`SynthPatch`](../../synth/SynthPatch.md) — 登録対象のシンセパッチ定義
* [`AudioMixer`](../AudioMixer.md) — `register_patch` / `replace_patch` / `patch` / `play_patch`
* [`MixerCommand`](./MixerCommand.md) — `MixerCommand::PlayPatch`
* [`ClipId`](./ClipId.md) — PCM クリップ用の対称識別子
