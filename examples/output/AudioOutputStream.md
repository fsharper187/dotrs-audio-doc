[サンプル集トップ](../index.md) > [output](./index.md) > AudioOutputStream ｜ [仕様リファレンスへ戻る](../../docs/output/AudioOutputStream.md)

# AudioOutputStream コード例

ヘッドレス検証向けの `OutputTarget::Memory` および `VirtualDeviceBus` を中心とした、`AudioOutputStream` 全 33 公開メソッド・関連関数の Panic-Free コード例集です。

## create

[仕様を見る](../../docs/output/AudioOutputStream.md)

`OutputTarget::Memory` で出力ストリームを構築する例です。

```rust
use dotrs_audio::{AudioError, AudioOutputOptions, AudioOutputStream, OutputTarget};

pub fn open_memory_output() -> Result<AudioOutputStream, AudioError> {
    let options = AudioOutputOptions::new()
        .with_sample_rate(48_000)
        .with_channels(2)
        .with_target(OutputTarget::Memory);
    AudioOutputStream::create(&options)
}
```

## try_reconnect_now

[仕様を見る](../../docs/output/AudioOutputStream.md)

仮想デバイスバスの抜去・再接続後に、`try_reconnect_now` で即時再接続を試行する例です。

```rust
use dotrs_audio::{
    AudioError, AudioOutputOptions, AudioOutputStream, DeviceFallbackPolicy, OutputTarget,
    ReconnectMode, ReconnectPolicy, VirtualDeviceBus,
};

pub fn reconnect_on_virtual_bus() -> Result<bool, AudioError> {
    let bus = VirtualDeviceBus::new();
    let dev_id = bus.register_output_device("virt:main", "Virtual Main", 48_000, 2, true)?;
    let policy = ReconnectPolicy::same_device()
        .with_mode(ReconnectMode::SameDeviceThenDefault)
        .with_max_attempts(3)
        .with_retry_interval_ms(0)
        .with_exhausted_fallback(DeviceFallbackPolicy::FallbackToNull);
    let options = AudioOutputOptions::new()
        .with_target(OutputTarget::Memory)
        .with_device_id(dev_id.clone())
        .with_reconnect_policy(policy)
        .with_virtual_bus(bus.clone());

    let mut stream = AudioOutputStream::create(&options)?;
    let _unplugged = bus.unplug_device(&dev_id);
    stream.simulate_disconnect();
    let _replugged = bus.replug_device(&dev_id);
    stream.try_reconnect_now()
}
```

## write_frames_f32

[仕様を見る](../../docs/output/AudioOutputStream.md)

ステレオ 2 フレーム分のインターリーブ `f32` サンプルを書き込む例です。

```rust
use dotrs_audio::{AudioError, AudioOutputStream};

pub fn push_stereo_f32(stream: &mut AudioOutputStream) -> Result<usize, AudioError> {
    let frames = [0.25f32, -0.25f32, 0.5f32, -0.5f32];
    stream.write_frames_f32(&frames)
}
```

## write_frames_i16

[仕様を見る](../../docs/output/AudioOutputStream.md)

ステレオ 2 フレーム分のインターリーブ `i16` サンプルを書き込む例です。

```rust
use dotrs_audio::{AudioError, AudioOutputStream};

pub fn push_stereo_i16(stream: &mut AudioOutputStream) -> Result<usize, AudioError> {
    let frames = [8_192i16, -8_192i16, 16_384i16, -16_384i16];
    stream.write_frames_i16(&frames)
}
```

## render_synth_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

`SynthSource` 実装から最大 256 フレームをヒープ確保ゼロで直送する例です。

```rust
use dotrs_audio::{AudioError, AudioOutputStream, SynthError, SynthSource};

struct ConstantSynth {
    sample_rate: u32,
    channels: u16,
    value: f32,
}

impl SynthSource for ConstantSynth {
    fn sample_rate(&self) -> u32 {
        self.sample_rate
    }

    fn channels(&self) -> u16 {
        self.channels
    }

    fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError> {
        for sample in out_interleaved.iter_mut() {
            *sample = self.value;
        }
        let ch = self.channels as usize;
        Ok(if ch == 0 { 0 } else { out_interleaved.len() / ch })
    }

    fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError> {
        for sample in out_interleaved.iter_mut() {
            *sample = 0;
        }
        let ch = self.channels as usize;
        Ok(if ch == 0 { 0 } else { out_interleaved.len() / ch })
    }
}

pub fn direct_render_synth(stream: &mut AudioOutputStream) -> Result<usize, AudioError> {
    let mut synth = ConstantSynth {
        sample_rate: stream.app_format().sample_rate(),
        channels: stream.app_format().channels(),
        value: 0.1f32,
    };
    stream.render_synth_frames(&mut synth, 256)
}
```

## fill_from_synth

