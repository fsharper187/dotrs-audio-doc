[仕様トップ](../../index.md) > [mixer](../index.md) > ClipId ｜ [この型のコード例一覧へ](../../../examples/mixer/types/ClipId.md)

# ClipId

[`AudioMixer`](../AudioMixer.md) に登録された [`PcmClip`](../PcmClip.md) を参照するための軽量識別子（`u16` ニュータイプ）です。[`AudioMixer::register_clip`](../AudioMixer.md#register_clip) の戻り値として発行されます。

* **再エクスポート：** `dotrs_audio::ClipId` / `dotrs_audio::mixer::ClipId`
* **定義元：** `crates/dotrs-audio/src/mixer/clip.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Hash)]
pub struct ClipId(pub u16);
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Hash`

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 数値識別子から `ClipId` を構築（`const fn`） | [例](../../../examples/mixer/types/ClipId.md#new) |
| `index` | `usize` | 内部テーブルの添字相当の値を返却（`const fn`） | [例](../../../examples/mixer/types/ClipId.md#index) |
| `raw` | `u16` | 生の `u16` 識別子値を返却（`const fn`） | [例](../../../examples/mixer/types/ClipId.md#raw) |

## メソッド詳細

### new

[コード例を見る](../../../examples/mixer/types/ClipId.md#new)

```rust
pub const fn new(id: u16) -> Self
```

数値識別子 `id` から `ClipId` を生成します。

### index

[コード例を見る](../../../examples/mixer/types/ClipId.md#index)

```rust
pub const fn index(self) -> usize
```

内部配列インデックス（`self.0 as usize`）を返します。

### raw

[コード例を見る](../../../examples/mixer/types/ClipId.md#raw)

```rust
pub const fn raw(self) -> u16
```

保持している生の `u16` 値を返します。

## 関連型・リンク

* [`PcmClip`](../PcmClip.md) — 登録対象の PCM クリップデータ
* [`AudioMixer`](../AudioMixer.md) — `register_clip` / `replace_clip` / `clip` / `play_clip`
* [`MixerCommand`](./MixerCommand.md) — `MixerCommand::PlayClip`
* [`PatchId`](./PatchId.md) — シンセパッチ用の対称識別子
