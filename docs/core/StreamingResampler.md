[仕様トップ](../index.md) > [core](./index.md) > StreamingResampler ｜ [この型のコード例一覧へ](../../examples/core/StreamingResampler.md)

# StreamingResampler

安全弁 1 を支える、64-bit Q32.32 固定小数点位相＋事前確保履歴フレームによる線形補間ストリーミングリサンプラ `StreamingResampler` と、1 フレーム単位のチャンネル変換関数 `map_frame_channels` を提供します。補間計算には `dotrs::System::MathF::fma` を使用します。

- **定義元：** `dotrs-audio-core::resampler::{StreamingResampler, map_frame_channels}`
- **再エクスポート：** `dotrs_audio::{StreamingResampler, map_frame_channels}`
- **Feature 条件：** 常時有効（`no_std` + `alloc`）

---

## 型定義・内部構造

```rust
pub struct StreamingResampler { /* 内部フィールド非公開 */ }
```

- **内部フィールド（非公開）：** `src_rate: u32`, `dst_rate: u32`, `channels: usize`, `step_q32: u64`, `phase_q32: u64`, `prev_frame: Vec<f32>`, `curr_frame: Vec<f32>`, `initialized: bool`
- **無確保ストリーミング：** `prev_frame` および `curr_frame` は生成時にチャンネル数分だけ事前確保され、`next_frame` 呼び出し中はヒープ確保を行いません。

---

## 公開メソッド・関連関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, AudioError>` | 既定クォータで構築 | [例](../../examples/core/StreamingResampler.md#create) |
| `create_with_quota` | `Result<Self, AudioError>` | 指定クォータで検証して構築 | [例](../../examples/core/StreamingResampler.md#create_with_quota) |
| `is_passthrough` | `bool` | 等倍パススルーモードか判定（`const fn`） | [例](../../examples/core/StreamingResampler.md#is_passthrough) |
| `reset` | `()` | 位相と履歴フレームを初期化 | [例](../../examples/core/StreamingResampler.md#reset) |
| `next_frame` | `bool` | 入力コールバックから補間出力 1 フレームを生成 | [例](../../examples/core/StreamingResampler.md#next_frame) |

## 自由関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `map_frame_channels` | `()` | 1 フレームのチャンネル変換を決定論的に実行 | [例](../../examples/core/StreamingResampler.md#map_frame_channels) |

---

## メソッド詳細

### create

[コード例を見る](../../examples/core/StreamingResampler.md#create)

```rust
pub fn create(
    src_rate: u32,
    dst_rate: u32,
    channels: u16,
) -> Result<Self, AudioError>
```

既定の `AudioQuota::new()` を用いて `create_with_quota` を呼び出し、リサンプラを構築します。

### create_with_quota

[コード例を見る](../../examples/core/StreamingResampler.md#create_with_quota)

```rust
pub fn create_with_quota(
    src_rate: u32,
    dst_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

`src_rate`・`dst_rate`・`channels` を `quota` で検証し、位相ステップ `step_q32 = ((src_rate as u128) << 32) / (dst_rate as u128)` を算出して `u64` へ変換します。`prev_frame` および `curr_frame` は `f32::from_bits(0)`（`+0.0`）で事前確保されます。

- **エラー：**
  - `src_rate` / `dst_rate` が `0`：`AudioErrorKind::InvalidSampleRate`
  - `channels == 0`：`AudioErrorKind::InvalidChannelCount`
  - いずれかがクォータ上限超過：`AudioErrorKind::QuotaExceeded`
  - シフト・`u64` 変換の桁あふれ：`AudioErrorKind::ArithmeticOverflow`

### is_passthrough

[コード例を見る](../../examples/core/StreamingResampler.md#is_passthrough)

```rust
pub const fn is_passthrough(&self) -> bool
```

`self.src_rate == self.dst_rate` の場合に `true` を返します。

### reset

[コード例を見る](../../examples/core/StreamingResampler.md#reset)

```rust
pub fn reset(&mut self)
```

`phase_q32` を `0`、`initialized` を `false` に戻し、`prev_frame` と `curr_frame` を `f32::from_bits(0)`（`+0.0`）でクリアします。

### next_frame

[コード例を見る](../../examples/core/StreamingResampler.md#next_frame)

```rust
pub fn next_frame<F>(&mut self, out_frame: &mut [f32], mut pull_src_frame: F) -> bool
where
    F: FnMut(&mut [f32]) -> bool
```

`pull_src_frame` から必要に応じて入力フレームを引き込み、出力 1 フレームを `out_frame` へ生成します。

- 等倍時（`is_passthrough() == true`）は補間を行わず `pull_src_frame(out_frame)` の結果をそのまま返します。
- 初回呼び出し時は `prev_frame` を読み込み（枯渇時は `false`）、続いて `curr_frame` を読み込みます。2 フレーム目が枯渇した場合は 1 フレーム目を `curr_frame` へ複製します。
- `phase_q32 >= (1u64 << 32)` の間、`curr_frame` を `prev_frame` へ繰り上げて新しい入力フレームを引き込み、`phase_q32` から `1 << 32` を減算します。途中で入力が枯渇した場合は `false` を返します。
- 小数部 `frac` を算出し、`MathF::fma(frac, s1 - s0, s0)` で各チャンネルを線形補間した後、`phase_q32` へ `step_q32` を飽和加算します。

---

## 自由関数詳細

### map_frame_channels

[コード例を見る](../../examples/core/StreamingResampler.md#map_frame_channels)

```rust
pub fn map_frame_channels(src_frame: &[f32], dst_frame: &mut [f32])
```

1 フレーム分のチャンネル変換を決定論的に実行します。

| `src` チャンネル数 | `dst` チャンネル数 | 変換規則 |
| :--- | :--- | :--- |
| 任意 | `0` | 何もしない |
| `0` | 1 以上 | 全チャンネルを `+0.0` で埋める |
| `N` | `N` | `copy_from_slice` でそのままコピー |
| `1` | `N` | モノラル値を全チャンネルへ複製 |
| `2` | `1` | `0.5 * (L + R)` でダウンミックス |
| `2` | `3` 以上 | 先頭 2ch をコピーし、残りを `+0.0` で埋める |
| `3` 以上 | `1` | 全チャンネルの算術平均 |
| `3` 以上 | `2` | 先頭 2ch を抽出（1ch のみの場合は複製） |
| その他 | その他 | 先頭から一致範囲をコピーし、不足分を `0.0` で埋める |

---

## 関連項目

- [AudioQuota](./AudioQuota.md)
- [DeclickAttenuator](./DeclickAttenuator.md)
- [AudioOutputStream](../output/AudioOutputStream.md)
