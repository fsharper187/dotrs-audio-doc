[仕様トップ](../index.md) > [core](./index.md) > DeclickAttenuator ｜ [この型のコード例一覧へ](../../examples/core/DeclickAttenuator.md)

# DeclickAttenuator

安全弁 2 を担う、バッファ枯渇（アンダーラン）時の線形フェードアウト脱クリック減衰器です。直前に出力した通常フレームを記憶し、データ枯渇が発生した際に急峻なゼロ落ちによるクリックノイズを防ぎます。

- **定義元：** `dotrs-audio-core::safety::DeclickAttenuator`
- **再エクスポート：** `dotrs_audio::DeclickAttenuator`
- **Feature 条件：** 常時有効（`no_std` + `alloc`）

> [!NOTE]
> 同じ `safety.rs` モジュール内に定義される録音向け `CaptureOverrunDeclicker` は録音ドメイン管理外のため本ページには含めません。

---

## 型定義・内部構造

```rust
pub struct DeclickAttenuator { /* 内部フィールド非公開 */ }
```

- **内部フィールド（非公開）：** `channels: usize`, `decay_frames: usize`, `last_frame: Vec<f32>`, `decay_start_frame: Vec<f32>`, `decay_step: usize`, `decaying: bool`, `underrun_frames: u64`
- **無確保運用：** `last_frame` および `decay_start_frame` は `new` または `reconfigure` 時に事前確保され、`observe_active_frame` / `fill_underrun_frame` 中はヒープ確保を行いません。

---

## 公開メソッド・関連関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | チャンネル数と減衰フレーム数を指定して構築 | [例](../../examples/core/DeclickAttenuator.md#new) |
| `underrun_frames` | `u64` | 累計アンダーランフレーム数を取得（`const fn`） | [例](../../examples/core/DeclickAttenuator.md#underrun_frames) |
| `observe_active_frame` | `()` | 通常出力フレームを記録し減衰状態を解除 | [例](../../examples/core/DeclickAttenuator.md#observe_active_frame) |
| `fill_underrun_frame` | `()` | 枯渇時 1 フレームの線形フェードアウト波形を生成 | [例](../../examples/core/DeclickAttenuator.md#fill_underrun_frame) |
| `reset` | `()` | 保持フレーム・減衰状態をリセット（累計数は維持） | [例](../../examples/core/DeclickAttenuator.md#reset) |
| `reconfigure` | `()` | 累計数を維持したままチャンネル数・減衰長を再設定 | [例](../../examples/core/DeclickAttenuator.md#reconfigure) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/core/DeclickAttenuator.md#new)

```rust
pub fn new(channels: usize, decay_frames: usize) -> Self
```

チャンネル数分の `last_frame` と `decay_start_frame` を `f32::from_bits(0)`（`+0.0`）で事前確保し、累計アンダーラン数を `0` として構築します。

### underrun_frames

[コード例を見る](../../examples/core/DeclickAttenuator.md#underrun_frames)

```rust
pub const fn underrun_frames(&self) -> u64
```

`fill_underrun_frame` が呼ばれた累計アンダーラン（枯渇）フレーム数を返します。

### observe_active_frame

[コード例を見る](../../examples/core/DeclickAttenuator.md#observe_active_frame)

```rust
pub fn observe_active_frame(&mut self, frame: &[f32])
```

通常出力されたフレームの各サンプルへ [`sanitize_sample_f32`](./SampleSanitizer.md#sanitize_sample_f32) を適用して `last_frame` に記録し、`decaying = false`・`decay_step = 0` に解除します。

### fill_underrun_frame

[コード例を見る](../../examples/core/DeclickAttenuator.md#fill_underrun_frame)

```rust
pub fn fill_underrun_frame(&mut self, out_frame: &mut [f32])
```

累計 `underrun_frames` を飽和加算したうえで、枯渇時の出力 1 フレームを `out_frame` へ書き込みます。

- `channels == 0` または `decay_frames == 0` の場合は `out_frame` と `last_frame` を `+0.0` で埋めます。
- 減衰開始フレームでは現在の `last_frame` を `decay_start_frame` へコピーし、`decay_frames` フレームにわたってゲイン `(decay_frames - 1 - decay_step) / decay_frames` を掛けて線形減衰します。各出力値は `sanitize_sample_f32` を通して `last_frame` にも記録されます。
- 減衰完了後（`decay_step >= decay_frames`）は `+0.0` の無音を出力します。

### reset

[コード例を見る](../../examples/core/DeclickAttenuator.md#reset)

```rust
pub fn reset(&mut self)
```

`last_frame`・`decay_start_frame` を `+0.0` にクリアし、`decay_step = 0`・`decaying = false` へ戻します。累計 `underrun_frames` は維持されます。

### reconfigure

[コード例を見る](../../examples/core/DeclickAttenuator.md#reconfigure)

```rust
pub fn reconfigure(&mut self, channels: usize, decay_frames: usize)
```

累計 `underrun_frames` を維持したまま、新しい `channels` と `decay_frames` で内部バッファを再確保し、`+0.0` 初期化・減衰状態解除を行います。

---

## 関連項目

- [SampleSanitizer](./SampleSanitizer.md)
- [StreamingResampler](./StreamingResampler.md)
- [AudioOutputStream](../output/AudioOutputStream.md)
