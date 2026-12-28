[仕様トップ](../index.md) > [codec_alac](./index.md) > CafDecoder ｜ [この型のコード例一覧へ](../../examples/codec_alac/CafDecoder.md)

# `CafDecoder`

Apple Core Audio Format（`.caf`）ストリーミングデコーダです。ALAC 可逆圧縮に加え、非圧縮 Linear PCM 11 形式（I8、I16/I24/I32 BE/LE、IEEE Float 32/64 BE/LE）に対応し、`AudioDecoder` トレイトを実装します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **公開パス**: `dotrs_audio_codec::CafDecoder` / `dotrs_audio::codec::CafDecoder`
- **定義元**: `crates/dotrs-audio-codec/src/caf/decoder.rs`
- **関連補助型**: [`AlacConfig`](./types/AlacConfig.md)、[`CafAudioDescription` / `CafPacketTable` / `ParsedCafContainer`](./types/CafContainerTypes.md)
- **対応リーダー**: `R: CodecReadSeek`（メモリ上は `SliceReader`、ファイル I/O は `feature = "fs"` 下の `FileReader`）
- **可逆生整数出力**: `decode_i32` は ALAC 時に宣言ビット深度の右詰め符号付き生 `i32`、LPCM 時に左詰め `i32` を返します。`AudioDecoder::decode_frames_i32` は常に左詰めフルスケール `i32` です。

## 定義 / シグネチャ

```rust
pub struct CafDecoder<R> { /* 内部フィールド非公開 */ }
```

- 導出トレイト: なし
- トレイト実装: `impl<R: CodecReadSeek> AudioDecoder for CafDecoder<R>`

## メソッド一覧

