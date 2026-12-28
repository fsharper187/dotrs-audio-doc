[サンプル集トップ](../index.md) > [core](./index.md) > DeclickAttenuator ｜ [仕様リファレンスへ戻る](../../docs/core/DeclickAttenuator.md)

# DeclickAttenuator コード例

## new

[仕様を見る](../../docs/core/DeclickAttenuator.md#new)

ステレオ 2 チャンネル・減衰長 64 フレームで構築する例です。

```rust
use dotrs_audio::DeclickAttenuator;

pub fn make_declick() -> DeclickAttenuator {
    DeclickAttenuator::new(2, 64)
}
```

## underrun_frames

[仕様を見る](../../docs/core/DeclickAttenuator.md#underrun_frames)

```rust
use dotrs_audio::DeclickAttenuator;

pub fn count_underruns() -> u64 {
    let mut att = DeclickAttenuator::new(2, 8);
    let mut out = [0.0f32; 2];
    att.fill_underrun_frame(&mut out);
    att.underrun_frames() // 1
}
```

## observe_active_frame

[仕様を見る](../../docs/core/DeclickAttenuator.md#observe_active_frame)

```rust
use dotrs_audio::DeclickAttenuator;

pub fn record_active() {
    let mut att = DeclickAttenuator::new(2, 16);
    let active = [0.8f32, -0.8];
    att.observe_active_frame(&active);
}
```

## fill_underrun_frame

[仕様を見る](../../docs/core/DeclickAttenuator.md#fill_underrun_frame)

通常出力フレームを記録した後、枯渇時に線形フェードアウト波形を生成する例です。

```rust
use dotrs_audio::DeclickAttenuator;

pub fn fade_on_underrun() -> ([f32; 2], [f32; 2], u64) {
    let mut att = DeclickAttenuator::new(2, 4);
    let active = [1.0f32, -1.0];
    att.observe_active_frame(&active);

    let mut frame1 = [0.0f32; 2];
    let mut frame2 = [0.0f32; 2];
    att.fill_underrun_frame(&mut frame1);
    att.fill_underrun_frame(&mut frame2);
    (frame1, frame2, att.underrun_frames())
}
```

## reset

[仕様を見る](../../docs/core/DeclickAttenuator.md#reset)

保持フレーム・減衰状態を初期化しつつ、累計アンダーラン数は維持する例です。

```rust
use dotrs_audio::DeclickAttenuator;

pub fn reset_keep_count() -> u64 {
    let mut att = DeclickAttenuator::new(2, 8);
    let mut out = [0.0f32; 2];
    att.fill_underrun_frame(&mut out);
    att.reset();
    att.underrun_frames() // 1
}
```

## reconfigure

[仕様を見る](../../docs/core/DeclickAttenuator.md#reconfigure)

```rust
use dotrs_audio::DeclickAttenuator;

pub fn reconfigure_to_mono() -> u64 {
    let mut att = DeclickAttenuator::new(2, 8);
    let mut stereo = [0.0f32; 2];
    att.fill_underrun_frame(&mut stereo);
    att.reconfigure(1, 16);
    att.underrun_frames() // 1
}
```
