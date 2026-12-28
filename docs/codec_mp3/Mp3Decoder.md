[仕様トップ](../index.md) > [codec_mp3](./index.md) > Mp3Decoder ｜ [この型のコード例一覧へ](../../examples/codec_mp3/Mp3Decoder.md)

# Mp3Decoder

MPEG-1（ISO/IEC 11172-3）/ MPEG-2 LSF（ISO/IEC 13818-3）/ MPEG-2.5 Layer III（MP3）に対応するストリーミングデコーダです。シーク可能な `CodecReadSeek` リーダーでの 0 ULP サンプル精度シーク・全フレーム索引化と、シーク非対応の `CodecRead` リーダーでの順次復号の双方に対応します。

- **再公開パス：** `dotrs_audio_codec::Mp3Decoder` / `dotrs_audio::codec::Mp3Decoder`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/decoder.rs`（非ジェネリック内部コアは `decoder_core.rs` の `Mp3DecoderCore`）
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`
- **関連補助型：** [`Mp3DecodeOptions`](./types/Mp3DecodeOptions.md)、[`Mp3GaplessInfo`](./types/Mp3GaplessInfo.md)、[`Mp3FrameHeader`](./Mp3FrameHeader.md)

## 型定義・トレイト実装

```rust
pub struct Mp3Decoder<R> { /* 内部フィールド非公開（reader, core） */ }
```

- **トレイト実装：** `AudioDecoder`（`where R: CodecReadSeek`）
- **未実装トレイト：** `Clone`・`Copy`・`Debug`・`Default` は未実装です。

## 動作特性

- **シーク可能モード（`CodecReadSeek`）：** 先頭の連続 ID3v2 群スキップ → 末尾タグ除外 → 2 フレーム連続同期ロック → Xing / Info / LAME / VBRI 解析 → `iTunSMPB` マージ → 全音声フレームオフセット索引構築の順に初期化します。`seek_to_frame` ではビットリザーバ事前充填（最大 `512` バイト遡り）および直前最大 2 フレームの通常復号ウォームアップを実行し、IMDCT / ポリフェーズ状態を完全収束させた 0 ULP 一致シークを行います。
- **ストリーミングモード（`CodecRead`）：** 最大 65,536 バイト（`quota.max_metadata_bytes().saturating_add(8_192)` との小さい方）を初期バッファへ先読みし、`read_streaming_f32` で順次復号します。`indexed_frame_count()` は常に `0` を返します。
- **ギャップレス自動トリム：** 既定で有効（`true`）です。生フレーム全体を出力したい場合は `Mp3DecodeOptions::new().with_gapless_trim(false)` を指定して開きます。
- **フォーマット変化検出：** 復号途中でバージョン・サンプルレート・チャンネル数等の不整合を検出した場合は `CodecErrorKind::CorruptHeader` を返します。

## メソッド一覧

