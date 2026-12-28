[仕様トップ](../index.md) > [codec_vorbis](./index.md) > VorbisEncoder ｜ [この型のコード例一覧へ](../../examples/codec_vorbis/VorbisEncoder.md)

# VorbisEncoder

Xiph.Org Vorbis I 仕様準拠の Ogg Vorbis I ストリーミングエンコーダ `OggVorbisEncoder<W>` および短縮型エイリアス `VorbisEncoder<W>` を提供するページです。外部クレート依存ゼロ・`#![no_std]`・`#![forbid(unsafe_code)]` で実装されています。

- **収録公開シンボル（2 件）**: `OggVorbisEncoder`, `VorbisEncoder`
- **公開パス**: `dotrs_audio_codec::{OggVorbisEncoder, VorbisEncoder}` / `dotrs_audio::codec::{OggVorbisEncoder, VorbisEncoder}`
- **必要 Feature**: `dotrs-audio-codec`: `vorbis`（自動的に `ogg` を有効化） / `dotrs-audio`: `codec-vorbis`
- **ライセンス**: `MITNC-1.0 OR Commercial`
- **関連補助型**: [`VorbisEncodeOptions`・`VorbisBlockMode`](./types/VorbisEncodeOptions.md) / [`VorbisIdentHeader`](./types/VorbisIdentAndSetup.md) / [`VorbisComment`](./types/VorbisCommentAndLoop.md)
- **関連ドメイン**: [`codec_core`](../codec/index.md)（`AudioEncoder`・`CodecWrite`） / [`codec_ogg`](../codec_ogg/index.md)（`OggMuxer`）

## シグネチャとトレイト実装

```rust
pub struct OggVorbisEncoder<W> { /* 内部フィールド非公開 */ }

pub type VorbisEncoder<W> = OggVorbisEncoder<W>;
```

- **内部構造**: `OggMuxer<W>` と非ジェネリック符号化コアを保持します。
- **標準 Derive**: なし
- **トレイト実装**: `impl<W: CodecWrite> AudioEncoder for OggVorbisEncoder<W>`（`VorbisEncoder<W>` と同一）

## 公開 API 一覧

