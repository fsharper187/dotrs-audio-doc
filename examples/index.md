# `dotrs-audio` コード例辞典

[リポジトリトップへ戻る](../README.md) ｜ [仕様リファレンストップへ](../docs/index.md)

`dotrs-audio`（`v0.1.12`・全 19 ドメイン・891 固有公開シンボル）に対応する実践コード例辞典です。すべての Rust コード例は、`unwrap` / `expect` / `panic!` / `assert!` / `split_at` / 直接添字 / 範囲スライス / `unsafe` / OS 条件分岐を使わない **Panic-Free ＆ 添字ゼロ規約** で記述しています。

## 関連ガイド（仕様リファレンス内）

* [はじめに（導入・Cargo Features・最小構成・クイックスタート）](../docs/guides/getting-started.md)
* [アーキテクチャと安全設計（2 ステージ DAG・安全弁 4 点・0 ULP 決定論）](../docs/guides/architecture-and-safety.md)
* [OS バックエンドと 3 環境実機検証（WASAPI・PulseAudio・ALSA・非リンク監査）](../docs/guides/backends-and-verification.md)

## ドメイン別コード例一覧（全 19 ドメイン・891 固有公開シンボル）

| ドメイン | 仕様リファレンス | コード例ページ | 必要な Cargo Feature | 公開シンボル数 | 収録機能概要 |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `core` | [仕様](../docs/core/index.md) | [core](./core/index.md) | なし（WAV ファイル書出しは `fs`） | 20 | `PcmFormat`, `PcmRingBuffer`, `AudioQuota`, `StreamingResampler`, `DeclickAttenuator`, `sanitize_*`, 最小 WAV 出力, `AudioError*`, `IntoAudioError` |
| `output` | [仕様](../docs/output/index.md) | [output](./output/index.md) | なし（常時有効） | 16 | `AudioOutputStream`, 2 層 `AudioOutputOptions`, `WindowsOutputOptions`, `LinuxOutputOptions`, バックエンド実装照会 `is_*_output_implemented`, `ActiveBackend`, `StreamState` |
| `capture` | [仕様](../docs/capture/index.md) | [capture](./capture/index.md) | なし（常時有効） | 11 | `AudioCaptureStream`, 2 層 `AudioCaptureOptions`, `CaptureRingBuffer`, `CaptureResampler`, `CaptureOverrunDeclicker`, 録音モード・オプション型群 |
| `device` | [仕様](../docs/device/index.md) | [device](./device/index.md) | なし（常時有効） | 14 | 入出力デバイス列挙 7 関数, `AudioDeviceInfo`, `AudioDeviceId`, `DeviceSelector`, `ReconnectPolicy`, `ReconnectMode`, `VirtualDeviceBus` |
| `synth` | [仕様](../docs/synth/index.md) | [synth](./synth/index.md) | なし（WAV ファイル書出しは `fs`） | 66 | 2A03 風 5ch `ChiptuneSynth`, 汎用 6 波形 `SynthOscillator`, `AdsrEnvelope`, `Lfo`, `BiquadFilter`, `GeneralSynth`, `SynthVoice`, `SynthPatch`, SE 8 種 `SfxGenerator`, シンセ/SE WAV 出力 |
| `mixer` | [仕様](../docs/mixer/index.md) | [mixer](./mixer/index.md) | なし（WAV ファイル書出しは `fs`） | 24 | 4 バス `AudioMixer`, `AudioMixerOptions`, Lock-Free SPSC `MixerCommandQueue`/`MixerCommandSender`, `PcmClip`, `LoopMode`/`LoopRange`, `MasterLimiter`, `SoftClipMode`, ボイスハンドル・スチール方針・WAV 出力 |
| `sequencer` | [仕様](../docs/sequencer/index.md) | [sequencer](./sequencer/index.md) | なし（WAV ファイル書出しは `fs`） | 36 | `ChiptuneSequencer`, `SynthSequencer`, `SongScore`, `SongBuilder`/`TrackBuilder`, MML コンパイラ, `SequencerQuota`, `MmlParseError*`, ストリーム直送・MML WAV 出力 |
| `codec` | [仕様](../docs/codec/index.md) | [codec](./codec/index.md) | `codec`（ファイル I/O は `fs`） | 44 | `AudioDecoder`, `AudioEncoder`, `CodecQuota`, `probe_container`/`open_decoder*`, `pump_decoder_to_stream`/`fill_stream_from_decoder`, `SliceReader`/`VecWriter`/`FileReader`/`FileWriter`, G.711 A-law/μ-law, `CodecError*`, `AudioStreamInfo`, `ContainerFormat` |
| `codec_wav` | [仕様](../docs/codec_wav/index.md) | [codec_wav](./codec_wav/index.md) | `codec-wav`（型 4 件は `codec` 常時、ファイルは `fs`） | 19 | WAV / RF64 (BW64) / Wave64 双方向 `WavDecoder`/`WavEncoder`, `WavEncodeOptions`, `WavContainerMode`, `GUID_W64_*`, LPCM/Float/G.711/IMA・MS ADPCM 入出力ヘルパ |
| `codec_aiff_au` | [仕様](../docs/codec_aiff_au/index.md) | [codec_aiff_au](./codec_aiff_au/index.md) | `codec-aiff` / `codec-au`（型 3 件は `codec` 常時、ファイルは `fs`） | 39 | AIFF / AIFF-C（`AiffDecoder`/`AiffEncoder`・純粋整数 80-bit IEEE 変換・`ima4`）および AU / SND（`AuDecoder`/`AuEncoder`・標準 8 符号化）双方向入出力 |
| `codec_qoa` | [仕様](../docs/codec_qoa/index.md) | [codec_qoa](./codec_qoa/index.md) | `codec-qoa`（ファイル出力は `fs`） | 41 | QOA v1.1 純粋整数 4-tap Sign-Sign LMS 双方向 `QoaDecoder`/`QoaEncoder`, `QoaEncodeOptions`, `QoaFrameHeader`/`QoaLms`, スライス量子化・テーブル定数・入出力ヘルパ |
| `codec_flac` | [仕様](../docs/codec_flac/index.md) | [codec_flac](./codec_flac/index.md) | `codec-flac`（ファイル I/O は `fs`） | 51 | FLAC (RFC 9639) 可逆 `FlacDecoder`/`FlacEncoder`, 生 `i32` 真値入出力, Level 0〜8, `SEEKTABLE`/`VORBIS_COMMENT`, `FlacMd5`, CRC-8/CRC-16 |
| `codec_ogg` | [仕様](../docs/codec_ogg/index.md) | [codec_ogg](./codec_ogg/index.md) | `codec-ogg`（ファイル I/O は `fs`） | 45 | Ogg (RFC 3533/5334) `OggDemuxer`/`OggMuxer`/`OggSyncReader`, `OggBosInfo`, `OggPacket`, `OggPage*`, 直接 MSB-first CRC-32, Granule 二分探索シーク |
| `codec_vorbis` | [仕様](../docs/codec_vorbis/index.md) | [codec_vorbis](./codec_vorbis/index.md) | `codec-vorbis`（`codec-ogg` 自動有効、ファイルは `fs`） | 97 | Ogg Vorbis I 双方向 `VorbisDecoder`/`VorbisEncoder`/`OggVorbisEncoder`, `VorbisBitReader`/`VorbisBitWriter`, 0 ULP MDCT/IMDCT, Floor 0/1, Residue, `VorbisLoopInfo` ゲームループタグ |
| `codec_mp3` | [仕様](../docs/codec_mp3/index.md) | [codec_mp3](./codec_mp3/index.md) | `codec-mp3`（ファイル I/O は `fs`） | 80 | MP3 (Layer III 全 9 レート) `Mp3Decoder`, ID3v2/v1/APEv2 スキップ, `Mp3GaplessInfo`（`iTunSMPB`/Xing/LAME/VBRI・遅延 529 補正）, `Mp3BitReservoir`, 0 ULP ポリフェーズ合成・テーブル |
| `codec_opus` | [仕様](../docs/codec_opus/index.md) | [codec_opus](./codec_opus/index.md) | `codec-opus`（`codec-ogg` 自動有効、ファイルは `fs`） | 75 | Opus / Ogg Opus (RFC 6716/8251/7845) `OpusDecoder`/`OggOpusEncoder`/`OpusPacket{Decoder,Encoder}`/`OpusMultistream{Decoder,Encoder}`, SILK/CELT/Hybrid, PLC/FEC, `OpusHead`/`OpusTags`/`OpusLoopInfo`, レンジコーダ・DSP |
| `codec_alac` | [仕様](../docs/codec_alac/index.md) | [codec_alac](./codec_alac/index.md) | `codec-alac`（ファイル I/O は `fs`） | 106 | ALAC（`AlacPacket{Decoder,Encoder}`・`AlacConfig`）＋ Apple CAF（`Caf{Decoder,Encoder}`）＋ ISO BMFF / M4A（`M4a{Decoder,Encoder}`・複数 `trak` 抽出・64-bit `co64` 自動昇格） |
| `codec_wavpack` | [仕様](../docs/codec_wavpack/index.md) | [codec_wavpack](./codec_wavpack/index.md) | `codec-wavpack`（ファイル I/O は `fs`） | 60 | WavPack (`.wv`/`.wvc`) 可逆・ハイブリッド `WavPackDecoder`/`WavPackCorrectionDecoder`/`WavPackEncoder`/`WavPackHybridPairEncoder`, 32-bit int/float `.wvx`, CRC, 補正ペア入出力 |
| `codec_smf` | [仕様](../docs/codec_smf/index.md) | [codec_smf](./codec_smf/index.md) | `codec-smf`（`codec` + `synth` 自動有効、ファイルは `fs`） | 47 | SMF (`.mid` Format 0/1) パーサ/ライター＋外部 `.sf2` 不要内蔵シンセ `SmfDecoder`（`GeneralSynth` / `ChiptuneNes`）, `SmfTimeline`, `SmfLoopInfo`, VLQ, WAV 直接書き出し |

> [!NOTE]
> 各コード例ページ内の `## <anchor>` 見出しは、対応する `docs/` ページの `### <anchor>` と 1 対 1 で対応しています（純粋データ型ページは `## basic_usage`）。
