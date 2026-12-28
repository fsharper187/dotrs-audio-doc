[仕様トップ](../index.md) > [core](./index.md) > PcmRingBuffer ｜ [この型のコード例一覧へ](../../examples/core/PcmRingBuffer.md)

# PcmRingBuffer

Safe Lock-Free SPSC（Single-Producer Single-Consumer）方式の PCM リングバッファです。`#![forbid(unsafe_code)]` の下で、アトミック操作と `Acquire` / `Release` メモリオーダリングのみでプロデューサとコンシューマ間の波形受け渡しを行います。

- **定義元：** `dotrs-audio-core::ring::PcmRingBuffer`
- **再エクスポート：** `dotrs_audio::PcmRingBuffer`
- **Feature 条件：** 常時有効（`no_std` + `alloc`）
- **スレッド安全性：** 内部はアトミック型と `Box<[AtomicU64]>` / `Box<[AtomicU32]>` のみで構成されるため自動的に `Send` + `Sync` です。ただしロックフリー保証の前提は単一プロデューサ・単一コンシューマ（SPSC）です。

---

## 型定義・内部構造

```rust
pub struct PcmRingBuffer { /* 内部フィールド非公開 */ }
```

- **内部フィールド（非公開）：** `channels: u16`, `capacity_frames: usize`, `mask: usize`, `storage: RingStorage`, `write_pos: AtomicUsize`, `read_pos: AtomicUsize`
- **格納最適化：** 2 チャンネル時は 1 フレーム（左右 `f32` 各 32 ビット）を単一の `AtomicU64` にパック保持し、左右サンプルのアトミックな読み書きを実現します。それ以外のチャンネル数では `AtomicU32` のフラット配列として保持します。
- **容量丸め：** `min_frames` を `checked_next_power_of_two` で 2 の冪乗へ切り上げた値を実容量 `capacity_frames` として確保し、`mask = capacity_frames - 1` によるビットマスクでインデックスを折り返します。

