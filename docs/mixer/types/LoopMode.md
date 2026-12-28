[仕様トップ](../../index.md) > [mixer](../index.md) > LoopMode ｜ [この型のコード例一覧へ](../../../examples/mixer/types/LoopMode.md)

# LoopMode

[`PcmClip`](../PcmClip.md) 再生時の反復方式を指定する `LoopMode` 列挙型と、部分ループ区間を検証付きで保持する `LoopRange` 構造体です。

* **再エクスポート：** `dotrs_audio::LoopMode` / `dotrs_audio::LoopRange`（および `dotrs_audio::mixer::*`）
* **定義元：** `crates/dotrs-audio/src/mixer/clip.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

### `LoopMode`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum LoopMode {
    #[default]
    OneShot,
    LoopAll,
    LoopRange(LoopRange),
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`
* **既定値：** `LoopMode::OneShot`

| バリアント | 挙動 |
| :--- | :--- |
| `OneShot` | クリップ末尾まで 1 回だけ再生して停止 |
| `LoopAll` | 先頭フレームから末尾フレームまでをサブサンプル位相を保持したまま反復再生 |
| `LoopRange(LoopRange)` | `[start_frame, end_frame)` の半開区間をシームレスに反復再生（クリップ長を超える場合は安全にクランプ） |

> [!NOTE]
> SPSC コマンドリング（[`MixerCommandQueue`](../MixerCommandQueue.md)）経由で送信する際、`LoopRange` の開始・終了フレーム番号は 32 ビット整数へパックされます。`u32::MAX` を超えるフレーム番号は `u32::MAX` に飽和されます。

### `LoopRange`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct LoopRange { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## `LoopRange` メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, AudioError>` | `start_frame < end_frame` を検証して区間を構築（`const fn`） | [例](../../../examples/mixer/types/LoopMode.md#create) |
| `start_frame` | `usize` | ループ開始フレーム（含む）を返却（`const fn`） | [例](../../../examples/mixer/types/LoopMode.md#start_frame) |
| `end_frame` | `usize` | ループ終了フレーム（含まない）を返却（`const fn`） | [例](../../../examples/mixer/types/LoopMode.md#end_frame) |
| `len_frames` | `usize` | ループ区間のフレーム長を返却（`const fn`） | [例](../../../examples/mixer/types/LoopMode.md#len_frames) |

## メソッド詳細

### create

[コード例を見る](../../../examples/mixer/types/LoopMode.md#create)

```rust
pub const fn create(start_frame: usize, end_frame: usize) -> Result<Self, AudioError>
```

半開区間 `[start_frame, end_frame)` を検証して `LoopRange` を生成します。

* **引数：**
  * `start_frame: usize` — ループ開始フレーム位置（含む）
  * `end_frame: usize` — ループ終了フレーム位置（含まない）
* **戻り値：** 検証済み `LoopRange`
* **エラー条件：** `start_frame >= end_frame` の場合は [`AudioError`](../../core/types/AudioError.md)（`InvalidParameter`）を返します。

### start_frame

[コード例を見る](../../../examples/mixer/types/LoopMode.md#start_frame)

```rust
pub const fn start_frame(self) -> usize
```

ループ開始フレーム（含む）を返します。

### end_frame

[コード例を見る](../../../examples/mixer/types/LoopMode.md#end_frame)

```rust
pub const fn end_frame(self) -> usize
```

ループ終了フレーム（含まない）を返します。

### len_frames

[コード例を見る](../../../examples/mixer/types/LoopMode.md#len_frames)

```rust
pub const fn len_frames(self) -> usize
```

`end_frame.saturating_sub(start_frame)` で算出されるループ長（フレーム数）を返します。

## 関連型・リンク

* [`PcmClip`](../PcmClip.md) — ループ再生対象クリップ
* [`VoicePlayParams`](./VoicePlayParams.md) — `with_loop_mode` による再生時指定
* [`AudioError`](../../core/types/AudioError.md) — `LoopRange::create` のエラー型
