[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusDecoder ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusDecoder.md)

# OpusDecoder

RFC 7845 / RFC 6716 準拠の Ogg Opus ストリーミングデコーダです。内部に `OggDemuxer<R>` と非ジェネリックな `OpusOggCore` を保持し、`pre_skip` 先頭遅延除去・EOS `granule_position` 末尾トリム・`output_gain_q8` 適用・80 ms プリロール収束シークを提供します。

- **クレート／モジュール：** `dotrs_audio_codec::OpusDecoder`（定義元：`opus::ogg_decoder`）
- **必要な Cargo Feature：** `opus`（暗黙で `ogg` 有効）
- **関連補助型：** [OpusDecodeOptions](./types/OpusDecodeOptions.md), [OpusHeadAndTags](./types/OpusHeadAndTags.md), [OpusGaplessAndLoop](./types/OpusGaplessAndLoop.md)

## 型定義・重要な検証挙動

```rust
pub struct OpusDecoder<R> { /* 内部フィールド非公開 */ }
```

- `OpusHead` は非 EOS の BOS ページに単独配置されている必要があります。
- `OpusTags` は別ページに配置され、完了時の `granule_position == 0` であり、音声パケットと混在していないことを厳密に検証します。
- 初回非 EOS 音声ページの `granule_position` が復号サンプル数未満の場合、または EOS `granule_position < pre_skip` の場合は `CodecErrorKind::CorruptData` を返します。
- 出力サンプルレートは RFC 7845 固定で 48 kHz（`OPUS_DEFAULT_SAMPLE_RATE`）です。

## メソッド一覧

