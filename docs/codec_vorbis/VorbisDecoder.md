[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisDecoder ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisDecoder.md)

# VorbisDecoder

Xiph.Org Vorbis I 仕様準拠の Ogg Vorbis I ストリーミングデコーダです。外部クレート依存ゼロ・`#![no_std]`・`#![forbid(unsafe_code)]` で実装されており、フレーム単位の逐次復号、サンプル精度シーク、Vorbis Comment およびゲーム用ループタグ抽出、連鎖論理ストリーム継続に対応します。

- **公開パス**: `dotrs_audio_codec::VorbisDecoder` / `dotrs_audio::codec::VorbisDecoder`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis`（自動的に `ogg` を有効化） / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisDecodeOptions`](./types/VorbisDecodeOptions.md) / [`VorbisComment`・`VorbisLoopInfo`](./types/VorbisCommentAndLoop.md)
- **関連ドメイン**: [`codec_core`](../codec/index.md)（`AudioDecoder`・`AudioStreamInfo`・`CodecQuota`） / [`codec_ogg`](../codec_ogg/index.md)

## シグネチャとトレイト実装

```rust
pub struct VorbisDecoder<R> { /* 内部フィールド非公開 */ }
```

- **内部構造**: `OggDemuxer<R>` と非ジェネリック復号コアを保持します（単相化膨張を抑制）。
- **標準 Derive**: なし
- **トレイト実装**: `impl<R: CodecRead + CodecSeek> AudioDecoder for VorbisDecoder<R>`

> [!IMPORTANT]
> `open_streaming_with_quota` で構築した `R: CodecRead` のみの型は `AudioDecoder` トレイト境界（`CodecRead + CodecSeek`）を満たさないため、順次読み取り専用時は固有アクセサメソッドのみが利用できます。シーク・`decode_frames_*` を `AudioDecoder` 経由で呼び出すには `CodecRead + CodecSeek` を実装したリーダー（例: `SliceReader`、`FileReader`）を使用してください。

## 重要挙動

- **シーク再同期**: `seek_to_frame` では `preroll = blocksize_1 * 4` を使用してターゲット手前の Ogg ページへ移動し、プリロール復号とオーバーラップ復元で安全に再同期します。必要に応じて先頭から再デコードします。
- **連鎖 Ogg Vorbis ストリーム**: `VorbisDecodeOptions::with_allow_chained_streams(true)`（既定）で後続論理ストリームを継続復号します。サンプルレートまたはチャネル数が先行ストリームと一致しない場合は `CodecErrorKind::UnsupportedEncoding` を返します。

## 公開 API 一覧

