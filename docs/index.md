# `dotrs-audio` 仕様リファレンス

[リポジトリトップへ戻る](../README.md) ｜ [コード例辞典トップへ](../examples/index.md)

`dotrs-audio`（`v0.1.12`・全 5 ライブラリクレート・全 19 ドメイン・891 固有公開シンボル・外部 `crates.io` 依存ゼロ・`#![no_std]` + `alloc`・Panic-Free）の公式日本語仕様リファレンスです。各ドメイン目次には利用者が機能を探す主役ページを掲載し、オプション型・列挙型・エラー型等の補助型ページは各主役ページ内のリンク先（`types/`）に整理しています。

## 導入・設計ガイド

| ガイド | 内容 |
| :--- | :--- |
| [はじめに](./guides/getting-started.md) | `#![no_std]` での `Cargo.toml` 設定、`dotrs-audio` 全 17 種・`dotrs-audio-codec` 全 14 種 Cargo Features、用途別最小構成 3 パターン、Panic-Free クイックスタート |
| [アーキテクチャと安全設計](./guides/architecture-and-safety.md) | 2 ステージ並列 DAG、PAL 隔離、再生・録音安全弁各 4 点、3 環境 `0 ULP` 決定論 DSP、Panic-Free・添字ゼロ・`new` vs `create` 規約 |
| [OS バックエンドと 3 環境実機検証](./guides/backends-and-verification.md) | WASAPI（Shared/Exclusive・Loopback）、PulseAudio v16 `AF_UNIX` 直結、ALSA 2 段（`dlopen` / `ioctl`）、3 環境 3 フェーズ計測と禁止 8 ライブラリ非リンク監査 |

## ドメイン一覧（全 19 ドメイン・891 固有公開シンボル）

