[仕様トップ](../index.md) > ガイド > はじめに

# はじめに（導入・Cargo Features・最小構成・クイックスタート）

`dotrs-audio`（`v0.1.12`）は、`dotrs`（v1.3）を基盤とする外部 `crates.io` 依存ゼロ・`#![no_std]` + `alloc`（Rust Edition 2024、`panic = "abort"`）のクロスプラットフォームオーディオライブラリです。本ガイドでは、`Cargo.toml` の推奨設定、全 Cargo Features の一覧と依存関係、用途別最小構成、および Panic-Free クイックスタートを解説します。

---

## 1. `#![no_std]` プロジェクトでの `Cargo.toml` 構成

`dotrs-audio` は `panic = "abort"` を前提に設計されています。利用側のルート `Cargo.toml` でも以下のプロファイルを推奨します。

```toml
[profile.dev]
panic = "abort"
debug = false

[profile.release]
panic = "abort"
opt-level = "z"
lto = true
codegen-units = 1
strip = "symbols"
```

---

## 2. Cargo Features 一覧（`dotrs-audio` 全 17 定義 ／ `dotrs-audio-codec` 全 14 定義）

| `dotrs-audio` Feature | 有効化される下位 Feature / 依存 | `dotrs-audio-codec` 対応 | 主な有効化対象 |
| :--- | :--- | :--- | :--- |
| `default` | `fs`, `all-codecs`, 個別 `codec-*` 全 12 種 | `default = ["fs", "all-codecs"]` | 全機能構成 |
| `all-codecs` | 個別 `codec-*` 全 12 種 + `dotrs-audio-codec/all-codecs` | `all-codecs` | 全 11 系統コーデック＋Ogg 一括 |
| `codec` | `dep:dotrs-audio-codec` | （常時基盤） | [`AudioDecoder`](../codec/AudioDecoder.md), [`AudioEncoder`](../codec/AudioEncoder.md), [`CodecQuota`](../codec/CodecQuota.md), [`ContainerProbe`](../codec/ContainerProbe.md), G.711 |
| `codec-wav` | `codec`, `dotrs-audio-codec/wav` | `wav` | [`codec_wav`](../codec_wav/index.md)（WAV / RF64 / Wave64 双方向） |
| `codec-aiff` | `codec`, `dotrs-audio-codec/aiff` | `aiff` | [`codec_aiff_au`](../codec_aiff_au/index.md)（AIFF / AIFF-C 双方向・`ima4`） |
| `codec-au` | `codec`, `dotrs-audio-codec/au` | `au` | [`codec_aiff_au`](../codec_aiff_au/index.md)（AU / SND 双方向） |
| `codec-qoa` | `codec`, `dotrs-audio-codec/qoa` | `qoa` | [`codec_qoa`](../codec_qoa/index.md)（QOA v1.1 双方向） |
| `codec-flac` | `codec`, `dotrs-audio-codec/flac` | `flac` | [`codec_flac`](../codec_flac/index.md)（FLAC RFC 9639 可逆双方向） |
| `codec-ogg` | `codec`, `dotrs-audio-codec/ogg` | `ogg` | [`codec_ogg`](../codec_ogg/index.md)（Ogg RFC 3533/5334 Demux/Mux） |
| `codec-vorbis` | `codec`, `codec-ogg`, `dotrs-audio-codec/vorbis` | `vorbis = ["ogg"]` | [`codec_vorbis`](../codec_vorbis/index.md)（Ogg Vorbis I 双方向＋ループタグ） |
| `codec-mp3` | `codec`, `dotrs-audio-codec/mp3` | `mp3` | [`codec_mp3`](../codec_mp3/index.md)（MP3 Layer III デコーダ＋ギャップレス） |
| `codec-opus` | `codec`, `codec-ogg`, `dotrs-audio-codec/opus` | `opus = ["ogg"]` | [`codec_opus`](../codec_opus/index.md)（Opus / Ogg Opus 双方向＋PLC/FEC） |
| `codec-alac` | `codec`, `dotrs-audio-codec/alac` | `alac` | [`codec_alac`](../codec_alac/index.md)（ALAC・CAF・M4A 双方向） |
| `codec-wavpack` | `codec`, `dotrs-audio-codec/wavpack` | `wavpack` | [`codec_wavpack`](../codec_wavpack/index.md)（WavPack `.wv`/`.wvc` 双方向） |
| `codec-smf` | `codec`, `synth`, `dotrs-audio-codec/smf` | `smf = ["dep:dotrs-audio-synth"]` | [`codec_smf`](../codec_smf/index.md)（SMF `.mid`＋内蔵シンセ） |
| `fs` | `dotrs/fs`, `dotrs-audio-core/fs`, `dotrs-audio-codec?/fs` | `fs = ["dotrs/fs"]` | ファイル入出力ヘルパ・`FileReader` / `FileWriter` |
| `synth` | マーカ Feature（`dotrs-audio-synth` は常時リンク） | なし | `codec-smf` 内蔵シンセ連携等で使用 |

