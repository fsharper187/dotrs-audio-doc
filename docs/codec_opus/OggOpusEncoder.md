[仕様トップ](../index.md) > [codec_opus](./index.md) > OggOpusEncoder ｜ [この型のコード例一覧へ](../../examples/codec_opus/OggOpusEncoder.md)

# OggOpusEncoder

RFC 7845 / RFC 6716 準拠の Ogg Opus ストリーミングエンコーダです。`OggMuxer<W>` を内部保持し、`OpusHead` BOS 単独ページ・`OpusTags` 独立ページ・任意入力レートから 48 kHz への Catmull-Rom 補間リサンプル・`pre_skip` 先頭遅延補償（`pre_skip.saturating_sub(120)` フレームのゼロ前置）・サンプル精度 EOS `granule_position` トリムを一貫管理します。

- **クレート／モジュール：** `dotrs_audio_codec::OggOpusEncoder`（定義元：`opus::ogg_encoder`）
- **必要な Cargo Feature：** `opus`（暗黙で `ogg` 有効）
- **関連補助型：** [OpusEncodeOptions](./types/OpusEncodeOptions.md), [OpusHeadAndTags](./types/OpusHeadAndTags.md), [OpusEncoderEnums](./types/OpusEncoderEnums.md)

## 型定義・マッピング既定挙動

```rust
pub struct OggOpusEncoder<W> { /* 内部フィールド非公開 */ }
```

- `options.mapping_family_override` が `None` の場合、チャンネル数に応じて `mapping_family` を自動選択します。
  - `1..=2`：Family `0`（RTP / 標準ステレオ・モノラル）
  - `3..=8`：Family `1`（Vorbis 順サラウンド配置）
  - `9..=255`：Family `255`（未定義独立チャネル群）

## メソッド一覧

