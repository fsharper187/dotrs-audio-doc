[仕様トップ](../../index.md) > [capture](../index.md) > CaptureOverrunDeclicker ｜ [この型のコード例一覧へ](../../../examples/capture/types/CaptureOverrunDeclicker.md)

# `CaptureOverrunDeclicker`

> [!NOTE]
> - **定義元**: `dotrs-audio-core/src/safety.rs`
> - **公開経路**: `dotrs_audio::CaptureOverrunDeclicker` / `dotrs_audio_core::CaptureOverrunDeclicker`
> - **Feature 条件**: なし（既定 Feature 非依存）
> - **対となる再生側型**: [`DeclickAttenuator`](../../core/DeclickAttenuator.md)（アンダーラン減衰器）

## 概要

録音安全弁 2 を担うオーバーラン復帰脱クリック器です。オーバーランによるフレーム破棄が発生した直後の復帰境界で、直前に書き込んだフレーム値（`anchor_frame`）から新フレーム値へ `declick_frames` フレームかけて線形クロスフェード（`dotrs::System::MathF::fma`）を適用し、不連続なクリック雑音を抑制します。

処理対象の全サンプルには同時に安全弁 3（[`sanitize_sample_f32` / `sanitize_samples_f32`](../../core/SampleSanitizer.md)）が適用されます。

## 定義 / トレイト実装

```rust
pub struct CaptureOverrunDeclicker { /* 内部フィールド非公開 */ }
```

全フィールドは非公開です。フレーム保持領域は `new` 時に事前確保され、フレーム処理中のヒープ確保は発生しません。

## 公開メソッド一覧

### new

```rust
pub fn new(channels: usize, declick_frames: usize) -> Self
```

- **用途**: 事前確保したフレーム保持領域でオーバーラン復帰脱クリック器を構築します。
- **引数 / 戻り値**: `channels: usize`、`declick_frames: usize`（`0` の場合はクロスフェード無効でサニタイズのみ適用）。
- **エラー / 状態遷移**: なし（非失敗構築）。
- **コード例**: [コード例へ](../../../examples/capture/types/CaptureOverrunDeclicker.md#new)

### notify_overrun

```rust
pub fn notify_overrun(&mut self)
```

- **用途**: オーバーランによるフレーム破棄発生を記録します。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: 既に 1 フレーム以上書き込み済みである場合に保留フラグを立て、次の `process_writable_frame` 呼び出し時にクロスフェードを開始します（未書き込み状態では何もしません）。
- **コード例**: [コード例へ](../../../examples/capture/types/CaptureOverrunDeclicker.md#notify_overrun)

### process_writable_frame

```rust
pub fn process_writable_frame(&mut self, frame: &mut [f32])
```

- **用途**: 書き込み可能な 1 フレームをサニタイズしつつ、オーバーラン復帰中であれば線形クロスフェードを適用します。
- **引数 / 戻り値**: `frame: &mut [f32]`（1 フレーム分のインターリーブサンプル）。戻り値なし。
- **エラー / 状態遷移**: `channels == 0` の場合は何もしません。クロスフェード中は `alpha = (fade_step + 1) / (declick_frames + 1)` を用いて `fma(alpha, target - anchor, anchor)` を計算し、結果を再サニタイズしたうえで直前フレームへ保存します。
- **コード例**: [コード例へ](../../../examples/capture/types/CaptureOverrunDeclicker.md#process_writable_frame)

### reset

```rust
pub fn reset(&mut self)
```

- **用途**: 保持フレーム・オーバーラン保留フラグ・フェード進行状態をすべて初期化します。
- **引数 / 戻り値**: 引数なし・戻り値なし。
- **エラー / 状態遷移**: 未書き込み状態へ戻ります。
- **コード例**: [コード例へ](../../../examples/capture/types/CaptureOverrunDeclicker.md#reset)

## 関連項目

- [`AudioCaptureStream`](../AudioCaptureStream.md)
- [`CaptureRingBuffer`](../CaptureRingBuffer.md)
- [`CaptureOverflowPolicy`](./CaptureOverflowPolicy.md)
- [`DeclickAttenuator`](../../core/DeclickAttenuator.md)
- [`SampleSanitizer`](../../core/SampleSanitizer.md)
