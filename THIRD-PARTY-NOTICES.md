# THIRD-PARTY-NOTICES

## Clean-Room Implementation Statement / クリーンルーム実装声明

`dotrs-audio-doc` is the official Japanese documentation and code-example repository for `dotrs-audio` (`v0.1.12`), an independent, clean-room, Pure Safe Rust (`#![no_std]` with `alloc`, zero external `crates.io` dependencies) audio library built on top of the local `dotrs` standard library.

* No external `crates.io` packages are used anywhere in the `dotrs-audio` workspace.
* No GPL, LGPL, AGPL, or MPL licensed code has been referenced, copied, or included in `dotrs-audio` or its documentation.
* Both `dotrs-audio` and `dotrs-audio-doc` are dual-licensed under `MITNC-1.0 OR Commercial`. See [LICENSE](./LICENSE), [LICENSE-MITNC](./LICENSE-MITNC), and [LICENSE-COMMERCIAL](./LICENSE-COMMERCIAL).

`dotrs-audio-doc` は、ローカルの `dotrs` 標準ライブラリを基盤とし、外部 `crates.io` 依存ゼロ・`#![no_std]` + `alloc` で新規に書き起こしたクリーンルーム実装 `dotrs-audio`（`v0.1.12`）の公式日本語ドキュメントおよびコード例集リポジトリです。GPL / LGPL / AGPL / MPL 等のコピーレフト・制限付きライセンスに属するコードの参照および混入は一切ありません。

## Public Specifications Referenced / 参照した公開標準仕様サマリ

以下は `dotrs-audio` 本体（`THIRD-PARTY-NOTICES.md`）が参照・準拠した公開標準仕様および MIT 互換参照設計の要約一覧です。各仕様の完全な英文・和文通知は `dotrs-audio` リポジトリ直下の `THIRD-PARTY-NOTICES.md` を正本として参照してください。

### コンテナ・PCM・ADPCM・ロスレス規格

* **RIFF WAVE Multimedia Programming Interface and Data Specifications 1.0**（IBM / Microsoft）および **IETF RFC 2361**（*WAVE and AVI Codec Registries*）— `WAVE_FORMAT_PCM` (`0x0001`), `WAVE_FORMAT_ADPCM` (`0x0002`), `WAVE_FORMAT_IEEE_FLOAT` (`0x0003`), `WAVE_FORMAT_ALAW` (`0x0006`), `WAVE_FORMAT_MULAW` (`0x0007`), `WAVE_FORMAT_DVI_ADPCM` (`0x0011`), `WAVE_FORMAT_EXTENSIBLE` (`0xFFFE`)。
* **EBU Tech 3306 (RF64) & ITU-R BS.2088 (BW64)** — 64-bit RIFF コンテナ拡張、`ds64` チャンクおよび 4 GiB 超ストリーム向け昇格仕様。
* **Sony Wave64 (`.w64`) Public Format Specification** — 16 バイト GUID チャンク識別子、ヘッダ込み 64-bit サイズ、8 バイト境界パディング。
* **IMA Digital Audio Technical Standard & Microsoft ADPCM Public Specification** — 4-bit ブロック ADPCM フレーミング、IMA 89 エントリステップ表および MS ADPCM 7 組予測係数。
* **ITU-T Recommendation G.711** — A-law（偶数ビット反転 `0x55`）および μ-law（バイアス `0x84`）8-bit 圧伸符号化。
* **EA IFF-85 & Apple AIFF v1.3 / AIFF-C Public Format Specifications** — ビッグエンディアン `FORM` (`AIFF` / `AIFC`)、80-bit IEEE 754 拡張浮動小数点サンプルレート、非圧縮・Float・G.711・QuickTime `ima4`。
* **Sun Microsystems / NeXT Audio File Format (`.au` / `.snd`) Public Specification** — 24 バイトビッグエンディアンヘッダおよび標準 8 符号化（`1`〜`7`, `27`）。
* **IETF RFC 9639**（*Free Lossless Audio Codec (FLAC)*）および **IETF RFC 1321**（*MD5 Message-Digest Algorithm*）— `STREAMINFO` / `SEEKTABLE` / `VORBIS_COMMENT` / `PADDING`、CRC-8/CRC-16、LPC/FIXED、Rice/Rice2、`STREAMINFO.md5_signature` 整合性検証。
* **Quite OK Audio Format (QOA) Specification Version 1.1**（Dominic Szablewski, MIT License 参照設計）— 4-tap Sign-Sign LMS 純粋整数符号化。
  * Reference Notice: `Copyright (c) 2023, Dominic Szablewski - https://phoboslab.org`
  * License: MIT License（`dotrs-audio` の `THIRD-PARTY-NOTICES.md` に全文収録）。
