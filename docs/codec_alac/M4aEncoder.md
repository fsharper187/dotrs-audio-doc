[仕様トップ](../index.md) > [codec_alac](./index.md) > M4aEncoder ｜ [この型のコード例一覧へ](../../examples/codec_alac/M4aEncoder.md)

# `M4aEncoder`

ISO BMFF / M4A（ALAC）ストリーミングエンコーダです。先頭に `ftyp`・予約 8 バイト `free`・`mdat` ヘッダを出力し、`finalize` 時に 4 GiB 超を自動検出して 64-bit `largesize` ヘッダおよび `co64` チャンクオフセット表へ自動昇格します。`AudioEncoder` トレイトを実装します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **公開パス**: `dotrs_audio_codec::M4aEncoder` / `dotrs_audio::codec::M4aEncoder`
- **定義元**: `crates/dotrs-audio-codec/src/m4a/encoder.rs`
- **関連補助型**: [`M4aEncodeOptions`](./types/M4aEncodeOptions.md)、[`AlacEncodeOptions`](./types/AlacEncodeOptions.md)
- **対応ライター**: `W: CodecWriteSeek`
- **大容量自動昇格**: `mdat` ペイロードが 4 GiB を超えた場合、先頭に予約しておいた 8 バイト `free` 領域を使って `mdat` を 64-bit `largesize` ヘッダへ書き換え、`moov` 内のオフセット表も `stco` から `co64` へ自動的に切り替えます。

## 定義 / シグネチャ

```rust
pub struct M4aEncoder<W> { /* 内部フィールド非公開 */ }
```

- 導出トレイト: なし
- トレイト実装: `impl<W: CodecWriteSeek> AudioEncoder for M4aEncoder<W>`

## メソッド一覧

### 固有メソッド（`impl<W: CodecWriteSeek> M4aEncoder<W>`）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `CodecResult<Self>` | `ftyp`・予約 `free`・`mdat` 開始ヘッダを書き出して構築 | [例](../../examples/codec_alac/M4aEncoder.md#create) |
| `encode_i32` | `CodecResult<usize>` | 宣言ビット深度の右詰め符号付き生 `i32` を直接可逆書き込み | [例](../../examples/codec_alac/M4aEncoder.md#encode_i32) |
| `into_inner` | `W` | 内部ライターを取り出し | [例](../../examples/codec_alac/M4aEncoder.md#into_inner) |

### `AudioEncoder` トレイト実装

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `stream_info` | `&AudioStreamInfo` | 出力ストリーム情報を返却 | [例](../../examples/codec_alac/M4aEncoder.md#stream_info) |
| `written_frames` | `u64` | 書き込み済み総フレーム数を返却 | [例](../../examples/codec_alac/M4aEncoder.md#written_frames) |
| `is_finalized` | `bool` | `finalize` 済みかを返却 | [例](../../examples/codec_alac/M4aEncoder.md#is_finalized) |
| `encode_frames_f32` | `CodecResult<usize>` | `f32` フレームを符号化して書き込み | [例](../../examples/codec_alac/M4aEncoder.md#encode_frames_f32) |
| `encode_frames_i16` | `CodecResult<usize>` | `i16` フレームを符号化して書き込み | [例](../../examples/codec_alac/M4aEncoder.md#encode_frames_i16) |
| `encode_frames_i32` | `CodecResult<usize>` | 左詰めフルスケール `i32` フレームを符号化して書き込み | [例](../../examples/codec_alac/M4aEncoder.md#encode_frames_i32) |
| `encode_frames_f64` | `CodecResult<usize>` | `f64` フレームを符号化して書き込み | [例](../../examples/codec_alac/M4aEncoder.md#encode_frames_f64) |
| `encode_silence_frames` | `CodecResult<u64>` | トレイト既定実装で無音データを書き込み | [例](../../examples/codec_alac/M4aEncoder.md#encode_silence_frames) |
| `finalize` | `CodecResult<AudioStreamInfo>` | `mdat` サイズ更新と後置 `moov` 書き出しを実行して確定 | [例](../../examples/codec_alac/M4aEncoder.md#finalize) |

## メソッド詳細

### create

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#create)

```rust
pub fn create(mut writer: W, options: &M4aEncodeOptions) -> CodecResult<Self>
```

シーク可能ライターへ `ftyp`、予約 8 バイト `free`、および `mdat` 開始ヘッダを書き出し、ALAC エンコード用の `M4aEncoder` を構築します。

### encode_i32

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#encode_i32)

```rust
pub fn encode_i32(&mut self, interleaved_raw: &[i32]) -> CodecResult<usize>
```

宣言ビット深度の右詰め符号付き生 `i32` インターリーブ PCM を直接可逆書き込みし、処理フレーム数を返します。

### into_inner

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

エンコーダを消費して内部ライター `W` を返します。

### stream_info

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

出力ストリーム情報の参照を返します。

### written_frames

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#written_frames)

```rust
fn written_frames(&self) -> u64
```

これまでに書き込まれた総サンプルフレーム数を返します。

### is_finalized

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#is_finalized)

```rust
fn is_finalized(&self) -> bool
```

`finalize` が完了している場合に `true` を返します。

### encode_frames_f32

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#encode_frames_f32)

```rust
fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>
```

インターリーブ `f32` フレームをサニタイズして符号化・書き込み、処理したフレーム数を返します。

### encode_frames_i16

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#encode_frames_i16)

```rust
fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>
```

インターリーブ `i16` フレームを符号化・書き込み、処理したフレーム数を返します。

### encode_frames_i32

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#encode_frames_i32)

```rust
fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>
```

左詰めフルスケール `i32` インターリーブフレームを符号化・書き込み、処理したフレーム数を返します。

### encode_frames_f64

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#encode_frames_f64)

```rust
fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>
```

インターリーブ `f64` フレームをサニタイズして符号化・書き込み、処理したフレーム数を返します。

### encode_silence_frames

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#encode_silence_frames)

```rust
fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>
```

`AudioEncoder` トレイト既定実装により指定フレーム数分の無音データを書き込みます。

### finalize

[コード例を見る](../../examples/codec_alac/M4aEncoder.md#finalize)

```rust
fn finalize(&mut self) -> CodecResult<AudioStreamInfo>
```

未フラッシュパケットを出力し、`mdat` サイズを更新（4 GiB 超過時は予約 `free` を利用して 64-bit `largesize` ヘッダへ自動昇格）したうえで、後置 `moov`（チャンクオフセット表は `stco` または `co64` を自動選択）を書き出して確定します。

## 関連リンク

- [M4aDecoder](./M4aDecoder.md)
- [M4aHelpers](./M4aHelpers.md)
- [M4aEncodeOptions](./types/M4aEncodeOptions.md)
- [AlacEncodeOptions](./types/AlacEncodeOptions.md)
- [codec ドメイン](../codec/index.md)
