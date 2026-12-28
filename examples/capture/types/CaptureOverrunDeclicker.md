[サンプル集トップ](../../index.md) > [capture](../index.md) > CaptureOverrunDeclicker ｜ [仕様リファレンスへ戻る](../../../docs/capture/types/CaptureOverrunDeclicker.md)

# `CaptureOverrunDeclicker` コード例

## new

[仕様を見る](../../../docs/capture/types/CaptureOverrunDeclicker.md#new)

ステレオ 2 チャンネル・クロスフェード長 8 フレームの脱クリック器を構築する例です。

```rust
use dotrs_audio::CaptureOverrunDeclicker;

fn create_declicker() -> CaptureOverrunDeclicker {
    CaptureOverrunDeclicker::new(2, 8)
}
```

## notify_overrun

[仕様を見る](../../../docs/capture/types/CaptureOverrunDeclicker.md#notify_overrun)

フレーム破棄が発生した直後に呼び出し、次フレームから線形クロスフェードを開始させます。

```rust
use dotrs_audio::CaptureOverrunDeclicker;

fn trigger_overrun_fade() {
    let mut declick = CaptureOverrunDeclicker::new(2, 4);
    let mut first_frame = [0.8_f32, 0.8_f32];
    declick.process_writable_frame(&mut first_frame);
    declick.notify_overrun();
    let mut resumed_frame = [-0.8_f32, -0.8_f32];
    declick.process_writable_frame(&mut resumed_frame);
}
```

## process_writable_frame

[仕様を見る](../../../docs/capture/types/CaptureOverrunDeclicker.md#process_writable_frame)

`NaN` や振幅超過値を含めてサニタイズしつつ、復帰境界の急変を滑らかに補間する例です。

```rust
use dotrs_audio::CaptureOverrunDeclicker;

fn smooth_resume_frames() -> [f32; 4] {
    let mut declick = CaptureOverrunDeclicker::new(1, 3);
    let mut frame_a = [1.0_f32];
    declick.process_writable_frame(&mut frame_a);
    declick.notify_overrun();

    let mut out = [0.0_f32; 4];
    for slot in out.iter_mut() {
        let mut frame = [-1.0_f32];
        declick.process_writable_frame(&mut frame);
        *slot = frame.first().copied().unwrap_or(0.0);
    }
    out
}
```

## reset

[仕様を見る](../../../docs/capture/types/CaptureOverrunDeclicker.md#reset)

```rust
use dotrs_audio::CaptureOverrunDeclicker;

fn reset_declicker() {
    let mut declick = CaptureOverrunDeclicker::new(2, 16);
    let mut frame = [0.5_f32, -0.5_f32];
    declick.process_writable_frame(&mut frame);
    declick.notify_overrun();
    declick.reset();
}
```
