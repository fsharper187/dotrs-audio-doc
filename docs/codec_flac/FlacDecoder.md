[仕様トップ](../index.md) > [codec_flac](./index.md) > FlacDecoder ｜ [この型のコード例一覧へ](../../examples/codec_flac/FlacDecoder.md)

# FlacDecoder

IETF RFC 9639 標準準拠の FLAC 可逆ストリーミングデコーダです。

* **所属クレート / モジュール：** `dotrs_audio_codec::FlacDecoder`（定義：`dotrs_audio_codec::flac::decoder::FlacDecoder`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 概要と特徴

* **順次読み取りとシーク対応読み取りの分離：** `open` / `open_with_options` は `CodecRead` のみで順次復号を開始し、`open_seekable` は `CodecSeek` を併用してストリーム総長情報付きで初期化します。
* **生真値 `i32` と左詰め `i32` の明確な区別：** `decode_i32` はビット深度そのままの符号付き真値（例：24-bit なら `-8388608..=8388607`）を返す完全可逆 API です。一方、`AudioDecoder::decode_frames_i32` は 32-bit 左詰めフルスケール値へ `32 - bits_per_sample` ビット左シフトして返します。
* **整合性・破損検証：** フレームヘッダの CRC-8、フレームフッタの CRC-16、および `STREAMINFO.md5_signature` による終端 MD5 検証を自動実行します。`STREAMINFO.total_samples` が非ゼロの場合、到達後の余剰データも検出します。
* **シーク戦略と MD5 制御：** `seek_to_frame(0)` は先頭オーディオフレームへ巻き戻し MD5 検証を再有効化します。`target_frame > 0` の部分シークではストリーム先頭からの MD5 検証を自動無効化し、`SEEKTABLE` と学習済み [FlacFrameIndexEntry](./types/FlacFrameHeader.md) から最適アンカーを選択してフレーム探索します。
* **厳格なヘッダ検証：** ストリーム途中で `blocking_strategy`（固定／可変ブロックサイズ）が変化した場合は `CodecErrorKind::CorruptHeader` を返します。

---

## 関連補助型

* [FlacDecodeOptions](./types/FlacDecodeOptions.md) — MD5 検証フラグとクォータ設定
* [FlacStreamInfo](./types/FlacStreamInfo.md) — `STREAMINFO` メタデータブロック
* [FlacSeekPoint](./types/FlacMetadataTypes.md) — `SEEKTABLE` エントリ
* [FlacVorbisComments](./types/FlacMetadataTypes.md) — `VORBIS_COMMENT` タグ
* [FlacFrameIndexEntry](./types/FlacFrameHeader.md) — 学習済みフレーム索引エントリ

---

## 型定義・実装トレイト

```rust
pub struct FlacDecoder<R> { /* 内部フィールド非公開 */ }
```

| トレイト | 条件 | 備考 |
| :--- | :--- | :--- |
| `AudioDecoder` | `R: CodecRead + CodecSeek` | 共通デコード・フレームシーク API |

---

## メソッド一覧

