[仕様トップ](../index.md) > [capture](./index.md) > CaptureResampler ｜ [この型のコード例一覧へ](../../examples/capture/CaptureResampler.md)

# `CaptureResampler`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/capture_resampler.rs`
> - **公開経路**: `dotrs_audio::CaptureResampler` / `dotrs_audio_core::CaptureResampler`
> - **Feature 条件**: なし（既定 Feature 非依存、`default-features = false` で常時利用可能）
> - **対となる再生側型**: [`StreamingResampler`](../core/StreamingResampler.md)（Pull 型）

## 概要

録音コールバックの Push 型処理向けに設計された Q32.32 固定小数点線形補間リサンプラです。

- 補間演算には `dotrs::System::MathF::fma` を使用し、決定論的かつプラットフォーム間の数値差異を抑えた出力を得られます。
- 内部ワークバッファ（直前フレーム・出力フレーム）は構築時に事前確保されるため、`push_frame` 呼び出し中のヒープ確保は発生しません。
- `src_rate == dst_rate` の場合は等倍パススルーモードとなり、補間計算を行わずに入力フレームをそのまま `on_dst_frame` へ 1 回引き渡します。

## 定義 / トレイト実装

```rust
pub struct CaptureResampler { /* 内部フィールド非公開 */ }
```

全フィールドは非公開です。

## 公開メソッド一覧

### create

```rust
pub fn create(src_rate: u32, dst_rate: u32, channels: u16) -> Result<Self, AudioError>
```

- **用途**: 既定クォータ（`AudioQuota::new()`）で Push 型リサンプラを構築します。
- **引数 / 戻り値**: `src_rate: u32`（入力 Hz）、`dst_rate: u32`（出力 Hz）、`channels: u16`。
- **エラー / 状態遷移**: レート・チャンネル数がクォータに違反する場合やステップ幅算出で桁あふれした場合は `AudioError` を返します。
- **コード例**: [コード例へ](../../examples/capture/CaptureResampler.md#create)

### create_with_quota

```rust
pub fn create_with_quota(
    src_rate: u32,
    dst_rate: u32,
    channels: u16,
    quota: &AudioQuota,
) -> Result<Self, AudioError>
```

- **用途**: 指定クォータで `src_rate`・`dst_rate`・`channels` を検証して Push 型リサンプラを構築します。
- **引数 / 戻り値**: `src_rate: u32`、`dst_rate: u32`、`channels: u16`、`quota: &AudioQuota`。
- **エラー / 状態遷移**: Q32.32 ステップ幅算出（`(src_rate << 32) / dst_rate`）が `u64` に収まらない場合は `AudioErrorKind::ArithmeticOverflow` を返します。
- **コード例**: [コード例へ](../../examples/capture/CaptureResampler.md#create_with_quota)

### is_passthrough

```rust
pub const fn is_passthrough(&self) -> bool
```

- **用途**: `src_rate == dst_rate` の等倍パススルーモードかどうかを返します。
- **引数 / 戻り値**: パススルー時は `true`、リサンプリング時は `false`。
- **エラー / 状態遷移**: なし。
- **コード例**: [コード例へ](../../examples/capture/CaptureResampler.md#is_passthrough)

### reset

```rust
pub fn reset(&mut self)
```

- **用途**: 内部位相（`phase_q32`）・前フレーム保持フラグ・ワークバッファをゼロ初期化します。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: 次回 `push_frame` は先頭フレームとして処理されます。
- **コード例**: [コード例へ](../../examples/capture/CaptureResampler.md#reset)

### push_frame

```rust
pub fn push_frame<F>(&mut self, src_frame: &[f32], mut on_dst_frame: F)
where
    F: FnMut(&mut [f32])
```

- **用途**: 入力 1 フレームを取り込み、生成された出力フレームごとに `on_dst_frame` クロージャを呼び出します。
- **引数 / 戻り値**: `src_frame: &[f32]`（長さ `channels` 以上）、`on_dst_frame: F`（出力フレームを受け取る可変クロージャ）。戻り値なし。
- **エラー / 状態遷移**: `channels == 0` または `src_frame.len() < channels` の場合は何もせず早期リターンします。等倍モード以外では、アップサンプリング時に 1 入力フレームから複数回のコールバック、ダウンサンプリング時に 0 回または 1 回のコールバックが発生します。
- **コード例**: [コード例へ](../../examples/capture/CaptureResampler.md#push_frame)

## 関連項目

- [`AudioCaptureStream`](./AudioCaptureStream.md)
- [`StreamingResampler`](../core/StreamingResampler.md)
- [`AudioQuota`](../core/AudioQuota.md)
- [`AudioError`](../core/types/AudioError.md)
- [`VirtualDeviceBus`](../device/VirtualDeviceBus.md)
