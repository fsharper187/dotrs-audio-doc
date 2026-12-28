[仕様トップ](../index.md) > codec_smf ｜ [このドメインのコード例一覧へ](../../examples/codec_smf/index.md)

# `codec_smf` ドメイン仕様リファレンス

Standard MIDI File（SMF 1.0 Format 0 / Format 1）の厳密パーサ・シリアライザ、決定論的 128-bit タイムライン構築、VLQ 入出力、外部サウンドフォント不要の内蔵音源によるストリーミングデコーダ・オフラインレンダリング・WAVE 書き出しを提供するドメインです。

- 対象クレート：`dotrs-audio-codec` v0.1.12 / `dotrs-audio` v0.1.12
- ライセンス：`MITNC-1.0 OR Commercial`（デュアルライセンス）
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を自動有効化、ファイル I/O は `fs` 併用）、`dotrs-audio` では `codec-smf`（内部で `codec`・`synth`・`dotrs-audio-codec/smf` を自動有効化、ファイル I/O は `fs` 併用）
- 収録公開シンボル数：47 件（`dotrs-audio-codec` 由来 34 件 ＋ `codec_bridge_smf.rs` 由来 13 件）

> [!IMPORTANT]
> **Feature 依存関係**
> `dotrs-audio-codec` の `smf` Feature は内部で `dep:dotrs-audio-synth` を有効化します。`dotrs-audio` の `codec-smf` Feature は内部で `codec`、`synth`、`dotrs-audio-codec/smf` を一括で有効化します。

## 主役リファレンスページ一覧

| ページ | 主な収録シンボル | 役割 | コード例 |
| :--- | :--- | :--- | :--- |
| [SmfDecoder](./SmfDecoder.md) | `SmfDecoder` | 内蔵音源による SMF ストリーミングデコーダ（常にステレオ 2ch 出力） | [例](../../examples/codec_smf/SmfDecoder.md) |
| [SmfParserAndWriter](./SmfParserAndWriter.md) | `parse_smf_*`, `encode_smf_*`, `write_smf_*`（計 10 関数） | SMF 1.0 パーサ・ライターおよびクォータ統合ブリッジ | [例](../../examples/codec_smf/SmfParserAndWriter.md) |
| [SmfRenderHelpers](./SmfRenderHelpers.md) | `decode_smf_*`, `render_smf_*`, `pump_smf_to_stream`（計 10 関数） | バイト列・ファイルからの一括レンダリングとストリーム供給 | [例](../../examples/codec_smf/SmfRenderHelpers.md) |
| [SmfWavExport](./SmfWavExport.md) | `encode_smf_to_wav_*`, `convert_smf_*_to_wav_file`（計 4 関数） | SMF から WAVE バイト列・ファイルへのオフライン変換 | [例](../../examples/codec_smf/SmfWavExport.md) |
| [SmfTimelineBuilder](./SmfTimelineBuilder.md) | `build_smf_timeline`, `smf_tick_to_frame_single_tempo` | 決定論的 128-bit タイムライン構築と tick 変換 | [例](../../examples/codec_smf/SmfTimelineBuilder.md) |
| [SmfVlqAndConstants](./SmfVlqAndConstants.md) | `read_vlq_u32`, `write_vlq_u32`, `SMF_*` 定数群（計 6 件） | 28-bit VLQ 読み書きと SMF 定数群 | [例](../../examples/codec_smf/SmfVlqAndConstants.md) |

> [!NOTE]
> **補助型ページ（`types/`）について**
> デコードオプション・音色プロファイル・SMF ファイル構造・MIDI イベント・タイムライン型・ループ情報（`SmfDecodeOptions` / `SmfTimbreProfile`、`SmfFile` / `SmfFormat` / `SmfTimeDivision` / `SmfTrack`、`SmfTrackEvent` / `SmfEventKind` / `MidiChannelEvent` / `SmfMetaEvent`、`SmfTimeline` / `ScheduledMidiEvent` / `TimedSmfEvent`、`SmfLoopInfo`）は `types/` サブディレクトリに整理しています。各主役ページ内のリンク先から直接遷移してください。

## 関連ドメイン

- [`codec` ドメイン](../codec/index.md)（`AudioDecoder` / `CodecQuota` / 入出力トレイト・共通型）
- [`core` ドメイン](../core/index.md)（`AudioQuota` / `AudioError` / WAVE 出力）
- [`output` ドメイン](../output/index.md)（`AudioOutputStream`）
- [`synth` ドメイン](../synth/index.md)（内蔵音源エンジン）