### 固有メソッド（`impl<R: CodecReadSeek> CafDecoder<R>`）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `open` | `CodecResult<Self>` | シーク可能リーダーから CAF コンテナを開きデコーダを構築 | [例](../../examples/codec_alac/CafDecoder.md#open) |
| `alac_config` | `Option<&AlacConfig>` | ALAC 符号化時の `AlacConfig` 参照を取得 | [例](../../examples/codec_alac/CafDecoder.md#alac_config) |
| `info_entries` | `&[(String, String)]` | `info` チャンクの Key-Value エントリ一覧を取得 | [例](../../examples/codec_alac/CafDecoder.md#info_entries) |
| `channel_layout_tag` | `Option<u32>` | `chan` レイアウトタグを取得 | [例](../../examples/codec_alac/CafDecoder.md#channel_layout_tag) |
| `decode_i32` | `CodecResult<usize>` | ALAC 右詰め生 `i32`（LPCM 左詰め `i32`）へ直接復号 | [例](../../examples/codec_alac/CafDecoder.md#decode_i32) |
| `into_inner` | `R` | 内部リーダーを取り出し | [例](../../examples/codec_alac/CafDecoder.md#into_inner) |

### `AudioDecoder` トレイト実装

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `stream_info` | `&AudioStreamInfo` | ストリーム情報を返却 | [例](../../examples/codec_alac/CafDecoder.md#stream_info) |
| `position_frames` | `u64` | 現在の再生位置（フレーム単位）を返却 | [例](../../examples/codec_alac/CafDecoder.md#position_frames) |
| `remaining_frames` | `Option<u64>` | 残りフレーム数を返却 | [例](../../examples/codec_alac/CafDecoder.md#remaining_frames) |
| `is_finished` | `bool` | 終端到達済みかを返却 | [例](../../examples/codec_alac/CafDecoder.md#is_finished) |
| `decode_frames_f32` | `CodecResult<usize>` | サニタイズ済み `f32`（`[-1.0, 1.0]`）へ復号 | [例](../../examples/codec_alac/CafDecoder.md#decode_frames_f32) |
| `decode_frames_i16` | `CodecResult<usize>` | `i16` へ復号 | [例](../../examples/codec_alac/CafDecoder.md#decode_frames_i16) |
| `decode_frames_i32` | `CodecResult<usize>` | 左詰めフルスケール `i32` へ復号 | [例](../../examples/codec_alac/CafDecoder.md#decode_frames_i32) |
| `decode_frames_f64` | `CodecResult<usize>` | `f64` へ復号 | [例](../../examples/codec_alac/CafDecoder.md#decode_frames_f64) |
| `seek_to_frame` | `CodecResult<u64>` | サンプルフレーム精度でシーク | [例](../../examples/codec_alac/CafDecoder.md#seek_to_frame) |
| `reset` | `CodecResult<()>` | トレイト既定実装で先頭フレームへ巻き戻し | [例](../../examples/codec_alac/CafDecoder.md#reset) |

## メソッド詳細

### open

[コード例を見る](../../examples/codec_alac/CafDecoder.md#open)

```rust
pub fn open(mut reader: R, quota: &CodecQuota) -> CodecResult<Self>
```

シーク可能リーダーから CAF コンテナを解析してデコーダを開きます。不正マジック・未対応バージョン・不正チャンク・クォータ超過時はエラーを返します。

### alac_config

[コード例を見る](../../examples/codec_alac/CafDecoder.md#alac_config)

```rust
pub const fn alac_config(&self) -> Option<&AlacConfig>
```

ALAC 符号化コンテナでは `Some(&AlacConfig)`、非圧縮 LPCM コンテナでは `None` を返します。

### info_entries

[コード例を見る](../../examples/codec_alac/CafDecoder.md#info_entries)

```rust
pub fn info_entries(&self) -> &[(String, String)]
```

CAF `info` チャンクから読み取った Key-Value 文字列ペアのスライスを返します。`info` チャンクが存在しない場合は空スライスです。

### channel_layout_tag

[コード例を見る](../../examples/codec_alac/CafDecoder.md#channel_layout_tag)

```rust
pub const fn channel_layout_tag(&self) -> Option<u32>
```

CAF `chan` チャンクまたは `kuki` 内レイアウトタグから取得したレイアウトタグを返します（存在しない場合は `None`）。

### decode_i32

[コード例を見る](../../examples/codec_alac/CafDecoder.md#decode_i32)

```rust
pub fn decode_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

ALAC 時は宣言ビット深度の右詰め符号付き生 `i32`、LPCM 時は左詰め `i32` へ直接復号し、復号フレーム数を返します。終端到達時は `Ok(0)` を返します。

### into_inner

[コード例を見る](../../examples/codec_alac/CafDecoder.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

デコーダを消費して内部のリーダー `R` を返します。

### stream_info

[コード例を見る](../../examples/codec_alac/CafDecoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

解析されたストリームメタ情報（サンプルレート・チャンネル数・ビット深度・コンテナ形式・符号化種別等）の参照を返します。

### position_frames

[コード例を見る](../../examples/codec_alac/CafDecoder.md#position_frames)

```rust
fn position_frames(&self) -> u64
```

現在の復号・再生位置をフレーム単位で返します。

### remaining_frames

[コード例を見る](../../examples/codec_alac/CafDecoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>
```

残りフレーム数を返します。総フレーム数が不明なコンテナでは `None` を返します。

### is_finished

[コード例を見る](../../examples/codec_alac/CafDecoder.md#is_finished)

```rust
fn is_finished(&self) -> bool
```

ストリーム終端まで復号し終えている場合に `true` を返します。

### decode_frames_f32

[コード例を見る](../../examples/codec_alac/CafDecoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

サニタイズ済み `f32`（`[-1.0, 1.0]`）のインターリーブ PCM へ復号し、実際に書き込んだフレーム数を返します。

### decode_frames_i16

[コード例を見る](../../examples/codec_alac/CafDecoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>
```

`i16` のインターリーブ PCM へ復号し、実際に書き込んだフレーム数を返します。

### decode_frames_i32

[コード例を見る](../../examples/codec_alac/CafDecoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

左詰めフルスケール `i32` のインターリーブ PCM へ復号し、実際に書き込んだフレーム数を返します。

### decode_frames_f64

[コード例を見る](../../examples/codec_alac/CafDecoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>
```

`f64` のインターリーブ PCM へ復号し、実際に書き込んだフレーム数を返します。

### seek_to_frame

[コード例を見る](../../examples/codec_alac/CafDecoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>
```

サンプルフレーム精度で `target_frame` へシークし、実際の移動先フレーム位置を返します。

### reset

[コード例を見る](../../examples/codec_alac/CafDecoder.md#reset)

```rust
fn reset(&mut self) -> CodecResult<()>
```

`AudioDecoder` トレイト既定実装により `seek_to_frame(0)` を呼び出して先頭へ巻き戻します。

## 関連リンク

- [CafEncoder](./CafEncoder.md)
- [CafHelpers](./CafHelpers.md)
- [CafContainerTypes](./types/CafContainerTypes.md)
- [AlacConfig](./types/AlacConfig.md)
- [codec ドメイン](../codec/index.md)
