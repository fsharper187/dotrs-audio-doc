[仕様トップ](../index.md) > [codec_smf](./index.md) > SmfParserAndWriter ｜ [この型のコード例一覧へ](../../examples/codec_smf/SmfParserAndWriter.md)

# `SmfParserAndWriter`

- クレート／公開経路：`dotrs-audio-codec` 由来 6 関数は `dotrs_audio_codec::<fn>` / `dotrs_audio::codec::<fn>`、`codec_bridge_smf.rs` 由来 4 関数は `dotrs_audio::codec::<fn>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）。ファイル入出力系関数は加えて `fs` Feature が必要。
- 定義元：`crates/dotrs-audio-codec/src/smf/{parser,writer,mod}.rs`（6 件）、`crates/dotrs-audio/src/codec_bridge_smf.rs`（4 件）

SMF 1.0（Format 0 / Format 1）の厳密パーサ・バイナリライター関数群と、`AudioQuota` / `AudioError` に統合されたファサード関数群です。収録公開シンボル数は計 10 件です。

> [!IMPORTANT]
> **Feature 依存関係**
> `dotrs-audio-codec` の `smf` Feature は `dep:dotrs-audio-synth` を有効化します。`dotrs-audio` の `codec-smf` Feature は内部で `codec`・`synth`・`dotrs-audio-codec/smf` を有効化します。

## 定義 / シグネチャ

本ページは自由関数群のため、各関数の完全シグネチャは下の API 一覧に記載しています。

## 関連定数・トレイト実装

- `dotrs-audio-codec` 由来関数は `CodecQuota` / `CodecResult`（[`codec`](../codec/index.md)）と `SmfFile`（[`types/SmfFileTypes.md`](./types/SmfFileTypes.md)）を使用します。
- `codec_bridge_smf.rs` 由来ファサードは `AudioQuota` / `AudioError`（[`core`](../core/index.md)）を使用します。

## API 一覧

### parse_smf_bytes

- 公開経路：`dotrs_audio_codec::parse_smf_bytes` / `dotrs_audio::codec::parse_smf_bytes`
- シグネチャ：`pub fn parse_smf_bytes(data: &[u8], quota: &CodecQuota) -> CodecResult<SmfFile>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：バイト列から SMF 1.0（Format 0 / 1）を厳密解析します。Running Status 規約・Meta/SysEx 時のステータス解除・Midi-bomb 防御クォータ・累積 tick 上限（`1u64 << 42`）を検査し、Format 2 は `UnsupportedContainer` で拒否します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#parse_smf_bytes)

### parse_smf_reader

- 公開経路：`dotrs_audio_codec::parse_smf_reader` / `dotrs_audio::codec::parse_smf_reader`
- シグネチャ：`pub fn parse_smf_reader(reader: &mut dyn CodecRead, quota: &CodecQuota) -> CodecResult<SmfFile>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`CodecRead` から `max_decode_alloc_bytes` 上限付きで全バイトを読み取り、`parse_smf_bytes` で解析します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#parse_smf_reader)

### parse_smf_file

- 公開経路：`dotrs_audio_codec::parse_smf_file` / `dotrs_audio::codec::parse_smf_file`
- シグネチャ：`pub fn parse_smf_file(path: impl AsPath, quota: &CodecQuota) -> CodecResult<SmfFile>`
- Feature 条件：`all(feature = "smf", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-smf", feature = "fs")`）
- 動作：`.mid` ファイルをパースして `SmfFile` を返します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#parse_smf_file)

### encode_smf_bytes

- 公開経路：`dotrs_audio_codec::encode_smf_bytes` / `dotrs_audio::codec::encode_smf_bytes`
- シグネチャ：`pub fn encode_smf_bytes(smf: &SmfFile, quota: &CodecQuota) -> CodecResult<Vec<u8>>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`SmfFile` を標準 SMF 1.0 バイナリバイト列へ変換します。末尾に `EndOfTrack` が無いトラックへは自動補完します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#encode_smf_bytes)

### write_smf_to_writer

- 公開経路：`dotrs_audio_codec::write_smf_to_writer` / `dotrs_audio::codec::write_smf_to_writer`
- シグネチャ：`pub fn write_smf_to_writer(writer: &mut dyn CodecWrite, smf: &SmfFile, quota: &CodecQuota) -> CodecResult<()>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`SmfFile` を `CodecWrite` へ書き出してフラッシュします。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#write_smf_to_writer)

### write_smf_file

- 公開経路：`dotrs_audio_codec::write_smf_file` / `dotrs_audio::codec::write_smf_file`
- シグネチャ：`pub fn write_smf_file(path: impl AsPath, smf: &SmfFile, quota: &CodecQuota) -> CodecResult<()>`
- Feature 条件：`all(feature = "smf", feature = "fs")`（`dotrs-audio` では `all(feature = "codec-smf", feature = "fs")`）
- 動作：`SmfFile` を `.mid` ファイルへ書き出します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#write_smf_file)

### parse_smf_bytes_with_quota

- 公開経路：`dotrs_audio::codec::parse_smf_bytes_with_quota`
- シグネチャ：`pub fn parse_smf_bytes_with_quota(data: &[u8], quota: &AudioQuota) -> Result<SmfFile, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`.mid` バイト列を `AudioQuota` 防御付きでパースします。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#parse_smf_bytes_with_quota)

### parse_smf_file_with_quota

- 公開経路：`dotrs_audio::codec::parse_smf_file_with_quota`
- シグネチャ：`pub fn parse_smf_file_with_quota(path: impl AsPath, quota: &AudioQuota) -> Result<SmfFile, AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-smf", feature = "fs")`
- 動作：`.mid` ファイルを `AudioQuota` 防御付きでパースします。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#parse_smf_file_with_quota)

### encode_smf_bytes_with_quota

- 公開経路：`dotrs_audio::codec::encode_smf_bytes_with_quota`
- シグネチャ：`pub fn encode_smf_bytes_with_quota(smf: &SmfFile, quota: &AudioQuota) -> Result<Vec<u8>, AudioError>`
- Feature 条件：`dotrs-audio` の `codec-smf`
- 動作：`SmfFile` を `AudioQuota` 防御付きで `.mid` バイト列へ書き出します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#encode_smf_bytes_with_quota)

### write_smf_file_with_quota

- 公開経路：`dotrs_audio::codec::write_smf_file_with_quota`
- シグネチャ：`pub fn write_smf_file_with_quota(path: impl AsPath, smf: &SmfFile, quota: &AudioQuota) -> Result<(), AudioError>`
- Feature 条件：`dotrs-audio` の `all(feature = "codec-smf", feature = "fs")`
- 動作：`SmfFile` を `.mid` ファイルへ書き出します。
- [コード例へ](../../examples/codec_smf/SmfParserAndWriter.md#write_smf_file_with_quota)

## 関連リンク

- [SmfFileTypes](./types/SmfFileTypes.md)
- [SmfEventTypes](./types/SmfEventTypes.md)
- [SmfVlqAndConstants](./SmfVlqAndConstants.md)
- [SmfDecoder](./SmfDecoder.md)