| メソッド | トレイト境界 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `open` | `R: CodecReadSeek` | `CodecResult<Self>` | 既定オプションでシーク可能ストリームを開く | [例](../../examples/codec_mp3/Mp3Decoder.md#open) |
| `open_with_quota` | `R: CodecReadSeek` | `CodecResult<Self>` | 指定クォータでシーク可能ストリームを開く | [例](../../examples/codec_mp3/Mp3Decoder.md#open_with_quota) |
| `open_with_options` | `R: CodecReadSeek` | `CodecResult<Self>` | 詳細オプションでシーク可能ストリームを開く | [例](../../examples/codec_mp3/Mp3Decoder.md#open_with_options) |
| `open_streaming_with_options` | `R: CodecRead` | `CodecResult<Self>` | シーク非対応ストリームから開く | [例](../../examples/codec_mp3/Mp3Decoder.md#open_streaming_with_options) |
| `read_streaming_f32` | `R: CodecRead` | `CodecResult<usize>` | 非シーク用 `f32` 復号 | [例](../../examples/codec_mp3/Mp3Decoder.md#read_streaming_f32) |
| `gapless_info` | `R: CodecRead` | `&Mp3GaplessInfo` | 検出済みギャップレス／VBR 情報を返す | [例](../../examples/codec_mp3/Mp3Decoder.md#gapless_info) |
| `header` | `R: CodecRead` | `&Mp3FrameHeader` | 確定した先頭フレームヘッダを返す | [例](../../examples/codec_mp3/Mp3Decoder.md#header) |
| `total_frames` | `R: CodecRead` | `Option<u64>` | 論理総サンプルフレーム数を返す | [例](../../examples/codec_mp3/Mp3Decoder.md#total_frames) |
| `indexed_frame_count` | `R: CodecRead` | `usize` | 索引化済み音声フレーム数を返す | [例](../../examples/codec_mp3/Mp3Decoder.md#indexed_frame_count) |
| `into_inner` | `R: CodecRead` | `R` | デコーダを消費して内部リーダーを返す | [例](../../examples/codec_mp3/Mp3Decoder.md#into_inner) |
| `stream_info` | `AudioDecoder` | `&AudioStreamInfo` | 共通ストリーム情報を返す | [例](../../examples/codec_mp3/Mp3Decoder.md#stream_info) |
| `position_frames` | `AudioDecoder` | `u64` | 現在の再生位置を返す | [例](../../examples/codec_mp3/Mp3Decoder.md#position_frames) |
| `remaining_frames` | `AudioDecoder` | `Option<u64>` | 残りサンプルフレーム数を返す | [例](../../examples/codec_mp3/Mp3Decoder.md#remaining_frames) |
| `is_finished` | `AudioDecoder` | `bool` | 復号完了かどうかを返す | [例](../../examples/codec_mp3/Mp3Decoder.md#is_finished) |
| `decode_frames_f32` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ `f32` へ復号 | [例](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_f32) |
| `decode_frames_i16` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ `i16` へ復号 | [例](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_i16) |
| `decode_frames_i32` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ左詰め `i32` へ復号 | [例](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_i32) |
| `decode_frames_f64` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ `f64` へ復号 | [例](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_f64) |
| `seek_to_frame` | `AudioDecoder` | `CodecResult<u64>` | 0 ULP 完全一致シークを実行 | [例](../../examples/codec_mp3/Mp3Decoder.md#seek_to_frame) |
| `reset` | `AudioDecoder` | `CodecResult<()>` | 先頭フレームへ巻き戻す | [例](../../examples/codec_mp3/Mp3Decoder.md#reset) |

## メソッド詳細

### open

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#open)

```rust
pub fn open(reader: R) -> CodecResult<Self>
```

既定オプション（ギャップレストリム有効・`CodecQuota::new()`）でシーク可能 MP3 ストリーム（`R: CodecReadSeek`）を開きます。内部で `Self::open_with_quota(reader, CodecQuota::new())` に委譲します。

### open_with_quota

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#open_with_quota)

```rust
pub fn open_with_quota(reader: R, quota: CodecQuota) -> CodecResult<Self>
```

指定した [`CodecQuota`](../codec/CodecQuota.md) と既定のギャップレストリム有効設定でシーク可能 MP3 ストリームを開きます。

### open_with_options

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#open_with_options)

```rust
pub fn open_with_options(mut reader: R, options: &Mp3DecodeOptions) -> CodecResult<Self>
```

詳細オプション（[`Mp3DecodeOptions`](./types/Mp3DecodeOptions.md)）付きでシーク可能 MP3 ストリームを開きます。EOF 到達・同期ロック失敗・メタデータやフレーム数のクォータ超過・非対応サンプルレートや Layer I/II の検出時はエラーを返します。

### open_streaming_with_options

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#open_streaming_with_options)

```rust
pub fn open_streaming_with_options(
    mut reader: R,
    options: &Mp3DecodeOptions,
) -> CodecResult<Self>
```

シーク非対応の順次読み取りストリーム（`R: CodecRead`）からデコーダを開きます。`total_frames()` は VBR ヘッダ内に `vbr_frames` が存在する場合のみ算出され、存在しない場合は `None` を返します。

### read_streaming_f32

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#read_streaming_f32)

```rust
pub fn read_streaming_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

シーク非対応ストリームからインターリーブ `f32` PCM へ順次復号し、書き込んだサンプルフレーム数を返します。`out_interleaved.len()` がチャンネル数の倍数でない場合は `CodecErrorKind::InvalidDataLength` を返します。出力サンプルはサニタイズ済みです。

### gapless_info

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#gapless_info)

```rust
pub const fn gapless_info(&self) -> &Mp3GaplessInfo
```

初期化時に検出したギャップレス再生情報および VBR メタデータ情報（[`Mp3GaplessInfo`](./types/Mp3GaplessInfo.md)）の参照を返します。

### header

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#header)

```rust
pub const fn header(&self) -> &Mp3FrameHeader
```

音声ストリーム先頭で確定した MP3 フレームヘッダ（[`Mp3FrameHeader`](./Mp3FrameHeader.md)）の参照を返します。

### total_frames

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#total_frames)

```rust
pub const fn total_frames(&self) -> Option<u64>
```

ギャップレストリム設定を反映した論理総サンプルフレーム数を返します。ストリーミングモードで `vbr_frames` が存在しない場合など、未確定のときは `None` です。

### indexed_frame_count

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#indexed_frame_count)

```rust
pub fn indexed_frame_count(&self) -> usize
```

初期化時に索引化された音声 MP3 フレーム数を返します。シーク非対応のストリーミングモードで開いた場合は常に `0` を返します。

### into_inner

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

デコーダを消費して内部のリーダー `R` を取り出します。

### stream_info

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

`AudioDecoder` トレイト実装です。`container: ContainerFormat::Mp3`・`encoding: WaveSampleEncoding::Mp3`・`bits_per_sample: 32`・`valid_bits_per_sample: 32`・`block_align: 0`・`is_extensible: false` の共通 [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) を返します。

### position_frames

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#position_frames)

```rust
fn position_frames(&self) -> u64
```

現在の再生位置をサンプルフレーム単位で返します。

### remaining_frames

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>
```

残りサンプルフレーム数を返します。`total_frames` が `Some(total)` の場合は `Some(total.saturating_sub(position_frames))` を、未確定時は `None` を返します。

### is_finished

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#is_finished)

```rust
fn is_finished(&self) -> bool
```

入力 EOF に到達し、かつ内部 PCM バッファの残フレーム数が `0` のときに `true` を返します。

### decode_frames_f32

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

サニタイズ済みのインターリーブ `f32` PCM へ復号し、書き込んだサンプルフレーム数を返します。`out_interleaved.len()` がチャンネル数の倍数でない場合は `CodecErrorKind::InvalidDataLength` を返します。

### decode_frames_i16

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>
```

内部の `pcm::f32_to_i16` 変換を用いてインターリーブ `i16` PCM へ復号し、書き込んだサンプルフレーム数を返します。

### decode_frames_i32

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

内部の `pcm::f32_to_i32` 変換を用いてインターリーブ左詰めフルスケール `i32` PCM へ復号し、書き込んだサンプルフレーム数を返します。

### decode_frames_f64

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>
```

サニタイズ済み `f32` サンプルを `f64` へ拡幅してインターリーブ出力し、書き込んだサンプルフレーム数を返します。

### seek_to_frame

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>
```

指定サンプルフレーム位置へシークします。`target_frame` は `total_frames` 上限でクランプされ、ビットリザーバ事前充填と直前最大 2 フレームの通常復号ウォームアップによって 0 ULP 完全一致シークを実現し、移動後のフレーム位置を返します。

### reset

[コード例を見る](../../examples/codec_mp3/Mp3Decoder.md#reset)

```rust
fn reset(&mut self) -> CodecResult<()>
```

`AudioDecoder` トレイトのデフォルト実装です。内部で `self.seek_to_frame(0)` を呼び出してストリーム先頭へ巻き戻します。

## 関連リンク

- [コード例へ移動](../../examples/codec_mp3/Mp3Decoder.md)
- [AudioDecoder](../codec/AudioDecoder.md)
- [CodecError](../codec/types/CodecError.md)
- [CodecQuota](../codec/CodecQuota.md)
- [CodecIo](../codec/CodecIoStreams.md)
- [AudioStreamInfo](../codec/types/AudioStreamInfo.md)
