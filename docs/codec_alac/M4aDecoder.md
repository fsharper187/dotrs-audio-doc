[仕様トップ](../index.md) > [codec_alac](./index.md) > M4aDecoder ｜ [この型のコード例一覧へ](../../examples/codec_alac/M4aDecoder.md)

# `M4aDecoder`

ISO BMFF / M4A コンテナ内の `soun` 音声トラック抽出と ALAC ストリーミング復号を行うデコーダです。前置・後置 `moov` の両対応、`elst` Edit List トリミング、および累積フレーム二分探索による O(log N) サンプル精度シークに対応し、`AudioDecoder` トレイトを実装します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **公開パス**: `dotrs_audio_codec::M4aDecoder` / `dotrs_audio::codec::M4aDecoder`
- **定義元**: `crates/dotrs-audio-codec/src/m4a/decoder.rs`
- **関連補助型**: [`AlacConfig`](./types/AlacConfig.md)、[`M4aTrackInfo` / `ParsedAudioTrack`](./types/M4aTrackTypes.md)、[`BmffBoxHeader` / `ElstEntry` / `StscEntry` / `SttsEntry`](./types/BmffBoxTypes.md)
- **対応リーダー**: `R: CodecReadSeek`
- **ストリーム情報**: `stream_info()` は `container = ContainerFormat::IsoBmff`、`encoding = WaveSampleEncoding::Alac` を返します。

## 定義 / シグネチャ

```rust
pub struct M4aDecoder<R> { /* 内部フィールド非公開 */ }
```

- 導出トレイト: なし
- トレイト実装: `impl<R: CodecReadSeek> AudioDecoder for M4aDecoder<R>`

## メソッド一覧

