[仕様トップ](../index.md) > [codec_smf](./index.md) > SmfDecoder ｜ [この型のコード例一覧へ](../../examples/codec_smf/SmfDecoder.md)

# `SmfDecoder`

- クレート／公開経路：`dotrs_audio_codec::SmfDecoder` / `dotrs_audio::codec::SmfDecoder`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/decoder.rs`

外部サウンドフォント（`.sf2` 等）不要・全環境決定論の SMF（`.mid`）ストリーミングデコーダです。出力は常に 2 チャンネルステレオであり、サンプルレート検証範囲は `8_000..=192_000` Hz、最大同時発音数は `1..=128` です。`AudioDecoder` トレイトを実装しています。

## 定義 / シグネチャ

```rust
pub struct SmfDecoder { /* 内部フィールド非公開 */ }
```

## 関連定数・トレイト実装

- `impl SmfDecoder`：固有メソッド 6 件
- `impl AudioDecoder for SmfDecoder`：共通デコーダトレイト実装 9 メソッド（[`AudioDecoder`](../codec/index.md)）

## API 一覧

### open

- シグネチャ：`pub fn open(mut reader: impl CodecRead, quota: &CodecQuota) -> CodecResult<Self>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：既定オプション（48 kHz / `GeneralSynth`）で `CodecRead` から SMF を解析し、デコーダを開きます。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#open)

### open_with_options

- シグネチャ：`pub fn open_with_options(mut reader: impl CodecRead, options: &SmfDecodeOptions) -> CodecResult<Self>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：指定オプションで `CodecRead` から SMF を解析し、デコーダを開きます。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#open_with_options)

### create_from_smf

- シグネチャ：`pub fn create_from_smf(smf: SmfFile, options: &SmfDecodeOptions) -> CodecResult<Self>`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：解析済み `SmfFile` と `options` からデコーダを構築します。サンプルレートが `8_000..=192_000` Hz 外の場合は `InvalidSampleRate`、最大同時発音数が `1..=128` 外の場合は `InvalidParameter` を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#create_from_smf)

### loop_info

- シグネチャ：`pub const fn loop_info(&self) -> &SmfLoopInfo`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：タイムライン構築時に抽出済みの BGM ループタグ情報への参照を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#loop_info)

### smf_file

- シグネチャ：`pub const fn smf_file(&self) -> &SmfFile`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：内部に保持している解析済み `SmfFile` への参照を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#smf_file)

### total_frames

- シグネチャ：`pub const fn total_frames(&self) -> u64`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：タイムライン全体の総フレーム数（余韻テール込み）を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#total_frames)

### stream_info

- シグネチャ：`fn stream_info(&self) -> &AudioStreamInfo`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：出力ストリーム情報（常にステレオ 2ch・32-bit・`ContainerFormat::Smf`）への参照を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#stream_info)

### position_frames

- シグネチャ：`fn position_frames(&self) -> u64`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：現在のレンダリング位置（フレーム単位）を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#position_frames)

### remaining_frames

- シグネチャ：`fn remaining_frames(&self) -> Option<u64>`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：残りフレーム数を `Some(u64)` で返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#remaining_frames)

### is_finished

- シグネチャ：`fn is_finished(&self) -> bool`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：タイムライン終端へ到達したかどうかを返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#is_finished)

### decode_frames_f32

- シグネチャ：`fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：インターリーブステレオ `f32` PCM を生成します。スライス長が奇数（2 の倍数でない）場合は `InvalidDataLength` を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#decode_frames_f32)

### decode_frames_i16

- シグネチャ：`fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：インターリーブステレオ `i16` PCM を生成します。スライス長が奇数の場合は `InvalidDataLength` を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#decode_frames_i16)

### decode_frames_i32

- シグネチャ：`fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：インターリーブステレオ `i32` PCM を生成します。スライス長が奇数の場合は `InvalidDataLength` を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#decode_frames_i32)

### decode_frames_f64

- シグネチャ：`fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：インターリーブステレオ `f64` PCM を生成します。スライス長が奇数の場合は `InvalidDataLength` を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#decode_frames_f64)

### seek_to_frame

- シグネチャ：`fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>`（`AudioDecoder`）
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：`renderer.reset()` 後にタイムラインを先頭から早送りして指定フレームの状態を決定論的に再現し、到達フレーム（`target_frame.min(total_frames)`）を返します。
- [コード例へ](../../examples/codec_smf/SmfDecoder.md#seek_to_frame)

## 関連リンク

- [SmfDecodeOptions](./types/SmfDecodeOptions.md)
- [SmfFileTypes](./types/SmfFileTypes.md)
- [SmfLoopInfo](./types/SmfLoopInfo.md)
- [`codec` ドメイン（`AudioDecoder` / `CodecQuota` / `CodecRead`）](../codec/index.md)
- [`synth` ドメイン](../synth/index.md)