| メソッド / 型 | 区分 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | 固有 | `CodecResult<Self>` | 3 種ヘッダを書き出しエンコーダを構築 | [例](../../examples/codec_vorbis/VorbisEncoder.md#create) |
| `ident_header` | 固有 | `&VorbisIdentHeader` | 書き出した Identification ヘッダを取得 | [例](../../examples/codec_vorbis/VorbisEncoder.md#ident_header) |
| `comments` | 固有 | `&VorbisComment` | 書き出した Comment メタデータを取得 | [例](../../examples/codec_vorbis/VorbisEncoder.md#comments) |
| `short_blocks_emitted` | 固有 | `u64` | 送出済み短ブロック（Mode 0 / 固定長）数 | [例](../../examples/codec_vorbis/VorbisEncoder.md#short_blocks_emitted) |
| `long_blocks_emitted` | 固有 | `u64` | 送出済み長ブロック（Mode 1）数 | [例](../../examples/codec_vorbis/VorbisEncoder.md#long_blocks_emitted) |
| `into_inner` | 固有 | `W` | エンコーダを消費し内部ライターを返却 | [例](../../examples/codec_vorbis/VorbisEncoder.md#into_inner) |
| `stream_info` | `AudioEncoder` | `&AudioStreamInfo` | 出力ストリーム情報を取得 | [例](../../examples/codec_vorbis/VorbisEncoder.md#stream_info) |
| `written_frames` | `AudioEncoder` | `u64` | これまで受け付けたフレーム数 | [例](../../examples/codec_vorbis/VorbisEncoder.md#written_frames) |
| `is_finalized` | `AudioEncoder` | `bool` | EOS 確定済みかを判定 | [例](../../examples/codec_vorbis/VorbisEncoder.md#is_finalized) |
| `encode_frames_f32` | `AudioEncoder` | `CodecResult<usize>` | インターリーブ `f32` PCM を符号化 | [例](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_f32) |
| `encode_frames_i16` | `AudioEncoder` | `CodecResult<usize>` | インターリーブ `i16` PCM を符号化 | [例](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_i16) |
| `encode_frames_i32` | `AudioEncoder` | `CodecResult<usize>` | インターリーブ左詰め `i32` PCM を符号化 | [例](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_i32) |
| `encode_frames_f64` | `AudioEncoder` | `CodecResult<usize>` | インターリーブ `f64` PCM を符号化 | [例](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_f64) |
| `finalize` | `AudioEncoder` | `CodecResult<AudioStreamInfo>` | 残余をフラッシュし EOS ページを確定 | [例](../../examples/codec_vorbis/VorbisEncoder.md#finalize) |
| `VorbisEncoder` | 型エイリアス | `OggVorbisEncoder<W>` | `OggVorbisEncoder<W>` の短縮別名 | [例](../../examples/codec_vorbis/VorbisEncoder.md#vorbisencoder_alias) |

## メソッド・型詳細

### create

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#create)

```rust
pub fn create(
    writer: W,
    sample_rate: u32,
    channels: u16,
    options: &VorbisEncodeOptions,
) -> CodecResult<Self>
```

指定ライター・サンプルレート・チャンネル数・[`VorbisEncodeOptions`](./types/VorbisEncodeOptions.md) を検証し、Packet 1（Identification）・Packet 2（Comment）・Packet 3（Setup）を Ogg ページへ書き出してエンコーダを構築します。

- **境界条件**: `W: CodecWrite`、サンプルレート `1..=200_000` Hz、チャンネル数 `1..=8`、品質 `-0.1..=1.0` の有限値。
- **エラー条件**: 引数範囲外・コメントキー不正・ブロックサイズ不正・書き込み失敗・クォータ超過時に `Err(CodecError)` を返します。

### ident_header

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#ident_header)

```rust
pub const fn ident_header(&self) -> &VorbisIdentHeader
```

構築時に書き出した [`VorbisIdentHeader`](./types/VorbisIdentAndSetup.md) への不変参照を返します。

### comments

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#comments)

```rust
pub const fn comments(&self) -> &VorbisComment
```

構築時に書き出した [`VorbisComment`](./types/VorbisCommentAndLoop.md) への不変参照を返します。

### short_blocks_emitted

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#short_blocks_emitted)

```rust
pub const fn short_blocks_emitted(&self) -> u64
```

これまでに送出した短ブロック（Mode 0 または固定ブロック長モードのブロック）数を返します。

### long_blocks_emitted

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#long_blocks_emitted)

```rust
pub const fn long_blocks_emitted(&self) -> u64
```

これまでに送出した長ブロック（Mode 1）数を返します。固定ブロック長モードでは常に `0` になります。

### into_inner

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

エンコーダを消費して内部のライター `W` を取り出します。有効な Ogg Vorbis ストリームを完成させるには、事前に `finalize()` を呼び出してください。

### stream_info

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

出力ストリームのサンプルレート・チャネル数・コンテナ形式・符号化形式を保持する `AudioStreamInfo` への参照を返します。

### written_frames

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#written_frames)

```rust
fn written_frames(&self) -> u64
```

これまでにエンコーダへ投入された合計サンプルフレーム数を返します。

### is_finalized

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#is_finalized)

```rust
fn is_finalized(&self) -> bool
```

`finalize()` により終端フラッシュおよび EOS ページの書き出しが完了している場合に `true` を返します。

### encode_frames_f32

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_f32)

```rust
fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>
```

インターリーブ `f32` PCM データを投入し、受け付けたフレーム数を返します。ハイブリッドモード時は 64 サンプルサブブロック単位の過渡検出で短長ブロックを切り替えます。

### encode_frames_i16

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_i16)

```rust
fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>
```

インターリーブ `i16` PCM データを `f32` へ変換して符号化し、受け付けたフレーム数を返します。

### encode_frames_i32

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_i32)

```rust
fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>
```

インターリーブ左詰めフルスケール `i32` PCM データを `f32` へ変換して符号化し、受け付けたフレーム数を返します。

### encode_frames_f64

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#encode_frames_f64)

```rust
fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>
```

インターリーブ `f64` PCM データを `f32` へ変換して符号化し、受け付けたフレーム数を返します。

### finalize

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#finalize)

```rust
fn finalize(&mut self) -> CodecResult<AudioStreamInfo>
```

内部バッファに残っている末尾サンプルをフラッシュし、正確な Granule Position を付与した EOS ページを書き出してストリームを確定します。

### vorbisencoder_alias

[コード例を見る](../../examples/codec_vorbis/VorbisEncoder.md#vorbisencoder_alias)

```rust
pub type VorbisEncoder<W> = OggVorbisEncoder<W>;
```

`OggVorbisEncoder<W>` の短縮型エイリアスです。すべての固有メソッドおよび `AudioEncoder` トレイト実装をそのまま利用できます。