> [!NOTE]
> `write_frames_f32` は入力サンプルをそのまま格納するため、`NaN` / `±Inf` / 過大振幅を含む可能性がある場合は呼び出し前に [`sanitize_samples_f32`](./SampleSanitizer.md#sanitize_samples_f32) を適用してください。なお、内部ヘルパ `write_frames_f32_sanitized` は `pub(crate)` のため公開 API には含まれません。

---

## 公開メソッド・関連関数一覧

| 名前 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `Result<Self, AudioError>` | 既定クォータで構築 | [例](../../examples/core/PcmRingBuffer.md#create) |
| `create_with_quota` | `Result<Self, AudioError>` | 指定クォータで検証・2 の冪乗切り上げして構築 | [例](../../examples/core/PcmRingBuffer.md#create_with_quota) |
| `channels` | `u16` | チャンネル数を取得（`const fn`） | [例](../../examples/core/PcmRingBuffer.md#channels) |
| `capacity_frames` | `usize` | 実容量フレーム数（2 の冪乗）を取得（`const fn`） | [例](../../examples/core/PcmRingBuffer.md#capacity_frames) |
| `available_read_frames` | `usize` | 読み出し可能フレーム数を取得 | [例](../../examples/core/PcmRingBuffer.md#available_read_frames) |
| `available_write_frames` | `usize` | 書き込み可能空きフレーム数を取得 | [例](../../examples/core/PcmRingBuffer.md#available_write_frames) |
| `fill_ratio` | `f32` | 現在の充填率（`0.0`〜`1.0`）を取得 | [例](../../examples/core/PcmRingBuffer.md#fill_ratio) |
| `write_frames_f32` | `usize` | インターリーブ `f32` フレームをロックフリー書込 | [例](../../examples/core/PcmRingBuffer.md#write_frames_f32) |
| `write_frames_i16` | `usize` | インターリーブ `i16` を `f32` 変換しつつ書込 | [例](../../examples/core/PcmRingBuffer.md#write_frames_i16) |
| `read_frames_f32` | `usize` | インターリーブ `f32` フレームをロックフリー読出 | [例](../../examples/core/PcmRingBuffer.md#read_frames_f32) |
| `read_frames_i16` | `usize` | `i16` へ決定論変換しつつロックフリー読出 | [例](../../examples/core/PcmRingBuffer.md#read_frames_i16) |
| `clear` | `()` | `write_pos` を `read_pos` へ書き戻しバッファを空化 | [例](../../examples/core/PcmRingBuffer.md#clear) |

---

## メソッド詳細

### create

[コード例を見る](../../examples/core/PcmRingBuffer.md#create)

```rust
pub fn create(channels: u16, min_frames: usize) -> Result<Self, AudioError>
```

既定の `AudioQuota::new()` を用いて `create_with_quota` を呼び出し、リングバッファを構築します。

### create_with_quota

[コード例を見る](../../examples/core/PcmRingBuffer.md#create_with_quota)

```rust
pub fn create_with_quota(
    channels: u16,
    min_frames: usize,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

1. `quota.validate_channels(channels)` と `quota.validate_ring_frames(min_frames)` を検証します。
2. `min_frames.checked_next_power_of_two()` で 2 の冪乗へ切り上げた実容量 `capacity_frames` を算出し、再度 `quota.validate_ring_frames(capacity_frames)` で上限を確認します。
3. 2 チャンネル時は `AtomicU64` 配列（長さ `capacity_frames`）、それ以外は `AtomicU32` 配列（長さ `capacity_frames * channels`）を確保します。

- **エラー：**
  - `channels == 0`：`AudioErrorKind::InvalidChannelCount`
  - `min_frames == 0`：`AudioErrorKind::InvalidBufferFrames`
  - 切り上げ・スロット数乗算の桁あふれ：`AudioErrorKind::ArithmeticOverflow`
  - チャンネル数・最小フレーム数・切り上げ後容量が上限超過：`AudioErrorKind::QuotaExceeded`

### channels

[コード例を見る](../../examples/core/PcmRingBuffer.md#channels)

```rust
pub const fn channels(&self) -> u16
```

バッファに設定されているチャンネル数を返します。

### capacity_frames

[コード例を見る](../../examples/core/PcmRingBuffer.md#capacity_frames)

```rust
pub const fn capacity_frames(&self) -> usize
```

2 の冪乗へ切り上げられた実容量フレーム数を返します。

### available_read_frames

[コード例を見る](../../examples/core/PcmRingBuffer.md#available_read_frames)

```rust
pub fn available_read_frames(&self) -> usize
```

`write_pos` と `read_pos` を `Ordering::Acquire` で読み込み、`write.wrapping_sub(read).min(self.capacity_frames)` を返します。

### available_write_frames

[コード例を見る](../../examples/core/PcmRingBuffer.md#available_write_frames)

```rust
pub fn available_write_frames(&self) -> usize
```

`self.capacity_frames.saturating_sub(self.available_read_frames())` を返します。

### fill_ratio

[コード例を見る](../../examples/core/PcmRingBuffer.md#fill_ratio)

```rust
pub fn fill_ratio(&self) -> f32
```

現在の充填率を `0.0` 以上 `1.0` 以下の `f32` で返します。`self.capacity_frames == 0` の場合は `0.0` を返します。

### write_frames_f32

[コード例を見る](../../examples/core/PcmRingBuffer.md#write_frames_f32)

```rust
pub fn write_frames_f32(&self, interleaved: &[f32]) -> usize
```

インターリーブ形式の `f32` スライスから、空き容量と完全フレーム数（`interleaved.len() / channels`）の小さい方だけロックフリー書き込みを行い、実際に書き込んだフレーム数を返します。

- チャンネル数の倍数に満たない末尾の端数サンプルは無視されます。
- 書き込み完了後、`write_pos` を `Ordering::Release` で更新してコンシューマ側へ公開します。
- 入力サンプルのサニタイズは行いません。

### write_frames_i16

[コード例を見る](../../examples/core/PcmRingBuffer.md#write_frames_i16)

```rust
pub fn write_frames_i16(&self, interleaved: &[i16]) -> usize
```

インターリーブ形式の `i16` スライスを各サンプル [`sample_i16_to_f32`](./PcmFormat.md#sample_i16_to_f32) で変換しながらロックフリー書き込みを行い、実際に書き込んだフレーム数を返します。端数サンプルは無視されます。

### read_frames_f32

[コード例を見る](../../examples/core/PcmRingBuffer.md#read_frames_f32)

```rust
pub fn read_frames_f32(&self, out_interleaved: &mut [f32]) -> usize
```

インターリーブ形式の `f32` 出力バッファへ、読み出し可能フレーム数と要求フレーム数（`out_interleaved.len() / channels`）の小さい方だけロックフリー読み出しを行い、実際に読み出したフレーム数を返します。

- 完了後、`read_pos` を `Ordering::Release` で更新して空き領域をプロデューサ側へ返却します。

### read_frames_i16

[コード例を見る](../../examples/core/PcmRingBuffer.md#read_frames_i16)

```rust
pub fn read_frames_i16(&self, out_interleaved: &mut [i16]) -> usize
```

読み出した各 `f32` サンプルへ [`sample_f32_to_i16`](./PcmFormat.md#sample_f32_to_i16)（安全弁 3＋決定論丸め量子化）を適用して `out_interleaved` へ書き込み、実際に読み出したフレーム数を返します。

### clear

[コード例を見る](../../examples/core/PcmRingBuffer.md#clear)

```rust
pub fn clear(&self)
```

現在の `write_pos` を `Ordering::Acquire` で読み込み、`read_pos` へ `Ordering::Release` で書き戻すことでバッファを空にします。

---

## 関連項目

- [AudioQuota](./AudioQuota.md)
- [PcmFormat](./PcmFormat.md)
- [SampleSanitizer](./SampleSanitizer.md)
- [AudioOutputStream](../output/AudioOutputStream.md)