**固有メソッド（`W: CodecWrite`）**

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `CodecResult<Self>` | 各種設定とクォータを検証しヘッダ 2 ページを即時書き出して構築 | [例](../../examples/codec_opus/OggOpusEncoder.md#create) |
| `create_default` | `CodecResult<Self>` | 既定 `CodecQuota::new()` で構築 | [例](../../examples/codec_opus/OggOpusEncoder.md#create_default) |
| `opus_head` | `&OpusHead` | 書き出した `OpusHead` 情報を返す | [例](../../examples/codec_opus/OggOpusEncoder.md#opus_head) |
| `opus_tags` | `&OpusTags` | 書き出した `OpusTags` 情報を返す | [例](../../examples/codec_opus/OggOpusEncoder.md#opus_tags) |
| `into_inner` | `W` | エンコーダを消費して内部ライターを取り出す | [例](../../examples/codec_opus/OggOpusEncoder.md#into_inner) |

**トレイト実装：`AudioEncoder`（`W: CodecWrite`）**

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `stream_info` | `&AudioStreamInfo` | 出力ストリーム情報（48 kHz・`WaveSampleEncoding::Opus`）を返す | [例](../../examples/codec_opus/OggOpusEncoder.md#stream_info) |
| `written_frames` | `u64` | これまでに受け付けた入力フレーム総数を返す | [例](../../examples/codec_opus/OggOpusEncoder.md#written_frames) |
| `is_finalized` | `bool` | `finalize` 完了済みかを返す | [例](../../examples/codec_opus/OggOpusEncoder.md#is_finalized) |
| `encode_frames_f32` | `CodecResult<usize>` | インターリーブ `f32` フレームを符号化 | [例](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_f32) |
| `encode_frames_i16` | `CodecResult<usize>` | インターリーブ `i16` フレームを符号化 | [例](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_i16) |
| `encode_frames_i32` | `CodecResult<usize>` | インターリーブ左詰め `i32` フレームを符号化 | [例](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_i32) |
| `encode_frames_f64` | `CodecResult<usize>` | インターリーブ `f64` フレームを符号化 | [例](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_f64) |
| `encode_silence_frames` | `CodecResult<u64>` | 指定フレーム数の無音を符号化（デフォルト実装） | [例](../../examples/codec_opus/OggOpusEncoder.md#encode_silence_frames) |
| `finalize` | `CodecResult<AudioStreamInfo>` | リサンプラフラッシュ・端数パディング・EOS 確定 | [例](../../examples/codec_opus/OggOpusEncoder.md#finalize) |

## メソッド詳細

### create

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#create)

```rust
pub fn create(
    writer: W,
    sample_rate: u32,
    channels: u16,
    options: OggOpusEncodeOptions,
    quota: CodecQuota,
) -> CodecResult<Self>
```

ライター・入力サンプルレート・チャンネル数（`1..=255`）・[OggOpusEncodeOptions](./types/OpusEncodeOptions.md)・`CodecQuota` を検証し、`OpusHead` BOS 単独ページおよび `OpusTags` 独立ページを即時書き出してエンコーダを構築します。構築後は正確なページ連番から `OggMuxer` を継続します。

### create_default

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#create_default)

```rust
pub fn create_default(
    writer: W,
    sample_rate: u32,
    channels: u16,
    options: OggOpusEncodeOptions,
) -> CodecResult<Self>
```

既定の `CodecQuota::new()` を指定して `create` に委譲します。

### opus_head

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#opus_head)

```rust
pub const fn opus_head(&self) -> &OpusHead
```

先頭 BOS ページへ書き出した `OpusHead`（[OpusHeadAndTags](./types/OpusHeadAndTags.md)）への参照を返します。

### opus_tags

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#opus_tags)

```rust
pub const fn opus_tags(&self) -> &OpusTags
```

ヘッダ 2 ページ目へ書き出した `OpusTags`（[OpusHeadAndTags](./types/OpusHeadAndTags.md)）への参照を返します。

### into_inner

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

エンコーダを消費して内部のライター `W` を取り出します。確定済み Ogg ストリームを得るには、呼び出し前に `finalize()` を完了させてください。

### stream_info

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

出力ストリーム情報（48 kHz・`WaveSampleEncoding::Opus`）への参照を返します。

### written_frames

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#written_frames)

```rust
fn written_frames(&self) -> u64
```

これまでに `encode_frames_*` 系メソッドで受け付けた入力サンプルレート基準の総フレーム数を返します。

### is_finalized

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#is_finalized)

```rust
fn is_finalized(&self) -> bool
```

`finalize()` による EOS ページ確定が完了済みであれば `true` を返します。

### encode_frames_f32

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_f32)

```rust
fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>
```

インターリーブ `f32` PCM を符号化して Ogg ページへ出力し、処理した入力フレーム数を返します。`finalize()` 完了後に呼び出すと `CodecErrorKind::AlreadyFinalized` を返します。

### encode_frames_i16

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_i16)

```rust
fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>
```

インターリーブ `i16` PCM を `f32` へ正規化変換して符号化し、処理した入力フレーム数を返します。

### encode_frames_i32

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_i32)

```rust
fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>
```

インターリーブ左詰めフルスケール `i32` PCM を `f32` へ変換して符号化し、処理した入力フレーム数を返します。

### encode_frames_f64

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#encode_frames_f64)

```rust
fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>
```

インターリーブ `f64` PCM をサニタイズ済み `f32` へ変換して符号化し、処理した入力フレーム数を返します。

### encode_silence_frames

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#encode_silence_frames)

```rust
fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>
```

`AudioEncoder` トレイトのデフォルト実装により、指定フレーム数の無音データを符号化して処理フレーム数を返します。

### finalize

[コード例を見る](../../examples/codec_opus/OggOpusEncoder.md#finalize)

```rust
fn finalize(&mut self) -> CodecResult<AudioStreamInfo>
```

リサンプラ末尾フラッシュ・端数フレームのゼロパディング・`eos_granule = pre_skip + total_frames_48k` での EOS パケット確定を実行し、最終的な `AudioStreamInfo` を返します。