[仕様を見る](../../docs/output/AudioOutputStream.md)

リングバッファ内の滞留フレーム数が 512 フレームに達するまで `SynthSource` から自動補充する例です。

```rust
use dotrs_audio::{AudioError, AudioOutputStream, SynthError, SynthSource};

struct SilenceSynth {
    sample_rate: u32,
    channels: u16,
}

impl SynthSource for SilenceSynth {
    fn sample_rate(&self) -> u32 {
        self.sample_rate
    }

    fn channels(&self) -> u16 {
        self.channels
    }

    fn render_frames_f32(&mut self, out_interleaved: &mut [f32]) -> Result<usize, SynthError> {
        for sample in out_interleaved.iter_mut() {
            *sample = 0.0f32;
        }
        let ch = self.channels as usize;
        Ok(if ch == 0 { 0 } else { out_interleaved.len() / ch })
    }

    fn render_frames_i16(&mut self, out_interleaved: &mut [i16]) -> Result<usize, SynthError> {
        for sample in out_interleaved.iter_mut() {
            *sample = 0;
        }
        let ch = self.channels as usize;
        Ok(if ch == 0 { 0 } else { out_interleaved.len() / ch })
    }
}

pub fn top_up_buffer(stream: &mut AudioOutputStream) -> Result<usize, AudioError> {
    let mut synth = SilenceSynth {
        sample_rate: stream.app_format().sample_rate(),
        channels: stream.app_format().channels(),
    };
    stream.fill_from_synth(&mut synth, 512)
}
```

## write_sfx_oneshot

[仕様を見る](../../docs/output/AudioOutputStream.md)

ワンショット効果音パッチをヒープ確保ゼロでリングバッファへ直送する例です。

```rust
use dotrs_audio::{AudioError, AudioOutputStream, SfxPatchBuilder};

pub fn play_blip(stream: &mut AudioOutputStream) -> Result<usize, AudioError> {
    let patch = SfxPatchBuilder::blip(880.0f32, 0.08f32);
    stream.write_sfx_oneshot(&patch, 1_024)
}
```

## pump_device_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

`OutputTarget::Memory` の出力ストリームから安全弁 1〜3 を通して 128 フレーム送出する例です。

```rust
use dotrs_audio::{AudioError, AudioOutputStream};

pub fn pump_chunk(stream: &mut AudioOutputStream) -> Result<usize, AudioError> {
    stream.pump_device_frames(128)
}
```

## app_format

[仕様を見る](../../docs/output/AudioOutputStream.md)

アプリ側 PCM フォーマット（サンプルレート・チャンネル数）を確認する例です。

```rust
use dotrs_audio::{AudioOutputStream, PcmFormat};

pub const fn read_app_format(stream: &AudioOutputStream) -> PcmFormat {
    stream.app_format()
}
```

## device_format

[仕様を見る](../../docs/output/AudioOutputStream.md)

稼働中デバイス側 PCM フォーマットを確認する例です。

```rust
use dotrs_audio::{AudioOutputStream, PcmFormat};

pub const fn read_device_format(stream: &AudioOutputStream) -> PcmFormat {
    stream.device_format()
}
```

## active_target

[仕様を見る](../../docs/output/AudioOutputStream.md)

現在の出力ターゲット種別を取得する例です。

```rust
use dotrs_audio::{AudioOutputStream, OutputTarget};

pub const fn is_memory_output(stream: &AudioOutputStream) -> bool {
    matches!(stream.active_target(), OutputTarget::Memory)
}
```

## active_backend

[仕様を見る](../../docs/output/AudioOutputStream.md)

現在稼働中のバックエンド種別を取得する例です。

```rust
use dotrs_audio::{ActiveBackend, AudioOutputStream};

pub fn read_backend(stream: &AudioOutputStream) -> ActiveBackend {
    stream.active_backend()
}
```

## active_device_id

[仕様を見る](../../docs/output/AudioOutputStream.md)

接続中デバイスの検証済み ID 文字列を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn read_device_id_str(stream: &AudioOutputStream) -> Option<&str> {
    stream.active_device_id().map(|id| id.as_str())
}
```

## active_device_name

[仕様を見る](../../docs/output/AudioOutputStream.md)

接続中デバイスの表示名を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn read_device_name(stream: &AudioOutputStream) -> &str {
    match stream.active_device_name() {
        Some(name) => name,
        None => "unknown",
    }
}
```

## effective_share_mode

[仕様を見る](../../docs/output/AudioOutputStream.md)

確定済みの共有・排他モードを確認する例です。

```rust
use dotrs_audio::{AudioOutputStream, ShareMode};

pub const fn is_exclusive(stream: &AudioOutputStream) -> bool {
    matches!(stream.effective_share_mode(), ShareMode::Exclusive)
}
```

## hardware_buffer_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