| メソッド | 区分 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `open` | `CodecRead + CodecSeek` | `CodecResult<Self>` | 既定クォータでシーク可能ストリームを開く | [例](../../examples/codec_vorbis/VorbisDecoder.md#open) |
| `open_with_quota` | `CodecRead + CodecSeek` | `CodecResult<Self>` | 指定クォータでシーク可能ストリームを開く | [例](../../examples/codec_vorbis/VorbisDecoder.md#open_with_quota) |
| `open_with_options` | `CodecRead + CodecSeek` | `CodecResult<Self>` | 詳細オプション付きでシーク可能ストリームを開く | [例](../../examples/codec_vorbis/VorbisDecoder.md#open_with_options) |
| `open_streaming_with_quota` | `CodecRead` | `CodecResult<Self>` | シーク非対応ストリームからデコーダを開く | [例](../../examples/codec_vorbis/VorbisDecoder.md#open_streaming_with_quota) |
| `comments` | `CodecRead` | `&VorbisComment` | Vorbis Comment メタデータ参照を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#comments) |
| `loop_info` | `CodecRead` | `Option<VorbisLoopInfo>` | 検出されたループタグ情報を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#loop_info) |
| `vendor` | `CodecRead` | `&str` | エンコーダ Vendor 文字列を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#vendor) |
| `nominal_bitrate` | `CodecRead` | `i32` | 公称ビットレート（bps）を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#nominal_bitrate) |
| `maximum_bitrate` | `CodecRead` | `i32` | 最大ビットレート（bps）を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#maximum_bitrate) |
| `minimum_bitrate` | `CodecRead` | `i32` | 最小ビットレート（bps）を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#minimum_bitrate) |
| `blocksize_0` | `CodecRead` | `u16` | 短ブロックサイズを取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#blocksize_0) |
| `blocksize_1` | `CodecRead` | `u16` | 長ブロックサイズを取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#blocksize_1) |
| `total_frames` | `CodecRead` | `Option<u64>` | 判明時の総サンプルフレーム数を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#total_frames) |
| `into_inner` | `CodecRead` | `R` | デコーダを消費して内部リーダーを返却 | [例](../../examples/codec_vorbis/VorbisDecoder.md#into_inner) |
| `stream_info` | `AudioDecoder` | `&AudioStreamInfo` | 共通ストリーム情報を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#stream_info) |
| `position_frames` | `AudioDecoder` | `u64` | 現在の再生位置（フレーム）を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#position_frames) |
| `remaining_frames` | `AudioDecoder` | `Option<u64>` | 残りフレーム数を取得 | [例](../../examples/codec_vorbis/VorbisDecoder.md#remaining_frames) |
| `is_finished` | `AudioDecoder` | `bool` | 復号完了状態を判定 | [例](../../examples/codec_vorbis/VorbisDecoder.md#is_finished) |
| `decode_frames_f32` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ `f32` PCM へ復号 | [例](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_f32) |
| `decode_frames_i16` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ `i16` PCM へ復号 | [例](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_i16) |
| `decode_frames_i32` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ左詰め `i32` PCM へ復号 | [例](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_i32) |
| `decode_frames_f64` | `AudioDecoder` | `CodecResult<usize>` | インターリーブ `f64` PCM へ復号 | [例](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_f64) |
| `seek_to_frame` | `AudioDecoder` | `CodecResult<u64>` | 指定サンプルフレームへシーク | [例](../../examples/codec_vorbis/VorbisDecoder.md#seek_to_frame) |

## メソッド詳細

### open

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#open)

```rust
pub fn open(reader: R) -> CodecResult<Self>
```

既定の `CodecQuota::new()` を適用し、シーク可能な Ogg Vorbis I ストリームを開いて 3 種のヘッダパケット（Identification / Comment / Setup）を解析します。

- **境界条件**: `R: CodecRead + CodecSeek`
- **エラー条件**: 不正ヘッダ・未対応バージョン・クォータ超過・EOF 不足時に `Err(CodecError)` を返します。

### open_with_quota

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#open_with_quota)

```rust
pub fn open_with_quota(reader: R, quota: CodecQuota) -> CodecResult<Self>
```

指定した `CodecQuota` でシーク可能な Ogg Vorbis I ストリームを開きます。

- **境界条件**: `R: CodecRead + CodecSeek`
- **エラー条件**: サンプルレート・チャネル数・メタデータサイズ等のクォータ違反時は `QuotaExceeded` 等を返します。

### open_with_options

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#open_with_options)

```rust
pub fn open_with_options(reader: R, options: &VorbisDecodeOptions) -> CodecResult<Self>
```

連鎖ストリーム継続・破損ページ再同期スキップ・クォータ等の詳細設定 [`VorbisDecodeOptions`](./types/VorbisDecodeOptions.md) を指定してシーク可能ストリームを開きます。

- **境界条件**: `R: CodecRead + CodecSeek`
- **エラー条件**: ヘッダ破損・連鎖ストリーム設定違反・クォータ超過時に `Err(CodecError)` を返します。

### open_streaming_with_quota

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#open_streaming_with_quota)

```rust
pub fn open_streaming_with_quota(reader: R, quota: CodecQuota) -> CodecResult<Self>
```

シーク非対応の順次読み取りストリームから Ogg Vorbis I デコーダを構築し、ヘッダパケットを検証します。

- **境界条件**: `R: CodecRead`（`CodecSeek` 不要）
- **注意点**: `CodecSeek` を実装しないリーダー型の場合、`AudioDecoder` トレイトは実装されません。

### comments

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#comments)

```rust
pub const fn comments(&self) -> &VorbisComment
```

Packet 2 から解析した [`VorbisComment`](./types/VorbisCommentAndLoop.md) への不変参照を返します。

### loop_info

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#loop_info)

```rust
pub const fn loop_info(&self) -> Option<VorbisLoopInfo>
```

Vorbis Comment 内のゲーム用ループタグ（`LOOPSTART` / `LOOPLENGTH` / `LOOPEND` 等）が検出された場合に [`VorbisLoopInfo`](./types/VorbisCommentAndLoop.md) を返します。

### vendor

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#vendor)

```rust
pub fn vendor(&self) -> &str
```

Vorbis Comment に格納されたエンコーダ Vendor 文字列を返します。

### nominal_bitrate

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#nominal_bitrate)

```rust
pub const fn nominal_bitrate(&self) -> i32
```

Identification ヘッダの公称ビットレート（bps）を返します。未指定時は `0` 以下の値が入る場合があります。

### maximum_bitrate

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#maximum_bitrate)

```rust
pub const fn maximum_bitrate(&self) -> i32
```

Identification ヘッダの最大ビットレート（bps）を返します。

### minimum_bitrate

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#minimum_bitrate)

```rust
pub const fn minimum_bitrate(&self) -> i32
```

Identification ヘッダの最小ビットレート（bps）を返します。

### blocksize_0

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#blocksize_0)

```rust
pub const fn blocksize_0(&self) -> u16
```

Identification ヘッダの短ブロックサイズ `blocksize_0`（`64..=8192` の 2 のべき乗）を返します。

### blocksize_1

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#blocksize_1)

```rust
pub const fn blocksize_1(&self) -> u16
```

Identification ヘッダの長ブロックサイズ `blocksize_1`（`blocksize_0..=8192` の 2 のべき乗）を返します。

### total_frames

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#total_frames)

```rust
pub const fn total_frames(&self) -> Option<u64>
```

ストリーム長と終端 Ogg ページの Granule Position から総フレーム数が判明している場合に `Some(total)` を返します。順次読み取りストリーム等では `None` になります。

### into_inner

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

デコーダを消費して内部のリーダー `R` を取り出します。

### stream_info

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

サンプルレート・チャネル数・コンテナ形式（`ContainerFormat::Ogg`）・符号化形式（`WaveSampleEncoding::Vorbis`）等を保持する `AudioStreamInfo` への参照を返します。

### position_frames

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#position_frames)

```rust
fn position_frames(&self) -> u64
```

これまでに呼び出し側へ引き渡した復号済みサンプルフレーム位置を返します。

### remaining_frames

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>
```

`total_frames()` が `Some(total)` の場合に `total.saturating_sub(position_frames())` を返します。総フレーム数が不明な場合は `None` を返します。

### is_finished

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#is_finished)

```rust
fn is_finished(&self) -> bool
```

ストリーム終端に到達し、内部 PCM バッファの残余フレームが `0` のときに `true` を返します。

### decode_frames_f32

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

インターリーブ形式の `f32` スライスへ復号し、実際に書き込んだフレーム数を返します。終端時は `Ok(0)` を返します。

### decode_frames_i16

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>
```

インターリーブ形式の `i16` スライスへ変換・復号し、書き込んだフレーム数を返します。

### decode_frames_i32

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

インターリーブ形式の左詰めフルスケール `i32` スライスへ変換・復号し、書き込んだフレーム数を返します。

### decode_frames_f64

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>
```

インターリーブ形式の `f64` スライスへ復号し、書き込んだフレーム数を返します。

### seek_to_frame

[コード例を見る](../../examples/codec_vorbis/VorbisDecoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>
```

指定したサンプルフレーム位置 `target_frame` へシークし、実際に到達したフレーム位置を返します。内部では `preroll = blocksize_1 * 4` を用いてページ再同期を行い、正確なオーバーラップ状態を再構築します。
