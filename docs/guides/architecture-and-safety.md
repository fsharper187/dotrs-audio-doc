[仕様トップ](../index.md) > ガイド > アーキテクチャと安全設計

# アーキテクチャと安全設計

`dotrs-audio` は、外部 `crates.io` 依存ゼロ・`#![no_std]` + `alloc`・`edition = "2024"`・`panic = "abort"` のもとで、OS 差異と危険な操作を最小の抽象層へ閉じ込める **Thick Safe Core / Thin PAL** アーキテクチャを採用しています。本ガイドでは、2 ステージ並列 DAG、再生・録音の安全弁各 4 点、3 環境 `0 ULP` 決定論 DSP、およびコード品質規約を解説します。

---

## 1. 2 ステージ並列 DAG（全 5 ライブラリクレート）

上位統合ファサード（`dotrs-audio`）だけが Stage 2 に配置され、下位 4 クレート（Stage 1）は互いに並列ビルド可能な構造です。

```mermaid
flowchart TD
    PAL["dotrs-audio-pal (Stage 1 / OS隔離)"]
    CORE["dotrs-audio-core (Stage 1 / forbid unsafe)"]
    SYNTH["dotrs-audio-synth (Stage 1 / forbid unsafe)"]
    CODEC["dotrs-audio-codec (Stage 1 / forbid unsafe)"]
    FACADE["dotrs-audio (Stage 2 / 統合ファサード / forbid unsafe)"]

    PAL --> FACADE
    CORE --> FACADE
    SYNTH --> FACADE
    CODEC -. "feature: codec" .-> FACADE
    SYNTH -. "optional: smf" .-> CODEC
```

| クレート | ステージ | `#![no_std]` | `unsafe` | 主な責務と公開ドメイン |
| :--- | :---: | :---: | :---: | :--- |
| `dotrs-audio-pal` | Stage 1 | はい | 隔離許可（唯一） | Windows WASAPI、Linux PulseAudio v16 `AF_UNIX` 直結、Linux ALSA 2 段（`dlopen` / `ioctl`）、デバイス列挙、OS 分岐隔離 |
| `dotrs-audio-core` | Stage 1 | はい | `#![forbid(unsafe_code)]` | [`core`](../core/index.md)、[`output`](../output/index.md) オプション群、[`capture`](../capture/index.md) 基盤、[`device`](../device/index.md) 基盤 |
| `dotrs-audio-synth` | Stage 1 | はい | `#![forbid(unsafe_code)]` | [`synth`](../synth/index.md)（2A03 風 5ch・汎用シンセ・SE 8 種）、[`sequencer`](../sequencer/index.md)（MML コンパイラ・Q32.32 駆動） |
| `dotrs-audio-codec` | Stage 1 | はい | `#![forbid(unsafe_code)]` | [`codec`](../codec/index.md) および全 11 系統コーデック＋Ogg（[`codec_wav`](../codec_wav/index.md) 〜 [`codec_smf`](../codec_smf/index.md)） |
| `dotrs-audio` | Stage 2 | はい | `#![forbid(unsafe_code)]` | 全 891 固有公開シンボル再公開、[`AudioOutputStream`](../output/AudioOutputStream.md)、[`AudioCaptureStream`](../capture/AudioCaptureStream.md)、[`AudioMixer`](../mixer/AudioMixer.md)、各種ブリッジ |

---

## 2. `unsafe` と OS 分岐の完全隔離（Thick Safe Core / Thin PAL）

* **`dotrs-audio-pal` 以外の全クレートに `#![forbid(unsafe_code)]` を強制**しています（`dotrs-audio-core`, `dotrs-audio-synth`, `dotrs-audio-codec`, `dotrs-audio`, テストスイート、テストランナー、`link-probe` すべて）。
* OS 条件分岐属性（Windows / Linux 判定）も `dotrs-audio-pal` 内部へ完全に閉じ込めており、利用側アプリケーションコードは 2 層オプション API（[`AudioOutputOptions`](../output/AudioOutputOptions.md) / [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md)）を通じて全 OS で単一ソースコードのままビルドできます。
* `dotrs_audio` が `dotrs-audio-pal` から再公開するのは [`BackendCapabilities`](../output/BackendCapabilities.md) の `is_*_output_implemented` 4 関数のみに限定しています。

---

## 3. オーディオ安全弁 4 点（再生系・録音系）

### 3.1 再生ストリームの安全弁 4 点（[`AudioOutputStream`](../output/AudioOutputStream.md)）