> [!NOTE]
> `dotrs-audio-core` の Feature は `default = ["fs"]` / `fs = ["dotrs/fs"]`、`dotrs-audio-synth` は `default = []`、`dotrs-audio-pal` は `default = []` / `cdylib-probe = []`（非リンク監査専用）です。

---

## 3. 用途別最小構成 3 パターン

### パターン 1：アセットレス MML / SE ゲーム最小構成

外部音声デコーダやファイル I/O を一切含めず、[`ChiptuneSynth`](../synth/ChiptuneSynth.md)・[`GeneralSynth`](../synth/GeneralSynth.md)・[`SfxGenerator`](../synth/SfxGenerator.md)・[`AudioMixer`](../mixer/AudioMixer.md)・[`MmlCompiler`](../sequencer/MmlCompiler.md)・出力／録音／デバイス列挙のみを使います。

```toml
[dependencies]
dotrs-audio = { path = "../dotrs-audio/crates/dotrs-audio", default-features = false }
```

### パターン 2：特定コーデック（例：Ogg Vorbis）BGM 再生構成

必要なコーデックだけを有効化することで、バイナリサイズとビルド時間を最小限に保ちます。`codec-vorbis` を指定すると `codec` と `codec-ogg` が自動有効化されます。

```toml
[dependencies]
dotrs-audio = { path = "../dotrs-audio/crates/dotrs-audio", default-features = false, features = ["fs", "codec-vorbis"] }
```

### パターン 3：フルコーデック構成

全 11 系統コーデックと Ogg コンテナ、およびファイル I/O ヘルパを一括有効化します（`default` と同等です）。

```toml
[dependencies]
dotrs-audio = { path = "../dotrs-audio/crates/dotrs-audio", features = ["fs", "all-codecs"] }
```

---

## 4. フラット再公開と機能モジュール

統合ファサード `dotrs_audio` は主要シンボルをルートへフラット再公開するとともに、機能別モジュールも公開しています。

* **ルート再公開（187 固有公開シンボル）：** [`core`](../core/index.md)、[`output`](../output/index.md)、[`capture`](../capture/index.md)、[`device`](../device/index.md)、[`synth`](../synth/index.md)、[`mixer`](../mixer/index.md)、[`sequencer`](../sequencer/index.md) の公開シンボル。
* **コーデック再公開（704 固有公開シンボル、`feature = "codec"`）：** `dotrs_audio::codec::*`（[`codec`](../codec/index.md) および `codec_wav` 〜 `codec_smf`）。
* **機能別モジュール：** `capture`, `codec`, `codec_bridge`, `devices`, `mixer`, `sequencer`, `stream`, `synth`, `synth_bridge`。

---

## 5. Panic-Free クイックスタート

以下は、メモリ出力ターゲットの [`AudioOutputStream`](../output/AudioOutputStream.md) を作成し、[`MmlCompiler`](../sequencer/MmlCompiler.md)（`parse_mml_song_with_quota`）で解析した楽曲を [`ChiptuneSequencer`](../sequencer/ChiptuneSequencer.md) から直接供給する自己完結サンプルです。`unwrap` や直接添字を一切使用していません。

```rust
use dotrs_audio::{
    AudioError, AudioOutputOptions, AudioOutputStream, AudioQuota, ChiptuneSequencer,
    IntoAudioError, OutputTarget, SequencerLoopMode, parse_mml_song_with_quota,
    render_chiptune_sequencer_to_stream,
};

pub fn play_mml_to_memory() -> Result<usize, AudioError> {
    let quota = AudioQuota::new();
    let score = parse_mml_song_with_quota("t120 l8 o4 cdefgab>c", &quota)?;
    let mut seq = ChiptuneSequencer::create(score, 48_000, SequencerLoopMode::OneShot)
        .map_err(IntoAudioError::into_audio_error)?;

    let options = AudioOutputOptions::new()
        .with_sample_rate(48_000)
        .with_channels(2)
        .with_target(OutputTarget::Memory)
        .with_quota(quota);
    let mut stream = AudioOutputStream::create(&options)?;
    render_chiptune_sequencer_to_stream(&mut seq, &mut stream, 512)
}
```

コーデック音声ファイルを出力ストリームへ直接流す手順は [`DecoderStreamBridge`](../codec/DecoderStreamBridge.md)、汎用ポリフォニックシンセの利用は [`GeneralSynth`](../synth/GeneralSynth.md) および [`SynthSequencer`](../sequencer/SynthSequencer.md) を参照してください。

---

## 次のステップ

* [アーキテクチャと安全設計](./architecture-and-safety.md) — 2 ステージ並列 DAG、安全弁 4 点、`0 ULP` 決定論 DSP
* [OS バックエンドと 3 環境実機検証](./backends-and-verification.md) — WASAPI / PulseAudio / ALSA と非リンク監査
* [仕様リファレンストップ](../index.md) ｜ [コード例辞典トップ](../../examples/index.md)
