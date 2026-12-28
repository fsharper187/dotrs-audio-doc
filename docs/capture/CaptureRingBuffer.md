[仕様トップ](../index.md) > [capture](./index.md) > CaptureRingBuffer ｜ [この型のコード例一覧へ](../../examples/capture/CaptureRingBuffer.md)

# `CaptureRingBuffer`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_ring.rs`
> - **公開経路**: `dotrs_audio::CaptureRingBuffer` / `dotrs_audio_core::CaptureRingBuffer`
> - **Feature 条件**: なし（既定 Feature 非依存、`default-features = false` で常時利用可能）
> - **基盤型**: [`PcmRingBuffer`](../core/PcmRingBuffer.md)（安全弁 3 のサニタイズ書き込みとアトミック統計計測を統合）

## 概要

録音用のオーバーラン計測付き Safe Lock-Free SPSC（Single-Producer / Single-Consumer）リングバッファです。容量は要求フレーム数 `min_frames` を 2 の冪乗に切り上げた値となり、満杯時に書き込めなかった超過フレーム数を `overrun_frames` アトミックカウンタへ計上します。

- `push_frames_f32` は内部で `PcmRingBuffer::write_frames_f32_sanitized` を呼び出し、`NaN` / `±Inf` 無音化・`[-1.0, 1.0]` クランプ・`-0.0 -> +0.0` 正規化済みのフレームのみを格納します。
- `push_frames_i16` は `i16` から `f32` へ決定論変換して書き込み、同様に超過分を `overrun_frames` へ計上します。
- `total_written_frames`・`total_read_frames`・`overrun_frames` の更新は `Ordering::Release`、読み取りは `Ordering::Acquire` で同期されます。

## 定義 / トレイト実装

```rust
pub struct CaptureRingBuffer { /* 内部フィールド非公開 */ }
```

全フィールドは非公開です（内部に `PcmRingBuffer` と 3 基の `AtomicU64` カウンタを保持）。

## 公開メソッド一覧

### create

```rust
pub fn create(channels: u16, min_frames: usize) -> Result<Self, AudioError>
```

- **用途**: 既定クォータ（`AudioQuota::new()`）で録音リングバッファを構築します。
- **引数 / 戻り値**: `channels: u16`、`min_frames: usize`。構築した `CaptureRingBuffer` を返します。
- **エラー / 状態遷移**: チャンネル数やバッファ容量が既定クォータに違反する場合は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#create)

### create_with_quota

```rust
pub fn create_with_quota(
    channels: u16,
    min_frames: usize,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

- **用途**: 指定クォータで録音リングバッファを構築します（実容量は 2 の冪乗へ切り上げ）。
- **引数 / 戻り値**: `channels: u16`、`min_frames: usize`、`quota: &AudioQuota`。
- **エラー / 状態遷移**: クォータ上限超過・不正チャンネル数・桁あふれ時は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#create_with_quota)

### channels

```rust
pub const fn channels(&self) -> u16
```

- **用途**: チャンネル数を返します。
- **引数 / 戻り値**: `u16`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#channels)

### capacity_frames

```rust
pub const fn capacity_frames(&self) -> usize
```

- **用途**: 実際の容量フレーム数（2 の冪乗）を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#capacity_frames)

### available_read_frames

```rust
pub fn available_read_frames(&self) -> usize
```

- **用途**: 現在読み出し可能なフレーム数を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#available_read_frames)

### available_write_frames

```rust
pub fn available_write_frames(&self) -> usize
```

- **用途**: 現在書き込み可能な空きフレーム数を返します。
- **引数 / 戻り値**: `usize`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#available_write_frames)

### fill_ratio

```rust
pub fn fill_ratio(&self) -> f32
```

- **用途**: 現在のバッファ充填率を返します。
- **引数 / 戻り値**: `0.0..=1.0` の `f32`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#fill_ratio)

### total_written_frames

```rust
pub fn total_written_frames(&self) -> u64
```

- **用途**: 累計書き込みフレーム数を `Ordering::Acquire` で返します。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#total_written_frames)

### total_read_frames

```rust
pub fn total_read_frames(&self) -> u64
```

- **用途**: 累計読み出しフレーム数を `Ordering::Acquire` で返します。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#total_read_frames)

### overrun_frames

```rust
pub fn overrun_frames(&self) -> u64
```

- **用途**: 累計オーバーラン破棄フレーム数を `Ordering::Acquire` で返します。
- **引数 / 戻り値**: `u64`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#overrun_frames)

### record_overrun_frames

```rust
pub fn record_overrun_frames(&self, dropped_frames: u64)
```

- **用途**: 外部パイプラインで破棄されたオーバーランフレーム数を加算記録します。
- **引数 / 戻り値**: `dropped_frames: u64`（`0` の場合は何もしません）。戻り値なし。
- **エラー / 状態遷移**: `dropped_frames > 0` のとき `overrun_frames` に `Ordering::Release` で加算します。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#record_overrun_frames)

### push_frames_f32

```rust
pub fn push_frames_f32(&self, interleaved: &[f32]) -> usize
```

- **用途**: インターリーブ `f32` フレームをサニタイズして書き込み、書き込めたフレーム数を返します。
- **引数 / 戻り値**: `interleaved: &[f32]`（端数サンプルはフレーム単位に切り捨て）。実際に書き込めたフレーム数を返します。
- **エラー / 状態遷移**: `channels == 0` なら `0` を返します。超過フレーム数は `overrun_frames` に自動計上されます。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#push_frames_f32)

### push_frames_i16

```rust
pub fn push_frames_i16(&self, interleaved: &[i16]) -> usize
```

- **用途**: インターリーブ `i16` フレームを `f32` へ変換して書き込み、書き込めたフレーム数を返します。
- **引数 / 戻り値**: `interleaved: &[i16]`。実際に書き込めたフレーム数を返します。
- **エラー / 状態遷移**: `channels == 0` なら `0` を返します。超過フレーム数は `overrun_frames` に自動計上されます。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#push_frames_i16)

### read_frames_f32

```rust
pub fn read_frames_f32(&self, out_interleaved: &mut [f32]) -> usize
```

- **用途**: インターリーブ `f32` フレームをロックフリーで読み出し、読めたフレーム数を返します。
- **引数 / 戻り値**: `out_interleaved: &mut [f32]`。読み出しに成功したフレーム数を返します。
- **エラー / 状態遷移**: 読めたフレーム数を `total_read_frames` に加算します。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#read_frames_f32)

### read_frames_i16

```rust
pub fn read_frames_i16(&self, out_interleaved: &mut [i16]) -> usize
```

- **用途**: インターリーブ `i16` フレームを決定論変換してロックフリーで読み出します。
- **引数 / 戻り値**: `out_interleaved: &mut [i16]`。読み出しに成功したフレーム数を返します。
- **エラー / 状態遷移**: 読めたフレーム数を `total_read_frames` に加算します。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#read_frames_i16)

### clear

```rust
pub fn clear(&self)
```

- **用途**: 読み出し位置を進めてバッファ内の未読データを空にします。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: `available_read_frames()` は `0` になります。
- **コード例**: [コード例へ](../../examples/capture/CaptureRingBuffer.md#clear)

## 関連項目

- [`AudioCaptureStream`](./AudioCaptureStream.md)
- [`CaptureOverrunDeclicker`](./types/CaptureOverrunDeclicker.md)
- [`PcmRingBuffer`](../core/PcmRingBuffer.md)
- [`SampleSanitizer`](../core/SampleSanitizer.md)
- [`AudioQuota`](../core/AudioQuota.md)
- [`AudioError`](../core/types/AudioError.md)
