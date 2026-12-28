[仕様トップ](../index.md) > [codec_qoa](./index.md) > QoaEncoder ｜ [この型のコード例一覧へ](../../examples/codec_qoa/QoaEncoder.md)

# QoaEncoder

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa::encoder`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-qoa"` / `dotrs_audio_codec` 側は `feature = "qoa"`
- **概要**: QOA（Quite OK Audio Format v1.1）ストリーミングエンコーダです。スライス単位で直前スケールファクタ起点の全 16 候補を枝刈り探索し、`QoaLms::prepare_for_frame_header` によって重み発散抑止とヘッダ・内部状態の完全同期を行います。

## 定義・トレイト実装・関連定数

```rust
pub struct QoaEncoder<W> { /* 内部フィールド非公開 */ }
```

- **トレイト実装**: `impl<W: CodecWrite + CodecSeek> AudioEncoder for QoaEncoder<W>`
- **内部構造**: 非ジェネリック `QoaEncoderCore` に符号化ロジックを分離し、単相化肥大を抑制しています。
- **符号化・確定動作**:
  - `create` 時に `QOA_MAGIC` と総サンプル数 `0` の 8 バイトファイルヘッダを書き出します。
  - 各スライス（最大 20 サンプル）で直前スケールファクタを起点に全 16 候補を枝刈り探索し、二乗誤差＋LMS 重み発散ペナルティが最小のスライスを選択します。
  - `finalize` 時に 0 フレームの場合は `CodecErrorKind::InvalidDataLength` を返します（QOA 仕様上最低 1 フレーム必須）。
  - 静的ヘッダモード（`streaming == false`）では `finalize` 時に総サンプル数を `u32` でヘッダへシークバック記録します（`u32::MAX` 超過は `ContainerSizeOverflow`）。ストリーミングモードではシークバックせず `samples = 0` を維持します。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `create` | 関連関数 | `codec-qoa` / `qoa` | ファイルヘッダ（8B）を書き出し QOA エンコーダを作成する |
| `into_inner` | メソッド | `codec-qoa` / `qoa` | 内部ライターを取り出す |
| `stream_info` | トレイトメソッド | `codec-qoa` / `qoa` | 出力ストリーム情報を返す |
| `written_frames` | トレイトメソッド | `codec-qoa` / `qoa` | 書き込み済み総フレーム数を返す |
| `is_finalized` | トレイトメソッド | `codec-qoa` / `qoa` | 確定済みかを返す |
| `encode_frames_f32` | トレイトメソッド | `codec-qoa` / `qoa` | `f32` サンプルを `i16` 変換して符号化する |
| `encode_frames_i16` | トレイトメソッド | `codec-qoa` / `qoa` | `i16` サンプルを符号化する |
| `encode_frames_i32` | トレイトメソッド | `codec-qoa` / `qoa` | 左詰め `i32` サンプルを `i16` 変換して符号化する |
| `encode_frames_f64` | トレイトメソッド | `codec-qoa` / `qoa` | `f64` サンプルを `i16` 変換して符号化する |
| `encode_silence_frames` | トレイトメソッド（既定実装） | `codec-qoa` / `qoa` | 指定フレーム数の無音を書き込む |
| `finalize` | トレイトメソッド | `codec-qoa` / `qoa` | 端数フレーム・ファイルヘッダ総サンプル数を確定してフラッシュ |

## 詳細リファレンス

### create

- **シグネチャ**: `pub fn create(mut writer: W, options: &QoaEncodeOptions) -> CodecResult<Self>`（`where W: CodecWrite + CodecSeek`）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: ライターと [`QoaEncodeOptions`](./types/QoaEncodeOptions.md) を受け取り、`QOA_MAGIC` と仮の `samples = 0` からなる 8 バイトヘッダを書き出して `QoaEncoder<W>` を返します。
- **エラー条件**: チャンネル数（`1..=31`）・サンプルレート（`1..=16_777_215`）の範囲外は `InvalidChannelCount` / `InvalidSampleRate`、クォータ超過は `QuotaExceeded`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#create`](../../examples/codec_qoa/QoaEncoder.md#create)

### into_inner

- **シグネチャ**: `pub fn into_inner(self) -> W`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: エンコーダを消費して内部ライター `W` を取り出します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#into_inner`](../../examples/codec_qoa/QoaEncoder.md#into_inner)

