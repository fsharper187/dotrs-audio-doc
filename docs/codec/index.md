[仕様トップ](../index.md) > codec ｜ [このドメインのコード例一覧へ](../../examples/codec/index.md)

# codec

`dotrs-audio` および `dotrs-audio-codec` におけるコーデック共通基盤です。ストリーミングデコーダ・エンコーダトレイト、クォータ防御、コンテナ自動判別・一括復号、出力ストリームへのブリッジ転送、入出力抽象、ITU-T G.711（A-law / μ-law）変換を提供します。

* **ファサード公開パス：** `dotrs_audio::codec`
* **基盤クレート公開パス：** `dotrs_audio_codec`（`edition = "2024"`、`#![no_std]`、`#![forbid(unsafe_code)]`、外部クレート依存ゼロ）
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`default` に含まれます）。`FileReader` / `FileWriter` / `probe_file` / `open_decoder_from_file` / `decode_file_to_f32` / `decode_audio_file_to_f32` は追加で `fs` Feature、`alaw_*` / `mulaw_*` は `any(feature = "codec-aiff", feature = "codec-au", feature = "codec-wav")`（`dotrs-audio-codec` 側は `any(feature = "aiff", feature = "au", feature = "wav")`）が必要です。
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 主役リファレンス一覧

| ページ | 概要 | 収録シンボル数 | コード例 |
| :--- | :--- | ---: | :--- |
| [AudioDecoder](./AudioDecoder.md) | ストリーミング復号トレイト `AudioDecoder` と安全一括復号 `decode_all_*` | 5 | [例](../../examples/codec/AudioDecoder.md) |
| [AudioEncoder](./AudioEncoder.md) | ストリーミング符号化トレイト `AudioEncoder`（無音高速書き込み・確定） | 1 | [例](../../examples/codec/AudioEncoder.md) |
| [CodecQuota](./CodecQuota.md) | 不正ヘッダ・DoS 防御上限設定 `CodecQuota` と `quota_to_codec_quota` | 2 | [例](../../examples/codec/CodecQuota.md) |
| [ContainerProbe](./ContainerProbe.md) | マジック判定・フォーマット解析・自動判別オープン・一括復号 API 群 | 14 | [例](../../examples/codec/ContainerProbe.md) |
| [DecoderStreamBridge](./DecoderStreamBridge.md) | `AudioDecoder` から `AudioOutputStream` へのゼロヒープ転送ブリッジ | 2 | [例](../../examples/codec/DecoderStreamBridge.md) |
| [CodecIoStreams](./CodecIoStreams.md) | `SliceReader` / `VecWriter` / `FileReader` / `FileWriter` 具象入出力型 | 4 | [例](../../examples/codec/CodecIoStreams.md) |
| [G711Codec](./G711Codec.md) | ITU-T G.711 A-law / μ-law の純粋ビット演算 `const fn` 相互変換 | 4 | [例](../../examples/codec/G711Codec.md) |

> [!NOTE]
> 共通トレイト・エラー・メタ情報・列挙型などの補助型ページは一覧表から分離して `types/` 配下に配置しています。
> * [CodecIoTraits](./types/CodecIoTraits.md)（`CodecRead`, `CodecSeek`, `CodecReadSeek`, `CodecWrite`, `CodecWriteSeek`）
> * [CodecError](./types/CodecError.md)（`CodecError`, `CodecErrorKind`, `CodecResult`, `map_codec_error`）
> * [AudioStreamInfo](./types/AudioStreamInfo.md)（`AudioStreamInfo`）
> * [ContainerFormat](./types/ContainerFormat.md)（`ContainerFormat`）
> * [WaveSampleEncoding](./types/WaveSampleEncoding.md)（`WaveSampleEncoding`）
