[仕様トップ](../index.md) > [codec_alac](./index.md) > CafEncoder ｜ [この型のコード例一覧へ](../../examples/codec_alac/CafEncoder.md)

# `CafEncoder`

Apple Core Audio Format（`.caf`）ストリーミングエンコーダです。ALAC 可逆圧縮および非圧縮 Linear PCM 11 形式に対応し、`AudioEncoder` トレイトを実装します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **公開パス**: `dotrs_audio_codec::CafEncoder` / `dotrs_audio::codec::CafEncoder`
- **定義元**: `crates/dotrs-audio-codec/src/caf/encoder.rs`
- **関連補助型**: [`CafEncodeOptions` / `CafOutputEncoding`](./types/CafEncodeOptions.md)
- **対応ライター**: `W: CodecWriteSeek`（メモリ上は `VecWriter`、ファイル I/O は `feature = "fs"` 下の `FileWriter`）
- **確定処理**: `finalize` 呼び出し時に未フラッシュの ALAC パケット書き出し、`data` / `kuki` チャンクサイズ・統計情報の書き戻し、`pakt` チャンク追記を行います。

## 定義 / シグネチャ

```rust
pub struct CafEncoder<W> { /* 内部フィールド非公開 */ }
```

- 導出トレイト: なし
- トレイト実装: `impl<W: CodecWriteSeek> AudioEncoder for CafEncoder<W>`

## メソッド一覧

### 固有メソッド（`impl<W: CodecWriteSeek> CafEncoder<W>`）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `CodecResult<Self>` | CAF ヘッダ等を書き出してエンコーダを構築 | [例](../../examples/codec_alac/CafEncoder.md#create) |
| `encode_i32` | `CodecResult<usize>` | ALAC 右詰め生 `i32`（LPCM 左詰め `i32`）を直接書き込み | [例](../../examples/codec_alac/CafEncoder.md#encode_i32) |
| `into_inner` | `W` | 内部ライターを取り出し | [例](../../examples/codec_alac/CafEncoder.md#into_inner) |

### `AudioEncoder` トレイト実装

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `stream_info` | `&AudioStreamInfo` | 出力ストリーム情報を返却 | [例](../../examples/codec_alac/CafEncoder.md#stream_info) |
| `written_frames` | `u64` | 書き込み済み総フレーム数を返却 | [例](../../examples/codec_alac/CafEncoder.md#written_frames) |
| `is_finalized` | `bool` | `finalize` 済みかを返却 | [例](../../examples/codec_alac/CafEncoder.md#is_finalized) |
| `encode_frames_f32` | `CodecResult<usize>` | `f32` フレームを符号化して書き込み | [例](../../examples/codec_alac/CafEncoder.md#encode_frames_f32) |
| `encode_frames_i16` | `CodecResult<usize>` | `i16` フレームを符号化して書き込み | [例](../../examples/codec_alac/CafEncoder.md#encode_frames_i16) |
| `encode_frames_i32` | `CodecResult<usize>` | 左詰めフルスケール `i32` フレームを符号化して書き込み | [例](../../examples/codec_alac/CafEncoder.md#encode_frames_i32) |
| `encode_frames_f64` | `CodecResult<usize>` | `f64` フレームを符号化して書き込み | [例](../../examples/codec_alac/CafEncoder.md#encode_frames_f64) |
| `encode_silence_frames` | `CodecResult<u64>` | トレイト既定実装で指定フレーム数分の無音を書き込み | [例](../../examples/codec_alac/CafEncoder.md#encode_silence_frames) |
| `finalize` | `CodecResult<AudioStreamInfo>` | 未フラッシュパケット・サイズ・`pakt` を確定してフラッシュ | [例](../../examples/codec_alac/CafEncoder.md#finalize) |

## メソッド詳細

### create

[コード例を見る](../../examples/codec_alac/CafEncoder.md#create)

```rust
pub fn create(mut writer: W, options: &CafEncodeOptions) -> CodecResult<Self>
```

シーク可能ライターへ CAF ファイルヘッダ、`desc` チャンク、`kuki` チャンク（ALAC 時）、`info` チャンク（存在時）、および `data` チャンク開始部を書き出してエンコーダを構築します。

### encode_i32

[コード例を見る](../../examples/codec_alac/CafEncoder.md#encode_i32)

```rust
pub fn encode_i32(&mut self, interleaved_raw: &[i32]) -> CodecResult<usize>
```

ALAC 時は宣言ビット深度の右詰め符号付き生 `i32`、LPCM 時は左詰め `i32` を直接書き込み、書き込んだフレーム数を返します。

### into_inner

[コード例を見る](../../examples/codec_alac/CafEncoder.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

エンコーダを消費して内部のライター `W` を返します。

### stream_info

[コード例を見る](../../examples/codec_alac/CafEncoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

出力ストリーム情報の参照を返します。

### written_frames

[コード例を見る](../../examples/codec_alac/CafEncoder.md#written_frames)

```rust
fn written_frames(&self) -> u64
```

これまでにエンコーダへ書き込まれた総サンプルフレーム数を返します。

### is_finalized

[コード例を見る](../../examples/codec_alac/CafEncoder.md#is_finalized)

```rust
fn is_finalized(&self) -> bool
```

`finalize` が完了している場合に `true` を返します。

### encode_frames_f32

[コード例を見る](../../examples/codec_alac/CafEncoder.md#encode_frames_f32)

```rust
fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>
```

インターリーブ `f32` フレームをサニタイズして符号化・書き込み、処理したフレーム数を返します。

### encode_frames_i16

[コード例を見る](../../examples/codec_alac/CafEncoder.md#encode_frames_i16)

```rust
fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>
```

インターリーブ `i16` フレームを符号化・書き込み、処理したフレーム数を返します。

### encode_frames_i32

[コード例を見る](../../examples/codec_alac/CafEncoder.md#encode_frames_i32)

```rust
fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>
```

左詰めフルスケール `i32` インターリーブフレームを符号化・書き込み、処理したフレーム数を返します。

### encode_frames_f64

[コード例を見る](../../examples/codec_alac/CafEncoder.md#encode_frames_f64)

```rust
fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>
```

インターリーブ `f64` フレームをサニタイズして符号化・書き込み、処理したフレーム数を返します。

### encode_silence_frames

[コード例を見る](../../examples/codec_alac/CafEncoder.md#encode_silence_frames)

```rust
fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>
```

`AudioEncoder` トレイト既定実装により、指定した `frames` 分の無音サンプルを書き込みます。

### finalize

[コード例を見る](../../examples/codec_alac/CafEncoder.md#finalize)

```rust
fn finalize(&mut self) -> CodecResult<AudioStreamInfo>
```

未フラッシュ ALAC パケットの書き出し、`data` チャンク長更新、`kuki` 統計更新（`max_frame_bytes` / `avg_bit_rate`）、および `pakt` チャンク追記を実行し、確定した `AudioStreamInfo` を返します。

## 関連リンク

- [CafDecoder](./CafDecoder.md)
- [CafHelpers](./CafHelpers.md)
- [CafEncodeOptions](./types/CafEncodeOptions.md)
- [codec ドメイン](../codec/index.md)