* **Apple Lossless Audio Codec (ALAC) Public Specification**（Apache License 2.0 公開文書）、**Apple Core Audio Format Specification 1.0 (`.caf`)**、**ISO/IEC 14496-12 (ISOBMFF / `.m4a`)** — `ALACSpecificConfig`、`caff` チャンク、32-bit/64-bit `largesize` ボックスおよび `co64` 自動昇格。
* **WavPack 4/5 Public Block & Sub-block Format Specification**（David Bryant, BSD-3-Clause 公開形式文書）— `wvpk` ブロック、可逆・ハイブリッド `.wvc` 補正ストリーム、32-bit int/float `.wvx`。

### コンテナ・非可逆圧縮・タグ・シーケンス規格

* **IETF RFC 3533 / RFC 5334** — Ogg カプセル化形式、直接 MSB-first CRC-32（多項式 `0x04C11DB7`）、Granule 二分探索シーク。
* **Xiph.Org Foundation — Vorbis I Specification** — クリーンルーム双方向エンコーダ／デコーダ、MDCT/IMDCT、Floor 0/1、Residue 0/1/2、ゲームループタグ（`LOOPSTART` / `LOOPLENGTH` / `LOOPEND`）。
* **IETF RFC 6716 / RFC 8251 / RFC 7845** — Opus / Ogg Opus 双方向実装、SILK/CELT/Hybrid、PLC/FEC、`OpusHead` / `OpusTags`、80 ms プリロールシーク。
* **ISO/IEC 11172-3 / ISO/IEC 13818-3 / MPEG-2.5 Layer III** — 全 9 サンプルレート MP3 デコーダ、Annex B Table B.7 Huffman 木構造・Table B.3 合成窓（パブリックドメイン CC0-1.0 標準テーブル構造と交差検証済み）。
* **ID3v1 / ID3v1+ / ID3v2.2 / ID3v2.3 / ID3v2.4 (`iTunSMPB`) / APEv1 / APEv2 / Lyrics3v2 / Xing / Info / LAME / VBRI** — タグスキップおよびギャップレス遅延・パディング解析。
* **Standard MIDI File (SMF) 1.0 Specification & General MIDI System Level 1 (GM1)**（MIDI Manufacturers Association / AMEI）— Format 0/1、28-bit VLQ、Running Status、サウンドフォント不要の内蔵シンセレンダリング。

### OS オーディオ API・音響 DSP 仕様

* **Microsoft Windows Core Audio APIs / WASAPI 公開 COM 仕様** — `IMMDeviceEnumerator`、`IMMDeviceCollection`、`IPropertyStore`、`IMMDevice`、`IAudioClient`、`IAudioRenderClient`、`IAudioCaptureClient`、`AUDCLNT_E_BUFFER_SIZE_NOT_ALIGNED` (`0x88890019`) 再整列手順。
* **PulseAudio Native Protocol (v16) 公開ワイヤ形式 & Linux `AF_UNIX` ABI** — `libpulse` 非リンクの直接ソケット通信（`pstream` / `tagstruct` / `.monitor` ループバック解決）。
* **ALSA 公開 C ABI（`libasound.so.2` 実行時 `dlopen`）& Linux カーネル `/dev/snd/pcmC*D*{p,c}` UAPI (`Linux-syscall-note`)** — コンパイル時 `-lasound` 非リンクの 2 段バックエンド。
* **公開チップチューン / DSP 音響式** — 12-TET 音律、NTSC 2A03 APU 公開定数、PolyBLEP 2 次補正（Välimäki & Huovilainen, 2007）、RBJ Audio EQ Cookbook バイカッドフィルタ式、Paul Kellet 7 段ピンクノイズフィルタ近似式。