**固有メソッド（`R: CodecRead + CodecSeek`）**

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `open` | `CodecResult<Self>` | 既定 `CodecQuota::new()` でシーク可能なストリームを開く | [例](../../examples/codec_opus/OpusDecoder.md#open) |
| `open_with_quota` | `CodecResult<Self>` | 指定クォータでシーク可能なストリームを開く | [例](../../examples/codec_opus/OpusDecoder.md#open_with_quota) |
| `open_with_options` | `CodecResult<Self>` | 詳細オプション付きでシーク可能なストリームを開く | [例](../../examples/codec_opus/OpusDecoder.md#open_with_options) |

**固有メソッド（`R: CodecRead`）**

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `open_streaming_with_quota` | `CodecResult<Self>` | シーク非対応の順次読み取りストリームから開く | [例](../../examples/codec_opus/OpusDecoder.md#open_streaming_with_quota) |
| `opus_head` | `&OpusHead` | 解析済み `OpusHead` 識別ヘッダを返す | [例](../../examples/codec_opus/OpusDecoder.md#opus_head) |
| `opus_tags` | `&OpusTags` | 解析済み `OpusTags` コメントヘッダを返す | [例](../../examples/codec_opus/OpusDecoder.md#opus_tags) |
| `gapless_info` | `&OpusGaplessInfo` | ギャップレス再生情報を返す | [例](../../examples/codec_opus/OpusDecoder.md#gapless_info) |
| `loop_info` | `Option<OpusLoopInfo>` | タグ由来のループ情報を返す | [例](../../examples/codec_opus/OpusDecoder.md#loop_info) |
| `output_gain_q8` | `i16` | Q7.8 dB 出力ゲイン値を返す | [例](../../examples/codec_opus/OpusDecoder.md#output_gain_q8) |
| `vendor` | `&str` | `OpusTags` の Vendor 文字列を返す | [例](../../examples/codec_opus/OpusDecoder.md#vendor) |
| `total_frames` | `Option<u64>` | 総サンプルフレーム数（判明時）を返す | [例](../../examples/codec_opus/OpusDecoder.md#total_frames) |
| `into_inner` | `R` | デコーダを消費して内部リーダーを取り出す | [例](../../examples/codec_opus/OpusDecoder.md#into_inner) |

**トレイト実装：`AudioDecoder`（`R: CodecRead + CodecSeek`）**

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `stream_info` | `&AudioStreamInfo` | ストリームメタ情報を返す | [例](../../examples/codec_opus/OpusDecoder.md#stream_info) |
| `position_frames` | `u64` | 現在の再生位置（48 kHz フレーム単位）を返す | [例](../../examples/codec_opus/OpusDecoder.md#position_frames) |
| `remaining_frames` | `Option<u64>` | 残フレーム数を返す | [例](../../examples/codec_opus/OpusDecoder.md#remaining_frames) |
| `is_finished` | `bool` | EOS 到達かつ内部 PCM バッファ空かを返す | [例](../../examples/codec_opus/OpusDecoder.md#is_finished) |
| `decode_frames_f32` | `CodecResult<usize>` | インターリーブ `f32` へ復号 | [例](../../examples/codec_opus/OpusDecoder.md#decode_frames_f32) |
| `decode_frames_i16` | `CodecResult<usize>` | インターリーブ `i16` へ復号 | [例](../../examples/codec_opus/OpusDecoder.md#decode_frames_i16) |
| `decode_frames_i32` | `CodecResult<usize>` | インターリーブ左詰め `i32` へ復号 | [例](../../examples/codec_opus/OpusDecoder.md#decode_frames_i32) |
| `decode_frames_f64` | `CodecResult<usize>` | インターリーブ `f64` へ復号 | [例](../../examples/codec_opus/OpusDecoder.md#decode_frames_f64) |
| `seek_to_frame` | `CodecResult<u64>` | 80 ms プリロール収束付きでシーク | [例](../../examples/codec_opus/OpusDecoder.md#seek_to_frame) |
| `reset` | `CodecResult<()>` | 先頭フレーム `0` へリセット | [例](../../examples/codec_opus/OpusDecoder.md#reset) |

## メソッド詳細

### open

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#open)

```rust
pub fn open(reader: R) -> CodecResult<Self>
```

既定の `CodecQuota::new()` を使用してシーク可能な Ogg Opus ストリームを開きます。内部で `open_with_quota(reader, CodecQuota::new())` に委譲します。

- **引数：** `reader: R` — `CodecRead + CodecSeek` を実装した入力リーダー
- **戻り値：** 初期化済み `OpusDecoder<R>`、またはヘッダ・コンテナ検証エラー

### open_with_quota

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#open_with_quota)

```rust
pub fn open_with_quota(reader: R, quota: CodecQuota) -> CodecResult<Self>
```

指定した `CodecQuota` を適用してシーク可能な Ogg Opus ストリームを開きます。破損ページ再同期は無効（`resync_corrupt_pages = false`）です。

- **引数：**
  - `reader: R` — 入力リーダー
  - `quota: CodecQuota` — 上限設定
- **戻り値：** 初期化済み `OpusDecoder<R>`、または検証・クォータエラー

### open_with_options

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#open_with_options)

```rust
pub fn open_with_options(reader: R, options: &OpusDecodeOptions) -> CodecResult<Self>
```

クォータと破損 Ogg ページの CRC 再同期設定を含む [OpusDecodeOptions](./types/OpusDecodeOptions.md) を指定して、シーク可能なストリームを開きます。

- **引数：**
  - `reader: R` — 入力リーダー
  - `options: &OpusDecodeOptions` — デコード詳細オプション
- **戻り値：** 初期化済み `OpusDecoder<R>`、またはエラー

### open_streaming_with_quota

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#open_streaming_with_quota)

```rust
pub fn open_streaming_with_quota(reader: R, quota: CodecQuota) -> CodecResult<Self>
```

`CodecSeek` を実装しない順次読み取りストリームからデコーダを開きます。シークを伴う総フレーム数の事前走査を行わずにヘッダ 2 ページを検証して復号を開始します。

- **引数：**
  - `reader: R` — `CodecRead` 実装リーダー
  - `quota: CodecQuota` — 上限設定
- **戻り値：** 初期化済み `OpusDecoder<R>`、またはエラー

### opus_head

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#opus_head)

```rust
pub const fn opus_head(&self) -> &OpusHead
```

解析済みの `OpusHead` 識別ヘッダ（[OpusHeadAndTags](./types/OpusHeadAndTags.md)）への参照を返します。

### opus_tags

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#opus_tags)

```rust
pub const fn opus_tags(&self) -> &OpusTags
```

解析済みの `OpusTags` コメントヘッダ（[OpusHeadAndTags](./types/OpusHeadAndTags.md)）への参照を返します。

### gapless_info

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#gapless_info)

```rust
pub const fn gapless_info(&self) -> &OpusGaplessInfo
```

`pre_skip`・EOS トリムフレーム数・有効 PCM フレーム数を保持する `OpusGaplessInfo`（[OpusGaplessAndLoop](./types/OpusGaplessAndLoop.md)）への参照を返します。

### loop_info

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#loop_info)

```rust
pub const fn loop_info(&self) -> Option<OpusLoopInfo>
```

`OpusTags` 内のループ関連コメントから抽出された `OpusLoopInfo`（[OpusGaplessAndLoop](./types/OpusGaplessAndLoop.md)）を返します。タグが存在しない場合は `None` です。

### output_gain_q8

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#output_gain_q8)

```rust
pub const fn output_gain_q8(&self) -> i16
```

`OpusHead` に格納された Q7.8 dB 形式の出力ゲイン値を返します。復号出力波形にはこの値が線形倍率へ変換されて適用されます。

### vendor

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#vendor)

```rust
pub fn vendor(&self) -> &str
```

`OpusTags` に格納された Vendor 文字列スライスを返します。

### total_frames

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#total_frames)

```rust
pub const fn total_frames(&self) -> Option<u64>
```

EOS の `granule_position` から `pre_skip` を減算した総有効サンプルフレーム数を返します。ストリーミング開通時など未確定の場合は `None` を返します。

### into_inner

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

デコーダを消費し、内部に保持していたリーダー `R` を返却します。

### stream_info

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

`ContainerFormat::Ogg`・`WaveSampleEncoding::Opus`・`sample_rate = 48_000`・`bits_per_sample = 32`・`samples_per_block = 960` 等を格納した `AudioStreamInfo` を返します。

### position_frames

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#position_frames)

```rust
fn position_frames(&self) -> u64
```

現在の復号済み出力位置（48 kHz 基準のフレーム数）を返します。

### remaining_frames

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>
```

総フレーム数が判明している場合は `total.saturating_sub(pos)` を `Some` で返し、不明な場合は `None` を返します。

### is_finished

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#is_finished)

```rust
fn is_finished(&self) -> bool
```

EOS ページに到達し、かつ内部 PCM バッファに未出力のフレームが残っていない場合に `true` を返します。

### decode_frames_f32

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

`output_gain_q8` を適用し非有限値をサニタイズ済みのインターリーブ `f32` PCM を `out_interleaved` へ書き込み、書き込んだフレーム数を返します。終端到達時は `Ok(0)` を返します。

### decode_frames_i16

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>
```

インターリーブ `i16` PCM へ復号して書き込み、書き込んだフレーム数を返します。

### decode_frames_i32

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

インターリーブ左詰めフルスケール `i32` PCM へ復号して書き込み、書き込んだフレーム数を返します。

### decode_frames_f64

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>
```

インターリーブ `f64` PCM へ復号して書き込み、書き込んだフレーム数を返します。

### seek_to_frame

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>
```

RFC 7845 §4.6 に従い、目標フレームの 80 ms（`OPUS_PREROLL_SAMPLES_48K = 3_840` サンプル）手前までシークしてプリロール復号を行い、内部状態を収束させたうえで目標位置へ合わせます。実際の到達フレーム位置を返します。

### reset

[コード例を見る](../../examples/codec_opus/OpusDecoder.md#reset)

```rust
fn reset(&mut self) -> CodecResult<()>
```

`AudioDecoder` トレイトのデフォルト実装により、`seek_to_frame(0)` を呼び出してストリーム先頭へ戻します。
