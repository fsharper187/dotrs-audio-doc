[仕様トップ](../index.md) > [sequencer](./index.md) > SequencerBridgeAndWav ｜ [この型のコード例一覧へ](../../examples/sequencer/SequencerBridgeAndWav.md)

# SequencerBridgeAndWav

[`ChiptuneSequencer`](./ChiptuneSequencer.md) / [`SynthSequencer`](./SynthSequencer.md) から [`AudioOutputStream`](../output/AudioOutputStream.md) へのゼロアロケーション直送関数、および MML テキストをオフラインレンダリングして WAVE バイト列・ファイルへ書き出す関数群です。

* **再エクスポート：** `dotrs_audio::*` および `dotrs_audio::sequencer::*`
* **定義元：** `crates/dotrs-audio/src/sequencer.rs`
* **必要な Cargo Feature：** ストリーム直送・インメモリ WAV エンコードは常時有効。`write_mml_wav_pcm16_file` / `write_mml_wav_f32_file` のみ `#[cfg(feature = "fs")]`。
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> ストリーム直送関数は `512` サンプルのスタックバッファ（1 バッチ最大 `min(512 / stream_ch, 256)` フレーム）のみを用いてヒープ確保なしで描画します。シーケンサのステレオ出力とストリームのチャンネル数が異なる場合は `map_frame_channels` で決定論変換します。オフライン WAV 関数は、スコアが汎用 `SynthSlot` トラックのみを含む場合は `SynthSequencer`、それ以外は `ChiptuneSequencer` を `SequencerLoopMode::Infinite` で自動選択します。

## 関連する補助型・他ドメイン

* [`ChiptuneSequencer`](./ChiptuneSequencer.md) / [`SynthSequencer`](./SynthSequencer.md) — 描画元シーケンサ
* [`AudioOutputStream`](../output/AudioOutputStream.md) / [`AudioOutputOptions`](../output/AudioOutputOptions.md) — 出力先ストリームと構成
* [`AudioQuota`](../core/AudioQuota.md) / [`AudioError`](../core/types/AudioError.md) — クォータ検証とエラー型
* [`PcmFormat`](../core/PcmFormat.md) / [`CoreWavExport`](../core/CoreWavExport.md) — 低レベル PCM・WAV エンコードとの使い分け

## 公開関数一覧

### render_chiptune_sequencer_to_stream

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#render_chiptune_sequencer_to_stream)

```rust
pub fn render_chiptune_sequencer_to_stream(
    sequencer: &mut ChiptuneSequencer,
    stream: &mut AudioOutputStream,
    frames: usize,
) -> Result<usize, AudioError>
```

`ChiptuneSequencer` から最大 `frames` フレーム（かつ `stream.available_write_frames()` 以下）をヒープ確保ゼロで `AudioOutputStream` へ送出し、実際に書き込めたフレーム数を返します。

* **境界挙動：** `frames == 0` なら即 `Ok(0)` を返します。書き込み済み数がバッチ長未満になった場合はそこで早期終了します。
* **エラー条件：** ストリームのチャンネル数が `0` またはスタック上限を超える場合は `InvalidChannelCount` を返します。ストリーム書き込みエラーはそのまま伝播します。

### fill_stream_from_chiptune_sequencer

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#fill_stream_from_chiptune_sequencer)

```rust
pub fn fill_stream_from_chiptune_sequencer(
    sequencer: &mut ChiptuneSequencer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError>
```

`stream.available_write_frames()` 分を `render_chiptune_sequencer_to_stream` で補充します。

### render_synth_sequencer_to_stream

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#render_synth_sequencer_to_stream)

```rust
pub fn render_synth_sequencer_to_stream(
    sequencer: &mut SynthSequencer,
    stream: &mut AudioOutputStream,
    frames: usize,
) -> Result<usize, AudioError>
```

`SynthSequencer` から最大 `frames` フレーム（かつ空き容量以下）をヒープ確保ゼロで `AudioOutputStream` へ送出し、実際に書き込めたフレーム数を返します。

### fill_stream_from_synth_sequencer

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#fill_stream_from_synth_sequencer)

```rust
pub fn fill_stream_from_synth_sequencer(
    sequencer: &mut SynthSequencer,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError>
```

`stream.available_write_frames()` 分を `render_synth_sequencer_to_stream` で補充します。

### encode_mml_wav_pcm16

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#encode_mml_wav_pcm16)

```rust
pub fn encode_mml_wav_pcm16(
    mml: &str,
    sample_rate: u32,
    channels: u16,
    frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

MML をオフラインレンダリングし、44 バイトヘッダの 16-bit LPCM WAVE（`WAVE_FORMAT_PCM = 0x0001`）バイト列を生成します。モノラル指定時は `0.5 * (L + R)` を `sample_f32_to_i16` で量子化します。

* **エラー条件：** `channels` は `1` または `2` のみ許可されます。サンプルレート・総バイト数・WAV 上限は [`AudioQuota`](../core/AudioQuota.md) で事前検証されます。

### encode_mml_wav_f32

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#encode_mml_wav_f32)

```rust
pub fn encode_mml_wav_f32(
    mml: &str,
    sample_rate: u32,
    channels: u16,
    frames: usize,
    quota: &AudioQuota,
) -> Result<Vec<u8>, AudioError>
```

MML をオフラインレンダリングし、58 バイトヘッダの 32-bit IEEE Float WAVE（`WAVE_FORMAT_IEEE_FLOAT = 0x0003`、`fmt ` 18 バイト・`fact` チャンク付き）バイト列を生成します。

* **エラー条件：** `channels` は `1` または `2` のみ許可されます。サンプルレート・`fact` 要素数・WAV 上限は事前検証されます。

### write_mml_wav_pcm16_file

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#write_mml_wav_pcm16_file)

```rust
#[cfg(feature = "fs")]
pub fn write_mml_wav_pcm16_file(
    path: impl AsPath,
    mml: &str,
    sample_rate: u32,
    channels: u16,
    frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_mml_wav_pcm16` で生成した 16-bit LPCM WAVE バイト列を `dotrs::System::IO::File::write_all_bytes` でファイルへ書き出します。I/O 失敗時は `AudioErrorKind::IoError` を返します。

### write_mml_wav_f32_file

[コード例を見る](../../examples/sequencer/SequencerBridgeAndWav.md#write_mml_wav_f32_file)

```rust
#[cfg(feature = "fs")]
pub fn write_mml_wav_f32_file(
    path: impl AsPath,
    mml: &str,
    sample_rate: u32,
    channels: u16,
    frames: usize,
    quota: &AudioQuota,
) -> Result<(), AudioError>
```

`encode_mml_wav_f32` で生成した 32-bit IEEE Float WAVE バイト列をファイルへ書き出します。I/O 失敗時は `AudioErrorKind::IoError` を返します。
