[仕様トップ](../index.md) > [core](./index.md) > AudioQuota ｜ [この型のコード例一覧へ](../../examples/core/AudioQuota.md)

# AudioQuota

オーディオ処理全体のリソース上限を一元管理・検証する不変値型です。サンプルレート、チャンネル数、リングバッファ容量、WAV 出力サイズ、ミキサー上限群、シーケンサ・MML 上限群、録音メモリ保持上限、デバイス識別子バイト長を `const fn` のビルダー・ゲッター・バリデータで安全に扱えます。

- **定義元：** `dotrs-audio-core::quota::AudioQuota`
- **再エクスポート：** `dotrs_audio::AudioQuota`
- **Feature 条件：** 常時有効（`no_std`・ヒープ確保不要）

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct AudioQuota { /* 内部フィールド非公開 */ }
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- **トレイト実装：** `Default`（`Self::new()` を返します）

## 保持項目と既定値（全 16 フィールド非公開）

| フィールド名 | 型 | 既定値 | 備考 |
| :--- | :--- | ---: | :--- |
| `max_sample_rate` | `u32` | `384_000` | Hz |
| `max_channels` | `u16` | `8` | チャンネル |
| `max_ring_buffer_frames` | `usize` | `1_048_576` | フレーム |
| `max_wav_bytes` | `usize` | `268_435_456` | 256 MiB |
| `max_mixer_voices` | `usize` | `128` | ボイス |
| `max_mixer_patches` | `usize` | `1_024` | パッチ |
| `max_mixer_clips` | `usize` | `1_024` | PCM クリップ |
| `max_clip_samples` | `usize` | `33_554_432` | 単一クリップあたりサンプル数 |
| `max_mixer_command_capacity` | `usize` | `16_384` | コマンドキュー容量 |
| `max_mml_source_bytes` | `usize` | `262_144` | 256 KiB |
| `max_sequencer_tracks` | `usize` | `16` | トラック |
| `max_events_per_track` | `usize` | `65_536` | 単一トラックあたりイベント数 |
| `max_mml_loop_depth` | `usize` | `8` | リピート構文ネスト深さ |
| `max_mml_loop_iterations` | `u32` | `256` | 単一リピート反復回数 |
| `max_capture_memory_frames` | `usize` | `1_048_576` | 録音 Memory バックエンド保持フレーム数 |
| `max_device_id_bytes` | `usize` | `512` | デバイス ID・検索文字列バイト長 |

---

## 公開メソッド詳細（全 49 件・すべて `pub const fn`）

### new

