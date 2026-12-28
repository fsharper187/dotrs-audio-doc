[仕様トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md)

# `WavPackEncodeOptions`

- クレート／公開経路：`dotrs_audio_codec::WavPackEncodeOptions` / `dotrs_audio::codec::WavPackEncodeOptions`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/encode_options.rs`

WavPack エンコーダおよび一括符号化ヘルパーへ渡す設定構造体です。全フィールドは非公開であり、ビルダー風 `const fn` メソッド群で設定を構築・取得できます。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct WavPackEncodeOptions { /* 内部フィールド非公開 */ }
```

## 関連定数・トレイト実装

- 導出トレイト：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- `new(sample_rate, channels)` の既定値：
  - `sample_format = WavPackSampleFormat::Lpcm { bits_per_sample: 16 }`
  - `mode = WavPackEncodeMode::Lossless`
  - `compression_level = WavPackCompressionLevel::Normal`
  - `joint_stereo = true`
  - `false_stereo_detection = false`
  - `block_frames = 4_096`
  - `channel_mask = None`
  - `quota = CodecQuota::new()`

## API 一覧

### new

- シグネチャ：`pub const fn new(sample_rate: u32, channels: u16) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：指定サンプルレート・チャンネル数で既定の可逆 16-bit 設定を生成します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#new)

### with_sample_format

- シグネチャ：`pub const fn with_sample_format(mut self, sample_format: WavPackSampleFormat) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：出力サンプル形式を設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_sample_format)

### with_bits_per_sample

- シグネチャ：`pub const fn with_bits_per_sample(mut self, bits_per_sample: u8) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：整数ビット深度（`8..=32`）を設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_bits_per_sample)

### with_float32

- シグネチャ：`pub const fn with_float32(mut self) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：32-bit IEEE 754 浮動小数点完全可逆モードを有効化します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_float32)

### with_mode

- シグネチャ：`pub const fn with_mode(mut self, mode: WavPackEncodeMode) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：可逆／ハイブリッドモードを設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_mode)

### with_compression_level

- シグネチャ：`pub const fn with_compression_level(mut self, level: WavPackCompressionLevel) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：圧縮レベル（デコリレーションパス段数）を設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_compression_level)

### with_joint_stereo

- シグネチャ：`pub const fn with_joint_stereo(mut self, enabled: bool) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：Joint Stereo M/S 相関除去の有効／無効を設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_joint_stereo)

### with_false_stereo_detection

- シグネチャ：`pub const fn with_false_stereo_detection(mut self, enabled: bool) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：同一 L/R 波形時の `FALSE_STEREO` 自動検出の有効／無効を設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_false_stereo_detection)

### with_block_frames

- シグネチャ：`pub const fn with_block_frames(mut self, block_frames: u32) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：1 ブロックあたりのサンプルフレーム数を設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_block_frames)

### with_channel_mask

- シグネチャ：`pub const fn with_channel_mask(mut self, channel_mask: u32) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：マルチチャンネルマスクを設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_channel_mask)

### with_quota

- シグネチャ：`pub const fn with_quota(mut self, quota: CodecQuota) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：コーデッククォータを設定します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#with_quota)

### sample_rate

- シグネチャ：`pub const fn sample_rate(&self) -> u32`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：設定済みのサンプルレート（Hz）を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#sample_rate)

### channels

- シグネチャ：`pub const fn channels(&self) -> u16`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：設定済みのチャンネル数を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#channels)

### sample_format

- シグネチャ：`pub const fn sample_format(&self) -> WavPackSampleFormat`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：設定済みのサンプル形式を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#sample_format)

### mode

- シグネチャ：`pub const fn mode(&self) -> WavPackEncodeMode`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：設定済みのエンコードモードを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#mode)

### compression_level

- シグネチャ：`pub const fn compression_level(&self) -> WavPackCompressionLevel`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：設定済みの圧縮レベルを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#compression_level)

### quota

- シグネチャ：`pub const fn quota(&self) -> CodecQuota`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：設定済みの `CodecQuota` を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeOptions.md#quota)

## 関連リンク

- [WavPackEncoder](../WavPackEncoder.md)
- [WavPackEncodeHelpers](../WavPackEncodeHelpers.md)
- [WavPackEncodeMode](./WavPackEncodeMode.md)
- [WavPackCompressionLevel](./WavPackCompressionLevel.md)
- [WavPackSampleFormat](./WavPackSampleFormat.md)