### 固有メソッド（`impl<R: CodecReadSeek> M4aDecoder<R>`）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `open` | `CodecResult<Self>` | 最初の対応 ALAC 音声トラックを開きデコーダを構築 | [例](../../examples/codec_alac/M4aDecoder.md#open) |
| `open_track` | `CodecResult<Self>` | 指定した 0-based `soun` トラック番号を開く | [例](../../examples/codec_alac/M4aDecoder.md#open_track) |
| `alac_config` | `&AlacConfig` | 選択中トラックの `AlacConfig` 参照を取得 | [例](../../examples/codec_alac/M4aDecoder.md#alac_config) |
| `track_info` | `&M4aTrackInfo` | 選択中トラックの `M4aTrackInfo` 参照を取得 | [例](../../examples/codec_alac/M4aDecoder.md#track_info) |
| `tracks` | `&[M4aTrackInfo]` | ファイル内で検出された全音声トラック一覧を取得 | [例](../../examples/codec_alac/M4aDecoder.md#tracks) |
| `decode_i32` | `CodecResult<usize>` | 宣言ビット深度の右詰め符号付き生 `i32` へ直接復号 | [例](../../examples/codec_alac/M4aDecoder.md#decode_i32) |
| `into_inner` | `R` | 内部リーダーを取り出し | [例](../../examples/codec_alac/M4aDecoder.md#into_inner) |

### `AudioDecoder` トレイト実装

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `stream_info` | `&AudioStreamInfo` | ストリーム情報を返却 | [例](../../examples/codec_alac/M4aDecoder.md#stream_info) |
| `position_frames` | `u64` | 現在の再生位置（フレーム単位）を返却 | [例](../../examples/codec_alac/M4aDecoder.md#position_frames) |
| `remaining_frames` | `Option<u64>` | 残り有効フレーム数を返却（常に `Some(remaining)`） | [例](../../examples/codec_alac/M4aDecoder.md#remaining_frames) |
| `is_finished` | `bool` | 終端到達済みかを返却 | [例](../../examples/codec_alac/M4aDecoder.md#is_finished) |
| `decode_frames_f32` | `CodecResult<usize>` | サニタイズ済み `f32` へ復号 | [例](../../examples/codec_alac/M4aDecoder.md#decode_frames_f32) |
| `decode_frames_i16` | `CodecResult<usize>` | `i16` へ復号 | [例](../../examples/codec_alac/M4aDecoder.md#decode_frames_i16) |
| `decode_frames_i32` | `CodecResult<usize>` | 左詰めフルスケール `i32` へ復号 | [例](../../examples/codec_alac/M4aDecoder.md#decode_frames_i32) |
| `decode_frames_f64` | `CodecResult<usize>` | `f64` へ復号 | [例](../../examples/codec_alac/M4aDecoder.md#decode_frames_f64) |
| `seek_to_frame` | `CodecResult<u64>` | `elst` 補正込み二分探索でサンプル精度シーク | [例](../../examples/codec_alac/M4aDecoder.md#seek_to_frame) |
| `reset` | `CodecResult<()>` | トレイト既定実装で先頭へ巻き戻し | [例](../../examples/codec_alac/M4aDecoder.md#reset) |

## メソッド詳細

### open

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#open)

```rust
pub fn open(mut reader: R, quota: &CodecQuota) -> CodecResult<Self>
```

コンテナ内で最初に見つかった対応 ALAC 音声トラックを開きます。前置 `moov`・後置 `moov` のどちらでも解析可能です。

### open_track

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#open_track)

```rust
pub fn open_track(
    mut reader: R,
    audio_track_index: usize,
    quota: &CodecQuota,
) -> CodecResult<Self>
```

`soun` 音声トラック内の 0-based 連番 `audio_track_index` を指定して開きます。複数トラックを含むコンテナで特定トラックを選択したい場合に使用します。

### alac_config

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#alac_config)

```rust
pub const fn alac_config(&self) -> &AlacConfig
```

現在選択中トラックの `AlacConfig` への不変参照を返します。

### track_info

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#track_info)

```rust
pub const fn track_info(&self) -> &M4aTrackInfo
```

現在選択中トラックの `M4aTrackInfo` への不変参照を返します。

### tracks

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#tracks)

```rust
pub fn tracks(&self) -> &[M4aTrackInfo]
```

ファイル内で検出された全 `soun` 音声トラック（未対応コーデックを含む）のメタ情報スライスを返します。

### decode_i32

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#decode_i32)

```rust
pub fn decode_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

宣言ビット深度の右詰め符号付き生 `i32` へ直接可逆復号し、復号フレーム数を返します。

### into_inner

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

デコーダを消費して内部のリーダー `R` を返します。

### stream_info

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

`container = ContainerFormat::IsoBmff`、`encoding = WaveSampleEncoding::Alac` を持つストリーム情報の参照を返します。

### position_frames

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#position_frames)

```rust
fn position_frames(&self) -> u64
```

現在の有効フレーム位置を返します。

### remaining_frames

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>
```

残り有効フレーム数を常に `Some(remaining)` で返します。

### is_finished

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#is_finished)

```rust
fn is_finished(&self) -> bool
```

有効フレーム終端まで到達済みの場合に `true` を返します。

### decode_frames_f32

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>
```

サニタイズ済み `f32`（`[-1.0, 1.0]`）へ復号し、実際に書き込んだフレーム数を返します。

### decode_frames_i16

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>
```

`i16` へ復号し、実際に書き込んだフレーム数を返します。

### decode_frames_i32

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>
```

左詰めフルスケール `i32` へ復号し、実際に書き込んだフレーム数を返します。

### decode_frames_f64

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>
```

`f64` へ復号し、実際に書き込んだフレーム数を返します。

### seek_to_frame

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>
```

`elst` プライミング補正込みの累積フレーム二分探索（O(log N)）によりサンプル精度でシークし、実際の移動先フレーム位置を返します。

### reset

[コード例を見る](../../examples/codec_alac/M4aDecoder.md#reset)

```rust
fn reset(&mut self) -> CodecResult<()>
```

`AudioDecoder` トレイト既定実装により `seek_to_frame(0)` で先頭フレームへ巻き戻します。

## 関連リンク

- [M4aEncoder](./M4aEncoder.md)
- [M4aHelpers](./M4aHelpers.md)
- [M4aTrackTypes](./types/M4aTrackTypes.md)
- [BmffBoxTypes](./types/BmffBoxTypes.md)
- [AlacConfig](./types/AlacConfig.md)
- [codec ドメイン](../codec/index.md)