[コード例を見る](../../examples/core/AudioQuota.md#new)

```rust
pub const fn new() -> Self
```

上記既定値（全 16 項目）で `AudioQuota` を構築します。`Default::default()` と等価です。

### with_max_sample_rate

[コード例を見る](../../examples/core/AudioQuota.md#with_max_sample_rate)

```rust
pub const fn with_max_sample_rate(mut self, max_sample_rate: u32) -> Self
```

最大サンプルレート（Hz）を変更した新しい `AudioQuota` を返します。

### with_max_channels

[コード例を見る](../../examples/core/AudioQuota.md#with_max_channels)

```rust
pub const fn with_max_channels(mut self, max_channels: u16) -> Self
```

最大チャンネル数を変更した新しい `AudioQuota` を返します。

### with_max_ring_buffer_frames

[コード例を見る](../../examples/core/AudioQuota.md#with_max_ring_buffer_frames)

```rust
pub const fn with_max_ring_buffer_frames(mut self, max_ring_buffer_frames: usize) -> Self
```

最大リングバッファフレーム数を変更した新しい `AudioQuota` を返します。

### with_max_wav_bytes

[コード例を見る](../../examples/core/AudioQuota.md#with_max_wav_bytes)

```rust
pub const fn with_max_wav_bytes(mut self, max_wav_bytes: usize) -> Self
```

最大 WAV 出力バイト数を変更した新しい `AudioQuota` を返します。

### with_max_mixer_voices

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mixer_voices)

```rust
pub const fn with_max_mixer_voices(mut self, max_mixer_voices: usize) -> Self
```

ミキサーの最大ボイス数を変更した新しい `AudioQuota` を返します。

### with_max_mixer_patches

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mixer_patches)

```rust
pub const fn with_max_mixer_patches(mut self, max_mixer_patches: usize) -> Self
```

ミキサーの最大パッチ登録数を変更した新しい `AudioQuota` を返します。

### with_max_mixer_clips

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mixer_clips)

```rust
pub const fn with_max_mixer_clips(mut self, max_mixer_clips: usize) -> Self
```

ミキサーの最大 PCM クリップ登録数を変更した新しい `AudioQuota` を返します。

### with_max_clip_samples

[コード例を見る](../../examples/core/AudioQuota.md#with_max_clip_samples)

```rust
pub const fn with_max_clip_samples(mut self, max_clip_samples: usize) -> Self
```

単一 PCM クリップの最大サンプル数を変更した新しい `AudioQuota` を返します。

### with_max_mixer_command_capacity

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mixer_command_capacity)

```rust
pub const fn with_max_mixer_command_capacity(
    mut self,
    max_mixer_command_capacity: usize,
) -> Self
```

ミキサーコマンドキューの最大容量を変更した新しい `AudioQuota` を返します。

### with_max_mml_source_bytes

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mml_source_bytes)

```rust
pub const fn with_max_mml_source_bytes(mut self, max_mml_source_bytes: usize) -> Self
```

MML ソースの最大バイト数を変更した新しい `AudioQuota` を返します。

### with_max_sequencer_tracks

[コード例を見る](../../examples/core/AudioQuota.md#with_max_sequencer_tracks)

```rust
pub const fn with_max_sequencer_tracks(mut self, max_sequencer_tracks: usize) -> Self
```

シーケンサの最大トラック数を変更した新しい `AudioQuota` を返します。

### with_max_events_per_track

[コード例を見る](../../examples/core/AudioQuota.md#with_max_events_per_track)

```rust
pub const fn with_max_events_per_track(mut self, max_events_per_track: usize) -> Self
```

単一トラックあたりの最大イベント数を変更した新しい `AudioQuota` を返します。

### with_max_mml_loop_depth

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mml_loop_depth)

```rust
pub const fn with_max_mml_loop_depth(mut self, max_mml_loop_depth: usize) -> Self
```

MML リピート構文の最大ネスト深さを変更した新しい `AudioQuota` を返します。

### with_max_mml_loop_iterations

[コード例を見る](../../examples/core/AudioQuota.md#with_max_mml_loop_iterations)

```rust
pub const fn with_max_mml_loop_iterations(mut self, max_mml_loop_iterations: u32) -> Self
```

単一 MML リピート構文の最大反復回数を変更した新しい `AudioQuota` を返します。

### with_max_capture_memory_frames

[コード例を見る](../../examples/core/AudioQuota.md#with_max_capture_memory_frames)

```rust
pub const fn with_max_capture_memory_frames(
    mut self,
    max_capture_memory_frames: usize,
) -> Self
```

録音 Memory バックエンドの最大保持フレーム数を変更した新しい `AudioQuota` を返します。

### with_max_device_id_bytes

[コード例を見る](../../examples/core/AudioQuota.md#with_max_device_id_bytes)

```rust
pub const fn with_max_device_id_bytes(mut self, max_device_id_bytes: usize) -> Self
```

デバイス ID および検索クエリの最大バイト数を変更した新しい `AudioQuota` を返します。

### max_sample_rate

[コード例を見る](../../examples/core/AudioQuota.md#max_sample_rate)

```rust
pub const fn max_sample_rate(&self) -> u32
```

最大サンプルレート（Hz）を返します。

### max_channels

[コード例を見る](../../examples/core/AudioQuota.md#max_channels)

```rust
pub const fn max_channels(&self) -> u16
```

最大チャンネル数を返します。

### max_ring_buffer_frames

[コード例を見る](../../examples/core/AudioQuota.md#max_ring_buffer_frames)

```rust
pub const fn max_ring_buffer_frames(&self) -> usize
```

最大リングバッファフレーム数を返します。

### max_wav_bytes

[コード例を見る](../../examples/core/AudioQuota.md#max_wav_bytes)

```rust
pub const fn max_wav_bytes(&self) -> usize
```

最大 WAV 出力バイト数を返します。

### max_mixer_voices

[コード例を見る](../../examples/core/AudioQuota.md#max_mixer_voices)

```rust
pub const fn max_mixer_voices(&self) -> usize
```

ミキサーの最大ボイス数を返します。

### max_mixer_patches

[コード例を見る](../../examples/core/AudioQuota.md#max_mixer_patches)

```rust
pub const fn max_mixer_patches(&self) -> usize
```

ミキサーの最大パッチ登録数を返します。

### max_mixer_clips

[コード例を見る](../../examples/core/AudioQuota.md#max_mixer_clips)

```rust
pub const fn max_mixer_clips(&self) -> usize
```

ミキサーの最大 PCM クリップ登録数を返します。

### max_clip_samples

[コード例を見る](../../examples/core/AudioQuota.md#max_clip_samples)

```rust
pub const fn max_clip_samples(&self) -> usize
```

単一 PCM クリップの最大サンプル数を返します。

### max_mixer_command_capacity

[コード例を見る](../../examples/core/AudioQuota.md#max_mixer_command_capacity)

```rust
pub const fn max_mixer_command_capacity(&self) -> usize
```

ミキサーコマンドキューの最大容量を返します。

### max_mml_source_bytes

[コード例を見る](../../examples/core/AudioQuota.md#max_mml_source_bytes)

```rust
pub const fn max_mml_source_bytes(&self) -> usize
```

MML ソースの最大バイト数を返します。

### max_sequencer_tracks

[コード例を見る](../../examples/core/AudioQuota.md#max_sequencer_tracks)

```rust
pub const fn max_sequencer_tracks(&self) -> usize
```

シーケンサの最大トラック数を返します。

### max_events_per_track

[コード例を見る](../../examples/core/AudioQuota.md#max_events_per_track)

```rust
pub const fn max_events_per_track(&self) -> usize
```

単一トラックあたりの最大イベント数を返します。

### max_mml_loop_depth

[コード例を見る](../../examples/core/AudioQuota.md#max_mml_loop_depth)

```rust
pub const fn max_mml_loop_depth(&self) -> usize
```

MML リピート構文の最大ネスト深さを返します。

### max_mml_loop_iterations

[コード例を見る](../../examples/core/AudioQuota.md#max_mml_loop_iterations)

```rust
pub const fn max_mml_loop_iterations(&self) -> u32
```

単一 MML リピート構文の最大反復回数を返します。

### max_capture_memory_frames

[コード例を見る](../../examples/core/AudioQuota.md#max_capture_memory_frames)

```rust
pub const fn max_capture_memory_frames(&self) -> usize
```

録音 Memory バックエンドの最大保持フレーム数を返します。

### max_device_id_bytes

[コード例を見る](../../examples/core/AudioQuota.md#max_device_id_bytes)

```rust
pub const fn max_device_id_bytes(&self) -> usize
```

デバイス ID および検索クエリの最大バイト数を返します。

### validate_sample_rate

[コード例を見る](../../examples/core/AudioQuota.md#validate_sample_rate)

```rust
pub const fn validate_sample_rate(&self, sample_rate: u32) -> Result<(), AudioError>
```

- `sample_rate == 0`：`AudioErrorKind::InvalidSampleRate`
- `sample_rate > self.max_sample_rate`：`AudioErrorKind::QuotaExceeded`

### validate_channels

[コード例を見る](../../examples/core/AudioQuota.md#validate_channels)

```rust
pub const fn validate_channels(&self, channels: u16) -> Result<(), AudioError>
```

- `channels == 0`：`AudioErrorKind::InvalidChannelCount`
- `channels > self.max_channels`：`AudioErrorKind::QuotaExceeded`

### validate_ring_frames

[コード例を見る](../../examples/core/AudioQuota.md#validate_ring_frames)

```rust
pub const fn validate_ring_frames(&self, frames: usize) -> Result<(), AudioError>
```

- `frames == 0`：`AudioErrorKind::InvalidBufferFrames`
- `frames > self.max_ring_buffer_frames`：`AudioErrorKind::QuotaExceeded`

### validate_wav_bytes

[コード例を見る](../../examples/core/AudioQuota.md#validate_wav_bytes)

```rust
pub const fn validate_wav_bytes(&self, total_bytes: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `total_bytes > self.max_wav_bytes`：`AudioErrorKind::QuotaExceeded`

### validate_mixer_voices

[コード例を見る](../../examples/core/AudioQuota.md#validate_mixer_voices)

```rust
pub const fn validate_mixer_voices(&self, voices: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `voices > self.max_mixer_voices`：`AudioErrorKind::QuotaExceeded`

### validate_mixer_patches

[コード例を見る](../../examples/core/AudioQuota.md#validate_mixer_patches)

```rust
pub const fn validate_mixer_patches(&self, patches: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `patches > self.max_mixer_patches`：`AudioErrorKind::QuotaExceeded`

### validate_mixer_clips

[コード例を見る](../../examples/core/AudioQuota.md#validate_mixer_clips)

```rust
pub const fn validate_mixer_clips(&self, clips: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `clips > self.max_mixer_clips`：`AudioErrorKind::QuotaExceeded`

### validate_clip_samples

[コード例を見る](../../examples/core/AudioQuota.md#validate_clip_samples)

```rust
pub const fn validate_clip_samples(&self, samples: usize) -> Result<(), AudioError>
```

- `samples == 0`：`AudioErrorKind::InvalidDataLength`
- `samples > self.max_clip_samples`：`AudioErrorKind::QuotaExceeded`

### validate_mixer_command_capacity

[コード例を見る](../../examples/core/AudioQuota.md#validate_mixer_command_capacity)

```rust
pub const fn validate_mixer_command_capacity(&self, capacity: usize) -> Result<(), AudioError>
```

- `capacity == 0`：`AudioErrorKind::InvalidParameter`
- `capacity > self.max_mixer_command_capacity`：`AudioErrorKind::QuotaExceeded`

### validate_mml_source_bytes

[コード例を見る](../../examples/core/AudioQuota.md#validate_mml_source_bytes)

```rust
pub const fn validate_mml_source_bytes(&self, bytes: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `bytes > self.max_mml_source_bytes`：`AudioErrorKind::SequencerLimitExceeded`

### validate_sequencer_tracks

[コード例を見る](../../examples/core/AudioQuota.md#validate_sequencer_tracks)

```rust
pub const fn validate_sequencer_tracks(&self, tracks: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `tracks > self.max_sequencer_tracks`：`AudioErrorKind::SequencerLimitExceeded`

### validate_events_per_track

[コード例を見る](../../examples/core/AudioQuota.md#validate_events_per_track)

```rust
pub const fn validate_events_per_track(&self, events: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `events > self.max_events_per_track`：`AudioErrorKind::SequencerLimitExceeded`

### validate_mml_loop_depth

[コード例を見る](../../examples/core/AudioQuota.md#validate_mml_loop_depth)

```rust
pub const fn validate_mml_loop_depth(&self, depth: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `depth > self.max_mml_loop_depth`：`AudioErrorKind::SequencerLimitExceeded`

### validate_mml_loop_iterations

[コード例を見る](../../examples/core/AudioQuota.md#validate_mml_loop_iterations)

```rust
pub const fn validate_mml_loop_iterations(&self, iterations: u32) -> Result<(), AudioError>
```

- `iterations == 0`：`AudioErrorKind::MmlSyntaxError`
- `iterations > self.max_mml_loop_iterations`：`AudioErrorKind::SequencerLimitExceeded`

### validate_capture_memory_frames

[コード例を見る](../../examples/core/AudioQuota.md#validate_capture_memory_frames)

```rust
pub const fn validate_capture_memory_frames(&self, frames: usize) -> Result<(), AudioError>
```

- `0` は許可します。
- `frames > self.max_capture_memory_frames`：`AudioErrorKind::QuotaExceeded`

### validate_device_id_bytes

[コード例を見る](../../examples/core/AudioQuota.md#validate_device_id_bytes)

```rust
pub const fn validate_device_id_bytes(&self, bytes: usize) -> Result<(), AudioError>
```

- `bytes == 0`：`AudioErrorKind::InvalidParameter`
- `bytes > self.max_device_id_bytes`：`AudioErrorKind::QuotaExceeded`

---

## 関連項目

- [AudioOutputOptions](../output/AudioOutputOptions.md) / [AudioOutputStream](../output/AudioOutputStream.md)
- [AudioCaptureOptions](../capture/AudioCaptureOptions.md) / [AudioCaptureStream](../capture/AudioCaptureStream.md)
- [AudioDeviceInfo](../device/AudioDeviceInfo.md) / [AudioDeviceId](../device/types/AudioDeviceId.md)
- [AudioMixer](../mixer/AudioMixer.md)
- [SongScore](../sequencer/SongScore.md) / [SequencerQuota](../sequencer/types/SequencerQuota.md)
- [CodecQuota](../codec/CodecQuota.md)
