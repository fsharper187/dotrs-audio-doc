[仕様トップ](../index.md) > codec_wav ｜ [このドメインのコード例一覧へ](../../examples/codec_wav/index.md)

# codec_wav

WAV（RIFF）、RF64 / BW64、Sony Wave64（`.w64`）コンテナの統合ストリーミングデコーダ・エンコーダ、エンコードオプション、および一括符号化・ファイル書き出しヘルパ群を提供します。

* **ファサード公開パス：** `dotrs_audio::codec`（共通基盤は [codec ドメイン](../codec/index.md)）
* **基盤クレート公開パス：** `dotrs_audio_codec`（`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`、外部クレート依存ゼロ）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 主役リファレンス一覧

| ページ | 概要 | 収録シンボル数 | コード例 |
| :--- | :--- | ---: | :--- |
| [WavDecoder](./WavDecoder.md) | WAV / RF64 / BW64 / Wave64 統合ストリーミングデコーダ | 1 | [例](../../examples/codec_wav/WavDecoder.md) |
| [WavEncoder](./WavEncoder.md) | WAV / RF64 / AutoRf64 / Wave64 エンコーダと ADPCM 既定定数 | 4 | [例](../../examples/codec_wav/WavEncoder.md) |
| [WavEncodeOptions](./WavEncodeOptions.md) | WAV 系エンコード設定ビルダー `WavEncodeOptions` | 1 | [例](../../examples/codec_wav/WavEncodeOptions.md) |
| [WavHelpers](./WavHelpers.md) | バイト列一括符号化・ファイル書き出し・ブリッジ関数群 | 10 | [例](../../examples/codec_wav/WavHelpers.md) |

> [!NOTE]
> 補助型・定数ページは一覧表から分離して `types/` 配下に配置しています。
> * [WavContainerMode](./types/WavContainerMode.md)（`WavContainerMode`）
> * [Wave64Guids](./types/Wave64Guids.md)（`GUID_W64_RIFF`, `GUID_W64_WAVE`）
>
> また、`WavEncodeOptions`・`WavContainerMode`・`GUID_W64_RIFF`・`GUID_W64_WAVE` の 4 シンボルは **`dotrs-audio` の `feature = "codec"` のみで常時公開**されます（`codec-wav` / `wav` Feature は不要です）。`WavDecoder`・`WavEncoder`・ADPCM 既定定数・一括ヘルパは `codec-wav`（`dotrs-audio-codec` では `wav`）、`write_wav_file_*` は加えて `fs` Feature が必要です。