ハードウェア出力時のバッファフレーム数を参照する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub const fn read_hw_buffer_frames(stream: &AudioOutputStream) -> Option<u32> {
    stream.hardware_buffer_frames()
}
```

## is_fallback_active

[仕様を見る](../../docs/output/AudioOutputStream.md)

Null シンクへのフォールバック退避中かどうかを判定する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub const fn check_fallback(stream: &AudioOutputStream) -> bool {
    stream.is_fallback_active()
}
```

## is_reconnecting

[仕様を見る](../../docs/output/AudioOutputStream.md)

自動再接続待機中かどうかを判定する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub const fn check_reconnecting(stream: &AudioOutputStream) -> bool {
    stream.is_reconnecting()
}
```

## reconnect_count

[仕様を見る](../../docs/output/AudioOutputStream.md)

累計再接続成功回数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub const fn read_reconnect_count(stream: &AudioOutputStream) -> u64 {
    stream.reconnect_count()
}
```

## reconnect_attempts

[仕様を見る](../../docs/output/AudioOutputStream.md)

現在の再接続シーケンスにおける失敗試行回数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub const fn read_reconnect_attempts(stream: &AudioOutputStream) -> u32 {
    stream.reconnect_attempts()
}
```

## state

[仕様を見る](../../docs/output/AudioOutputStream.md)

現在のライフサイクル状態を取得し、再生中か判定する例です。

```rust
use dotrs_audio::{AudioOutputStream, StreamState};

pub fn is_running(stream: &AudioOutputStream) -> bool {
    matches!(stream.state(), StreamState::Running)
}
```

## pause

[仕様を見る](../../docs/output/AudioOutputStream.md)

稼働中の出力ストリームを一時停止する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn pause_output(stream: &mut AudioOutputStream) {
    stream.pause();
}
```

## resume

[仕様を見る](../../docs/output/AudioOutputStream.md)

一時停止中の出力ストリームを再開する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn resume_output(stream: &mut AudioOutputStream) {
    stream.resume();
}
```

## close

[仕様を見る](../../docs/output/AudioOutputStream.md)

出力ストリームを明示的に閉じる（冪等）例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn close_output(stream: &mut AudioOutputStream) {
    stream.close();
    stream.close();
}
```

## simulate_disconnect

[仕様を見る](../../docs/output/AudioOutputStream.md)

決定論検証のために切断遷移を強制発生させ、状態を確認する例です。

```rust
use dotrs_audio::{AudioOutputStream, StreamState};

pub fn trigger_simulated_disconnect(stream: &mut AudioOutputStream) -> StreamState {
    stream.simulate_disconnect();
    stream.state()
}
```

## buffered_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

リングバッファ内の読み出し待ちフレーム数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn read_buffered_frames(stream: &AudioOutputStream) -> usize {
    stream.buffered_frames()
}
```

## available_write_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

リングバッファ内の空き書き込みフレーム数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn read_free_frames(stream: &AudioOutputStream) -> usize {
    stream.available_write_frames()
}
```

## buffer_capacity_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

リングバッファ実容量（2 の冪乗）フレーム数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub const fn read_capacity(stream: &AudioOutputStream) -> usize {
    stream.buffer_capacity_frames()
}
```

## buffer_fill_ratio

[仕様を見る](../../docs/output/AudioOutputStream.md)

リングバッファ充填率（`0.0..=1.0`）を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn is_half_full(stream: &AudioOutputStream) -> bool {
    stream.buffer_fill_ratio() >= 0.5f32
}
```

## rendered_device_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

シンク側で累計レンダリングされたデバイス側フレーム数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn read_rendered_frames(stream: &AudioOutputStream) -> u64 {
    stream.rendered_device_frames()
}
```

## underrun_frames

[仕様を見る](../../docs/output/AudioOutputStream.md)

安全弁 2 が記録した累計アンダーランフレーム数を取得する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn read_underruns(stream: &AudioOutputStream) -> u64 {
    stream.underrun_frames()
}
```

## captured_device_samples

[仕様を見る](../../docs/output/AudioOutputStream.md)

`OutputTarget::Memory` で捕捉した先頭フレームを安全に参照する例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn peek_first_stereo_frame(stream: &AudioOutputStream) -> Option<(f32, f32)> {
    let mut frames = stream.captured_device_samples().chunks_exact(2);
    let pair = frames.next()?;
    let left = pair.first().copied()?;
    let right = pair.get(1).copied()?;
    Some((left, right))
}
```

## take_captured_device_samples

[仕様を見る](../../docs/output/AudioOutputStream.md)

`OutputTarget::Memory` で捕捉したサンプル列を取り出して内部バッファを空にする例です。

```rust
use dotrs_audio::AudioOutputStream;

pub fn drain_captured_samples(stream: &mut AudioOutputStream) -> usize {
    let captured = stream.take_captured_device_samples();
    captured.len()
}
```