| メソッド | 境界・区分 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `open` | `R: CodecRead` | 既定オプション（MD5 検証有効）で順次読み取り開始 | [例](../../examples/codec_flac/FlacDecoder.md#open) |
| `open_with_options` | `R: CodecRead` | オプション指定付きで順次読み取り開始 | [例](../../examples/codec_flac/FlacDecoder.md#open_with_options) |
| `open_seekable` | `R: CodecRead + CodecSeek` | 長さ情報付きでシーク対応デコーダを開く | [例](../../examples/codec_flac/FlacDecoder.md#open_seekable) |
| `decode_i32` | `R: CodecRead` | 非シフト生真値 `i32` を出力しフレーム数を返却 | [例](../../examples/codec_flac/FlacDecoder.md#decode_i32) |
| `flac_stream_info` | `R: CodecRead` | `STREAMINFO` メタデータ参照を返却 | [例](../../examples/codec_flac/FlacDecoder.md#flac_stream_info) |
| `stream_info_copy` | `R: CodecRead` | 共通 `AudioStreamInfo` のコピーを返却 | [例](../../examples/codec_flac/FlacDecoder.md#stream_info_copy) |
| `seek_points` | `R: CodecRead` | 有効な `SEEKTABLE` エントリ一覧を返却 | [例](../../examples/codec_flac/FlacDecoder.md#seek_points) |
| `vorbis_comments` | `R: CodecRead` | `VORBIS_COMMENT` メタデータ参照を返却 | [例](../../examples/codec_flac/FlacDecoder.md#vorbis_comments) |
| `first_frame_offset` | `R: CodecRead` | 先頭オーディオフレームの絶対バイト位置を返却 | [例](../../examples/codec_flac/FlacDecoder.md#first_frame_offset) |
| `options` | `R: CodecRead` | 適用中のデコードオプション参照を返却 | [例](../../examples/codec_flac/FlacDecoder.md#options) |
| `into_inner` | `R: CodecRead` | 内部リーダーを取り出し | [例](../../examples/codec_flac/FlacDecoder.md#into_inner) |
| `stream_info` | `AudioDecoder` | 共通 `AudioStreamInfo` 参照を返却 | [例](../../examples/codec_flac/FlacDecoder.md#stream_info) |
| `position_frames` | `AudioDecoder` | 現在の再生位置（フレーム）を返却 | [例](../../examples/codec_flac/FlacDecoder.md#position_frames) |
| `remaining_frames` | `AudioDecoder` | 残りフレーム数を返却 | [例](../../examples/codec_flac/FlacDecoder.md#remaining_frames) |
| `is_finished` | `AudioDecoder` | ストリーム終端に到達したか判定 | [例](../../examples/codec_flac/FlacDecoder.md#is_finished) |
| `decode_frames_f32` | `AudioDecoder` | 正規化 `f32` へ変換して出力 | [例](../../examples/codec_flac/FlacDecoder.md#decode_frames_f32) |
| `decode_frames_i16` | `AudioDecoder` | `i16` へ変換して出力 | [例](../../examples/codec_flac/FlacDecoder.md#decode_frames_i16) |
| `decode_frames_i32` | `AudioDecoder` | 左詰めフルスケール `i32` へシフトして出力 | [例](../../examples/codec_flac/FlacDecoder.md#decode_frames_i32) |
| `decode_frames_f64` | `AudioDecoder` | 正規化 `f64` へ変換して出力 | [例](../../examples/codec_flac/FlacDecoder.md#decode_frames_f64) |
| `seek_to_frame` | `AudioDecoder` | 指定フレーム位置へシーク | [例](../../examples/codec_flac/FlacDecoder.md#seek_to_frame) |

---

## メソッド詳細

### open

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#open)

```rust
pub fn open(reader: R, quota: &CodecQuota) -> CodecResult<Self>
```

順次読み取りストリーム `reader` から既定の [FlacDecodeOptions](./types/FlacDecodeOptions.md)（MD5 検証有効）でデコーダを開きます。

* **境界：** `impl<R: CodecRead>`
* **エラー条件：** マジック不一致（`InvalidMagic`）、メタデータ破損・重複（`CorruptHeader`）、サンプルレート／チャンネル数／ビット深度の不正またはクォータ超過（`InvalidSampleRate` / `InvalidChannelCount` / `InvalidBitsPerSample` / `QuotaExceeded`）、I/O 失敗（`IoError` / `UnexpectedEof`）。

### open_with_options

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#open_with_options)

```rust
pub fn open_with_options(mut reader: R, options: &FlacDecodeOptions) -> CodecResult<Self>
```

MD5 検証有無およびクォータを含む [FlacDecodeOptions](./types/FlacDecodeOptions.md) を指定して、順次読み取りデコーダを開きます。

* **境界：** `impl<R: CodecRead>`
* **補足：** 内部の作業バッファ（`subframe_buf: Vec<i64>` および `frame_i32: Vec<i32>`）は確保前に `quota.validate_decode_alloc_bytes` で検証されます。

### open_seekable

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#open_seekable)

```rust
pub fn open_seekable(mut reader: R, options: &FlacDecodeOptions) -> CodecResult<Self>
where
    R: CodecSeek,
```

シーク可能なストリームから開始位置・総長を取得し、メタデータ検証とクォータ検証を行ってデコーダを開きます。

* **境界：** `impl<R: CodecRead>` + `where R: CodecSeek`
* **補足：** ストリーム長が判明しているため、`quota.validate_stream_bytes` がメタデータ解析前に実行されます。

### decode_i32

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#decode_i32)

```rust
pub fn decode_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

ビットシフトやスケーリングを行わず、宣言ビット深度そのままの生の符号付き真値 `i32`（例：24-bit なら `-8388608..=8388607`）を `out_interleaved` に書き込み、出力したフレーム数を返します。

* **境界：** `impl<R: CodecRead>`
* **エラー条件：** `out_interleaved.len()` がチャンネル数の倍数でない場合は `InvalidDataLength`。CRC-16 不一致や MD5 不一致は `ChecksumMismatch`。フレーム順序不整合・サンプル数超過・到達後余剰データは `CorruptData`。

### flac_stream_info

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#flac_stream_info)

```rust
pub const fn flac_stream_info(&self) -> &FlacStreamInfo
```

解析済みの [FlacStreamInfo](./types/FlacStreamInfo.md) メタデータブロックへの参照を返します。

### stream_info_copy

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#stream_info_copy)

```rust
pub const fn stream_info_copy(&self) -> AudioStreamInfo
```

共通 `AudioStreamInfo` のコピーを値として返します。

### seek_points

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#seek_points)

```rust
pub fn seek_points(&self) -> &[FlacSeekPoint]
```

メタデータ解析時に取得した有効な `SEEKTABLE` エントリ（プレースホルダ除外済み）のスライスを返します。

### vorbis_comments

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#vorbis_comments)

```rust
pub const fn vorbis_comments(&self) -> Option<&FlacVorbisComments>
```

`VORBIS_COMMENT` ブロックが存在する場合は `Some(&FlacVorbisComments)`、存在しない場合は `None` を返します。

### first_frame_offset

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#first_frame_offset)

```rust
pub const fn first_frame_offset(&self) -> u64
```

先頭オーディオフレームが始まるストリーム上の絶対バイトオフセットを返します。

### options

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#options)

```rust
pub const fn options(&self) -> &FlacDecodeOptions
```

デコーダ初期化時に適用された [FlacDecodeOptions](./types/FlacDecodeOptions.md) への参照を返します。

### into_inner

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

デコーダを消費し、内部に保持していたリーダー `R` を取り出します。

### stream_info

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

`AudioDecoder` トレイト実装。共通 `AudioStreamInfo` への参照を返します。

### position_frames

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#position_frames)

```rust
fn position_frames(&self) -> u64
```

`AudioDecoder` トレイト実装。現在位置のサンプルフレーム番号を返します。

### remaining_frames

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>
```

`AudioDecoder` トレイト実装。`STREAMINFO.total_samples > 0` の場合は残りフレーム数を `Some(残りフレーム数)` で返します。`total_samples == 0` かつ EOF 到達前は `None`、EOF 到達後は `Some(0)` を返します。

### is_finished

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#is_finished)

```rust
fn is_finished(&self) -> bool
```

`AudioDecoder` トレイト実装。EOF 到達済み、または `total_samples > 0` かつ全フレームを出力し終えた場合に `true` を返します。

### decode_frames_f32

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

`AudioDecoder` トレイト実装。各生サンプル `s` を `i32_to_f32(s << (32 - bps))` で正規化 `f32` へ変換して書き込み、復号フレーム数を返します。

### decode_frames_i16

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>
```

`AudioDecoder` トレイト実装。各生サンプル `s` を `i32_to_i16(s << (32 - bps))` で `i16` へ変換して書き込み、復号フレーム数を返します。

### decode_frames_i32

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

`AudioDecoder` トレイト実装。各生サンプル `s` を `s << (32 - bps)` で左詰めフルスケール `i32` へ変換して書き込みます。

> [!IMPORTANT]
> ビットシフトなしの生の符号付き真値が必要な場合は、[decode_i32](#decode_i32) を使用してください。

### decode_frames_f64

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>
```

`AudioDecoder` トレイト実装。各生サンプル `s` を `i32_to_f64(s << (32 - bps))` で正規化 `f64` へ変換して書き込み、復号フレーム数を返します。

### seek_to_frame

[コード例を見る](../../examples/codec_flac/FlacDecoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>
```

`AudioDecoder` トレイト実装。指定したフレーム番号へシークし、実際の到達フレーム位置を返します。

* **挙動詳細：**
  * `STREAMINFO.total_samples > 0` の場合、`target_frame` は `total_samples` 以下にクランプされます。
  * `target_frame == 0` の場合、先頭オーディオフレームへ巻き戻し MD5 検証状態を再初期化・再有効化します。
  * `target_frame > 0` の場合、部分シーク扱いとなり MD5 検証を自動無効化し、`SEEKTABLE` および学習済みフレーム索引から直近アンカーを選択して目的フレームまで復号・スキップします。