1. **安全弁 1（サンプルレート変換・チャンネル変換）：** 64-bit Q32.32 固定小数点位相と事前確保履歴フレームを持つ [`StreamingResampler`](../core/StreamingResampler.md) により、アプリ側とデバイス側のレート不一致やチャンネル構成差を決定論的・ヒープ確保ゼロで吸収します。
2. **安全弁 2（アンダーラン時の脱クリック減衰）：** [`DeclickAttenuator`](../core/DeclickAttenuator.md) がリングバッファ枯渇時に直近フレーム振幅から `+0.0` へ線形フェードアウトさせ、ポップノイズを防止します。
3. **安全弁 3（異常値サニタイズ）：** [`SampleSanitizer`](../core/SampleSanitizer.md)（`sanitize_sample_f32` / `sanitize_samples_f32`）が `NaN` / `±Inf` / `-0.0` を `+0.0` へ正規化し、`[-1.0, 1.0]` にクランプします。
4. **安全弁 4（デバイス不在・切断時の安全退避と再接続）：** [`DeviceFallbackPolicy`](../output/AudioOutputOptions.md) および [`ReconnectPolicy`](../device/ReconnectPolicy.md) に基づき、デバイス不在時の Null 退避または切断後の再接続を安全に実行します。

### 3.2 録音ストリームの安全弁 4 点（[`AudioCaptureStream`](../capture/AudioCaptureStream.md)）

1. **安全弁 1（デバイス→アプリ変換）：** `CaptureResampler` と `map_frame_channels` による Q32.32 リサンプリングとチャンネル変換。
2. **安全弁 2（オーバーラン時の脱クリック減衰）：** `CaptureOverrunDeclicker` によるドロップ発生時の滑らかな減衰処理。
3. **安全弁 3（入力ゲイン検証とサニタイズ）：** 入力ゲイン上限検証と `NaN` / `±Inf` / `-0.0` 正規化およびクランプ。
4. **安全弁 4（録音デバイス不在・切断退避）：** [`AudioCaptureOptions`](../capture/AudioCaptureOptions.md) と [`ReconnectPolicy`](../device/ReconnectPolicy.md) による無音退避・再接続。

---

## 4. 3 環境 `0 ULP` 決定論 DSP

Windows MSVC・Linux Debian (`glibc`)・Linux Alpine (`musl`) の全 3 環境でビット完全一致（`0 ULP` 誤差）の波形生成・デコード・エンコード結果を得るため、以下を徹底しています。

* 浮動小数点初等関数および FMA 演算にはプラットフォームの `libm` ではなく `dotrs::System::MathF`（Pure Safe Rust 決定論実装）を使用します。
* G.711 圧伸、QOA v1.1 4-tap Sign-Sign LMS、AIFF 80-bit IEEE 拡張浮動小数点変換、FLAC `STREAMINFO` MD5、WavPack `log2`/`exp2`/重み演算、SMF タイムライン tick 変換などは純粋整数演算で実装しています。
* [`PcmRingBuffer`](../core/PcmRingBuffer.md) および `CaptureRingBuffer` はアトミック操作のみのロックフリー SPSC（Single-Producer Single-Consumer）構造であり、オーディオコールバック／ワーカースレッドからのヒープ確保やミューテックス待機を排除しています。

---

## 5. Panic-Free・添字ゼロ・命名・公開整列規約

`dotrs-audio` は `panic = "abort"` を前提としているため、1 回のパニックがプロセス全体の即終了に直結します。ライブラリ本体・テストランナー・ドキュメントコード例すべてで以下を機械監査しています。

| 規約項目 | 内容 |
| :--- | :--- |
| パニック誘発呼び出し禁止 | `unwrap` / `expect` / `panic!` / `todo!` / `unimplemented!` / `unreachable!` / `assert!` / `assert_eq!` / `assert_ne!` を 0 件化 |
| 直接添字・範囲スライス禁止 | `buf[i]`、`&buf[a..b]`、`split_at` / `split_at_mut` を 0 件化し、`.get()` / `.get_mut()` / `.chunks_exact()` / イテレータ / パターン分解を使用 |
| 失敗し得る生成の命名規約 | 失敗しない生成は `new(引数) -> Self`、クォータ検証・解析・I/O 等で失敗し得る生成は `create(引数) -> Result<Self, E>`（または `open*` / `parse*`）に統一（[`AudioError`](../core/types/AudioError.md) / [`CodecQuota`](../codec/CodecQuota.md) / [`AudioQuota`](../core/AudioQuota.md)） |
| 整数オーバーフロー・ゼロ除算防御 | `checked_*` / `saturating_*` / 事前分母ゼロ検査を徹底 |
| 公開宣言の昇順整列 | 各クレートの `lib.rs` は `pub use` 群（昇順）を先に置き、その後に `pub mod` 群（昇順）を配置 |
| 1 ファイル行数上限 | 全 `.rs` ファイルを `rustfmt` 適用後 800 行以下（目安 600 行以下）に維持 |
| ライセンスと機密保護 | `MITNC-1.0 OR Commercial` デュアルライセンス。UTF-8（BOM なし）・LF 改行・禁止語ゼロ・個人パスゼロ |
