[仕様トップ](../../index.md) > [mixer](../index.md) > VoiceHandle ｜ [この型のコード例一覧へ](../../../examples/mixer/types/VoiceHandle.md)

# VoiceHandle

発音中ボイスのスロット番号・ボイス種別（シンセ／PCM クリップ）・非ゼロ世代番号を組み合わせたハンドルです。ボイス停止後やボイススチール後に同じスロットが別音声へ再利用されても、古いハンドルによる誤停止・誤変調を防止します。

* **再エクスポート：** `dotrs_audio::VoiceHandle` / `dotrs_audio::mixer::VoiceHandle`
* **定義元：** `crates/dotrs-audio/src/mixer/voice_pool.rs`
* **必要な Cargo Feature：** なし（常時有効）
* **ライセンス：** `MITNC-1.0 OR Commercial`

## 定義とトレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Hash)]
pub struct VoiceHandle { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Hash`
* **発行元：** [`AudioMixer::play_patch`](../AudioMixer.md#play_patch)、[`play_patch_direct`](../AudioMixer.md#play_patch_direct)、[`play_archetype_sfx`](../AudioMixer.md#play_archetype_sfx)、[`play_clip`](../AudioMixer.md#play_clip)

> [!NOTE]
> 世代番号は発音のたびにインクリメントされ、`u32::MAX` からラップする際は `0` をスキップして `1` に戻ります。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `slot` | `u16` | ボイスプール内のスロット番号を返却（`const fn`） | [例](../../../examples/mixer/types/VoiceHandle.md#slot) |
| `generation` | `u32` | 非ゼロのスロット世代番号を返却（`const fn`） | [例](../../../examples/mixer/types/VoiceHandle.md#generation) |
| `is_synth` | `bool` | シンセボイスプール上のハンドルか判定（`const fn`） | [例](../../../examples/mixer/types/VoiceHandle.md#is_synth) |
| `is_clip` | `bool` | PCM クリップボイスプール上のハンドルか判定（`const fn`） | [例](../../../examples/mixer/types/VoiceHandle.md#is_clip) |

## メソッド詳細

### slot

[コード例を見る](../../../examples/mixer/types/VoiceHandle.md#slot)

```rust
pub const fn slot(self) -> u16
```

割り当てられたボイスプールのスロット番号を返します。

### generation

[コード例を見る](../../../examples/mixer/types/VoiceHandle.md#generation)

```rust
pub const fn generation(self) -> u32
```

発音時に採番された非ゼロの世代番号を返します。

### is_synth

[コード例を見る](../../../examples/mixer/types/VoiceHandle.md#is_synth)

```rust
pub const fn is_synth(self) -> bool
```

シンセボイスハンドルであれば `true` を返します。

### is_clip

[コード例を見る](../../../examples/mixer/types/VoiceHandle.md#is_clip)

```rust
pub const fn is_clip(self) -> bool
```

PCM クリップボイスハンドルであれば `true` を返します。

## 関連型・リンク

* [`AudioMixer`](../AudioMixer.md) — `is_voice_active` / `stop_voice` / `set_voice_gain` / `set_voice_pan` / `set_voice_pitch`
* [`MixerCommandSender`](../MixerCommandQueue.md) — コマンドリング経由での個別ボイス制御
* [`VoiceStealPolicy`](./VoiceStealPolicy.md) — スロット再利用時のスチール規則