| ドメイン | リンク | 正規 Rust パス | 必要な Cargo Feature | 公開シンボル数 | 収録機能概要 |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `core` | [core](./core/index.md) | `dotrs_audio::*`（`dotrs-audio-core`） | なし（WAV ファイル書出しは `fs`） | 20 | `PcmFormat`, `PcmRingBuffer`, `AudioQuota`, `StreamingResampler`, `DeclickAttenuator`, `sanitize_*`, 最小 WAV 出力, `AudioError*`, `IntoAudioError` |
| `output` | [output](./output/index.md) | `dotrs_audio::*` / `dotrs_audio::stream::*` | なし（常時有効） | 16 | `AudioOutputStream`, 2 層 `AudioOutputOptions`, `WindowsOutputOptions`, `LinuxOutputOptions`, バックエンド実装照会 `is_*_output_implemented`, `ActiveBackend`, `StreamState` |
| `capture` | [capture](./capture/index.md) | `dotrs_audio::*` / `dotrs_audio::capture::*` | なし（常時有効） | 11 | `AudioCaptureStream`, 2 層 `AudioCaptureOptions`, `CaptureRingBuffer`, `CaptureResampler`, `CaptureOverrunDeclicker`, 録音モード・オプション型群 |
| `device` | [device](./device/index.md) | `dotrs_audio::*` / `dotrs_audio::devices::*` | なし（常時有効） | 14 | 入出力デバイス列挙 7 関数, `AudioDeviceInfo`, `AudioDeviceId`, `DeviceSelector`, `ReconnectPolicy`, `ReconnectMode`, `VirtualDeviceBus` |
| `synth` | [synth](./synth/index.md) | `dotrs_audio::*` / `dotrs_audio::synth::*` | なし（WAV ファイル書出しは `fs`） | 66 | 2A03 風 5ch `ChiptuneSynth`（Pulse/Triangle/Noise/DPCM）, 汎用 6 波形 `SynthOscillator`, `AdsrEnvelope`, `Lfo`, `BiquadFilter`, `GeneralSynth`, `SynthVoice`, `SynthPatch`, SE 8 種 `SfxGenerator`, シンセ/SE WAV 出力 |
| `mixer` | [mixer](./mixer/index.md) | `dotrs_audio::*` / `dotrs_audio::mixer::*` | なし（WAV ファイル書出しは `fs`） | 24 | 4 バス `AudioMixer`, `AudioMixerOptions`, Lock-Free SPSC `MixerCommandQueue`/`MixerCommandSender`, `PcmClip`, `LoopMode`/`LoopRange`, `MasterLimiter`, `SoftClipMode`, ボイスハンドル・スチール方針・WAV 出力 |
| `sequencer` | [sequencer](./sequencer/index.md) | `dotrs_audio::*` / `dotrs_audio::sequencer::*` | なし（WAV ファイル書出しは `fs`） | 36 | `ChiptuneSequencer`, `SynthSequencer`, `SongScore`, `SongBuilder`/`TrackBuilder`, MML コンパイラ, `SequencerQuota`, `MmlParseError*`, ストリーム直送・MML WAV 出力 |
| `codec` | [codec](./codec/index.md) | `dotrs_audio::codec::*` | `codec`（ファイル I/O は `fs`） | 44 | `AudioDecoder`, `AudioEncoder`, `CodecQuota`, `probe_container`/`open_decoder*`, `pump_decoder_to_stream`/`fill_stream_from_decoder`, `SliceReader`/`VecWriter`/`FileReader`/`FileWriter`, G.711 A-law/μ-law, `CodecError*`, `AudioStreamInfo`, `ContainerFormat` |
| `codec_wav` | [codec_wav](./codec_wav/index.md) | `dotrs_audio::codec::*` | `codec-wav`（型 4 件は `codec` 常時、ファイルは `fs`） | 19 | WAV / RF64 (BW64) / Wave64 双方向 `WavDecoder`/`WavEncoder`, `WavEncodeOptions`, `WavContainerMode`, `GUID_W64_*`, LPCM/Float/G.711/IMA・MS ADPCM 入出力ヘルパ |
| `codec_aiff_au` | [codec_aiff_au](./codec_aiff_au/index.md) | `dotrs_audio::codec::*` | `codec-aiff` / `codec-au`（型 3 件は `codec` 常時、ファイルは `fs`） | 39 | AIFF / AIFF-C（`AiffDecoder`/`AiffEncoder`・純粋整数 80-bit IEEE 変換・`ima4`）および AU / SND（`AuDecoder`/`AuEncoder`・標準 8 符号化）双方向入出力 |
| `codec_qoa` | [codec_qoa](./codec_qoa/index.md) | `dotrs_audio::codec::*` | `codec-qoa`（ファイル出力は `fs`） | 41 | QOA v1.1 純粋整数 4-tap Sign-Sign LMS 双方向 `QoaDecoder`/`QoaEncoder`, `QoaEncodeOptions`, `QoaFrameHeader`/`QoaLms`, スライス量子化・テーブル定数・入出力ヘルパ |
| `codec_flac` | [codec_flac](./codec_flac/index.md) | `dotrs_audio::codec::*` | `codec-flac`（ファイル I/O は `fs`） | 51 | FLAC (RFC 9639) 可逆 `FlacDecoder`/`FlacEncoder`, 生 `i32` 真値入出力, Level 0〜8, `SEEKTABLE`/`VORBIS_COMMENT`, `FlacMd5`, CRC-8/CRC-16 |
| `codec_ogg` | [codec_ogg](./codec_ogg/index.md) | `dotrs_audio::codec::*` | `codec-ogg`（ファイル I/O は `fs`） | 45 | Ogg (RFC 3533/5334) `OggDemuxer`/`OggMuxer`/`OggSyncReader`, `OggBosInfo`, `OggPacket`, `OggPage*`, 直接 MSB-first CRC-32, Granule 二分探索シーク |
| `codec_vorbis` | [codec_vorbis](./codec_vorbis/index.md) | `dotrs_audio::codec::*` | `codec-vorbis`（`codec-ogg` 自動有効、ファイルは `fs`） | 97 | Ogg Vorbis I 双方向 `VorbisDecoder`/`VorbisEncoder`/`OggVorbisEncoder`, `VorbisBitReader`/`VorbisBitWriter`, 0 ULP MDCT/IMDCT, Floor 0/1, Residue, `VorbisLoopInfo` ゲームループタグ |
| `codec_mp3` | [codec_mp3](./codec_mp3/index.md) | `dotrs_audio::codec::*` | `codec-mp3`（ファイル I/O は `fs`） | 80 | MP3 (Layer III 全 9 レート) `Mp3Decoder`, ID3v2/v1/APEv2 スキップ, `Mp3GaplessInfo`（`iTunSMPB`/Xing/LAME/VBRI・遅延 529 補正）, `Mp3BitReservoir`, 0 ULP ポリフェーズ合成・テーブル |
| `codec_opus` | [codec_opus](./codec_opus/index.md) | `dotrs_audio::codec::*` | `codec-opus`（`codec-ogg` 自動有効、ファイルは `fs`） | 75 | Opus / Ogg Opus (RFC 6716/8251/7845) `OpusDecoder`/`OggOpusEncoder`/`OpusPacket{Decoder,Encoder}`/`OpusMultistream{Decoder,Encoder}`, SILK/CELT/Hybrid, PLC/FEC, `OpusHead`/`OpusTags`/`OpusLoopInfo`, レンジコーダ・DSP |
| `codec_alac` | [codec_alac](./codec_alac/index.md) | `dotrs_audio::codec::*` | `codec-alac`（ファイル I/O は `fs`） | 106 | ALAC（`AlacPacket{Decoder,Encoder}`・`AlacConfig`）＋ Apple CAF（`Caf{Decoder,Encoder}`）＋ ISO BMFF / M4A（`M4a{Decoder,Encoder}`・複数 `trak` 抽出・64-bit `co64` 自動昇格） |
| `codec_wavpack` | [codec_wavpack](./codec_wavpack/index.md) | `dotrs_audio::codec::*` | `codec-wavpack`（ファイル I/O は `fs`） | 60 | WavPack (`.wv`/`.wvc`) 可逆・ハイブリッド `WavPackDecoder`/`WavPackCorrectionDecoder`/`WavPackEncoder`/`WavPackHybridPairEncoder`, 32-bit int/float `.wvx`, CRC, 補正ペア入出力 |
| `codec_smf` | [codec_smf](./codec_smf/index.md) | `dotrs_audio::codec::*` | `codec-smf`（`codec` + `synth` 自動有効、ファイルは `fs`） | 47 | SMF (`.mid` Format 0/1) パーサ/ライター＋外部 `.sf2` 不要内蔵シンセ `SmfDecoder`（`GeneralSynth` / `ChiptuneNes`）, `SmfTimeline`, `SmfLoopInfo`, VLQ, WAV 直接書き出し |

> [!NOTE]
> **公開シンボル合計とライセンス**
> * `dotrs_audio` ルート公開 **187 件** ＋ `dotrs_audio::codec` 公開 **704 件** ＝ 計 **891 固有公開シンボル**（重複 0 件）。
> * `dotrs-audio` および本ドキュメントは **`MITNC-1.0 OR Commercial`** デュアルライセンスです。詳細は [LICENSE](../LICENSE) を参照してください。
