[仕様トップ](../../index.md) > [codec_smf](../index.md) > SmfDecodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_smf/types/SmfDecodeOptions.md)

# `SmfDecodeOptions` / `SmfTimbreProfile`

- クレート／公開経路：`dotrs_audio_codec::{SmfDecodeOptions, SmfTimbreProfile}` / `dotrs_audio::codec::{SmfDecodeOptions, SmfTimbreProfile}`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/events.rs`

SMF 内蔵シンセレンダリングの設定構造体（`SmfDecodeOptions`）と音色プロファイル列挙型（`SmfTimbreProfile`）です。収録公開シンボル数は計 2 件です。メソッド名衝突回避規則に従い、アンカーは `smfdecodeoptions_<method>` 形式としています。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum SmfTimbreProfile {
    #[default]
    GeneralSynth,
    ChiptuneNes,
}

#[derive(Clone, Copy, Debug, PartialEq)]
pub struct SmfDecodeOptions { /* 内部フィールド非公開 */ }
```

## 関連定数・トレイト実装

- `SmfTimbreProfile`：
  - 導出トレイト：`Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`
  - `GeneralSynth`（`#[default]`）：General MIDI Level 1 準拠の汎用シンセサイザ 128 プログラム＋Ch.10 ドラム。
  - `ChiptuneNes`：2A03 風 8-bit チップチューンアレンジモード。
- `SmfDecodeOptions`：
  - 導出トレイト：`Clone`, `Copy`, `Debug`, `PartialEq`
  - `impl Default for SmfDecodeOptions`：`Self::new()` に委譲。
  - 既定値：`sample_rate = 48_000`, `timbre_profile = GeneralSynth`, `max_voices = 32`, `master_gain = 0.85f32`, `quota = CodecQuota::new()`。

## API 一覧

### smfdecodeoptions_new

- シグネチャ：`pub const fn new() -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：既定設定（48 kHz / `GeneralSynth` / 最大 32 ボイス / gain 0.85）を構築します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_new)

### smfdecodeoptions_with_sample_rate

- シグネチャ：`pub const fn with_sample_rate(mut self, sample_rate: u32) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：出力サンプルレート（Hz、検証範囲 `8_000..=192_000`）を設定します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_sample_rate)

### smfdecodeoptions_with_timbre_profile

- シグネチャ：`pub const fn with_timbre_profile(mut self, profile: SmfTimbreProfile) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：音色プロファイル（`GeneralSynth` / `ChiptuneNes`）を設定します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_timbre_profile)

### smfdecodeoptions_with_max_voices

- シグネチャ：`pub const fn with_max_voices(mut self, max_voices: usize) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：最大同時発音数（検証範囲 `1..=128`）を設定します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_max_voices)

### smfdecodeoptions_with_master_gain

- シグネチャ：`pub const fn with_master_gain(mut self, master_gain: f32) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：マスターゲインを設定します。有限かつ `>= 0.0` のとき `[0.0, 2.0]` にクランプして反映し、それ以外の値（負数・非有限値）では既存値を維持します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_master_gain)

### smfdecodeoptions_with_quota

- シグネチャ：`pub const fn with_quota(mut self, quota: CodecQuota) -> Self`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：コーデッククォータを設定します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_with_quota)

### smfdecodeoptions_sample_rate

- シグネチャ：`pub const fn sample_rate(&self) -> u32`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：設定済みの出力サンプルレートを返します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_sample_rate)

### smfdecodeoptions_timbre_profile

- シグネチャ：`pub const fn timbre_profile(&self) -> SmfTimbreProfile`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：設定済みの音色プロファイルを返します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_timbre_profile)

### smfdecodeoptions_max_voices

- シグネチャ：`pub const fn max_voices(&self) -> usize`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：設定済みの最大同時発音数を返します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_max_voices)

### smfdecodeoptions_master_gain

- シグネチャ：`pub const fn master_gain(&self) -> f32`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：設定済みのマスターゲインを返します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_master_gain)

### smfdecodeoptions_quota

- シグネチャ：`pub const fn quota(&self) -> CodecQuota`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：設定済みの `CodecQuota` を返します。
- [コード例へ](../../../examples/codec_smf/types/SmfDecodeOptions.md#smfdecodeoptions_quota)

## 関連リンク

- [SmfDecoder](../SmfDecoder.md)
- [SmfRenderHelpers](../SmfRenderHelpers.md)
- [SmfWavExport](../SmfWavExport.md)