### stream_info

- **シグネチャ**: `fn stream_info(&self) -> &AudioStreamInfo`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 出力 [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) への参照を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#stream_info`](../../examples/codec_qoa/QoaEncoder.md#stream_info)

### written_frames

- **シグネチャ**: `fn written_frames(&self) -> u64`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 書き込み済みの総フレーム数を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#written_frames`](../../examples/codec_qoa/QoaEncoder.md#written_frames)

### is_finalized

- **シグネチャ**: `fn is_finalized(&self) -> bool`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 確定済みなら `true` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#is_finalized`](../../examples/codec_qoa/QoaEncoder.md#is_finalized)

### encode_frames_f32

- **シグネチャ**: `fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `f32` サンプル列を `i16` へ変換して符号化し、書き込みフレーム数を返します。
- **エラー条件**: 確定済みは `AlreadyFinalized`、チャンネル倍数不一致は `InvalidDataLength`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#encode_frames_f32`](../../examples/codec_qoa/QoaEncoder.md#encode_frames_f32)

### encode_frames_i16

- **シグネチャ**: `fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `i16` サンプル列を符号化して書き込みフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#encode_frames_i16`](../../examples/codec_qoa/QoaEncoder.md#encode_frames_i16)

### encode_frames_i32

- **シグネチャ**: `fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 左詰め `i32` サンプル列を `i16` へ変換して符号化し、書き込みフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#encode_frames_i32`](../../examples/codec_qoa/QoaEncoder.md#encode_frames_i32)

### encode_frames_f64

- **シグネチャ**: `fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `f64` サンプル列を `i16` へ変換して符号化し、書き込みフレーム数を返します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#encode_frames_f64`](../../examples/codec_qoa/QoaEncoder.md#encode_frames_f64)

### encode_silence_frames

- **シグネチャ**: `fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>`（`AudioEncoder` 既定実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `0i16` のバッチ書き込みにより指定フレーム数の無音を出力します。
- **エラー条件**: `encode_frames_f32` と同一です。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#encode_silence_frames`](../../examples/codec_qoa/QoaEncoder.md#encode_silence_frames)

### finalize

- **シグネチャ**: `fn finalize(&mut self) -> CodecResult<AudioStreamInfo>`（`AudioEncoder` 実装）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 未出力の端数フレームを書き出し、静的ヘッダモードではヘッダの `samples` をシークバック更新してフラッシュします。
- **エラー条件**: 0 フレーム確定は `InvalidDataLength`、再呼び出しは `AlreadyFinalized`、静的モードの `u32::MAX` 超過は `ContainerSizeOverflow`、I/O 異常は `IoError`。
- **コード例**: [`examples/codec_qoa/QoaEncoder.md#finalize`](../../examples/codec_qoa/QoaEncoder.md#finalize)

## 関連型・クロスリファレンス

- [`QoaDecoder`](./QoaDecoder.md) — QOA ストリーミングデコーダ
- [`QoaHelpers`](./QoaHelpers.md) — 一括ヘルパー関数群
- [`QoaPrimitives`](./QoaPrimitives.md) — 仕様定数・テーブル・量子化関数
- [`QoaEncodeOptions`](./types/QoaEncodeOptions.md) — エンコードオプション
- [`QoaHeaderAndLms`](./types/QoaHeaderAndLms.md) — `QoaFrameHeader` / `QoaLms`
- [`AudioEncoder`](../codec/AudioDecoder.md) — 共通エンコーダトレイト
- [`AudioStreamInfo`](../codec/types/AudioStreamInfo.md) — ストリームメタ情報
- [`ContainerFormat`](../codec/types/ContainerFormat.md) — コンテナ種別列挙型
- [`WaveSampleEncoding`](../codec/types/WaveSampleEncoding.md) — 共通サンプル符号化列挙型
- [`CodecError`](../codec/types/CodecError.md) — `CodecError` / `CodecResult`
- [`CodecQuota`](../codec/CodecQuota.md) — 検証クォータ
- [`CodecIo`](../codec/CodecIoStreams.md) — `CodecWrite` / `CodecSeek` / `VecWriter` / `FileWriter`
