[仕様トップ](../../index.md) > [codec_qoa](../index.md) > QoaHeaderAndLms ｜ [この型のコード例一覧へ](../../../examples/codec_qoa/types/QoaHeaderAndLms.md)

# QoaHeaderAndLms

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa::{header,lms}`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-qoa"` / `dotrs_audio_codec` 側は `feature = "qoa"`
- **概要**: QOA フレーム先頭の 8 バイト Big-Endian ヘッダを表す `QoaFrameHeader` と、4-tap Sign-Sign LMS 適応予測フィルタ状態を表す `QoaLms` の 2 型を収録しています。複数型同居のため、詳細見出しアンカーには `<lowercasetypename>_<method_name>` 規則を使用しています。

## 定義・トレイト実装・関連定数

### `QoaFrameHeader`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct QoaFrameHeader {
    pub channels: u8,
    pub sample_rate: u32,
    pub fsamples: u16,
    pub fsize: u16,
}
```

| フィールド | 型 | 制約 |
| :--- | :--- | :--- |
| `channels` | `u8` | `1` 〜 `31`（`QOA_MAX_CHANNELS`） |
| `sample_rate` | `u32` | `1` 〜 `16_777_215`（`QOA_MAX_SAMPLE_RATE`、24-bit 格納） |
| `fsamples` | `u16` | `1` 〜 `5_120`（`QOA_FRAME_LEN`） |
| `fsize` | `u16` | `expected_qoa_frame_bytes(channels, fsamples)` と完全一致 |

### `QoaLms`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct QoaLms {
    pub history: [i32; 4],
    pub weights: [i32; 4],
}
```

- **トレイト実装**: `Default for QoaLms`（`Self::new()` を返します）

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `QoaFrameHeader::parse_bytes` | 関連関数 | `codec-qoa` / `qoa` | 8 バイト BE 配列からフレームヘッダを解析・検証 |
| `QoaFrameHeader::encode_bytes` | メソッド（`const fn`） | `codec-qoa` / `qoa` | フレームヘッダを 8 バイト BE 配列へ符号化 |
| `QoaLms::new` | 関連関数（`const fn`） | `codec-qoa` / `qoa` | 履歴ゼロ・重み `QOA_INITIAL_WEIGHTS` の初期状態を構築 |
| `QoaLms::from_i16_arrays` | 関連関数（`const fn`） | `codec-qoa` / `qoa` | `i16` 配列ペアから LMS 状態を復元 |
| `QoaLms::predict` | メソッド（`const fn`） | `codec-qoa` / `qoa` | 次のサンプル値を予測（`i64` 昇格で桁あふれ防止） |
| `QoaLms::reconstruct` | 関連関数（`const fn`） | `codec-qoa` / `qoa` | 予測値と逆量子化残差から `i16` サンプルを再構成 |
| `QoaLms::update` | メソッド（`const fn`） | `codec-qoa` / `qoa` | 再構成サンプルと逆量子化残差で履歴・重みを更新 |
| `QoaLms::weights_sq_sum` | メソッド（`const fn`） | `codec-qoa` / `qoa` | 重みベクトルの二乗和を `i64` で返す |
| `QoaLms::weights_penalty` | メソッド（`const fn`） | `codec-qoa` / `qoa` | 重み発散抑止用の探索ペナルティを返す |
| `QoaLms::prepare_for_frame_header` | メソッド | `codec-qoa` / `qoa` | 重み発散・`i16` 範囲逸脱を検査し書き出し値と内部状態を同期 |
| `QoaLms::from_be_bytes` | 関連関数 | `codec-qoa` / `qoa` | 16 バイト BE LMS ブロックから状態を復元 |
| `QoaLms::to_be_bytes_from_arrays` | 関連関数 | `codec-qoa` / `qoa` | `[i16; 4]` ペアを 16 バイト BE LMS ブロックへ変換 |

## 詳細リファレンス

### qoaframeheader_parse_bytes

- **シグネチャ**: `pub fn parse_bytes(bytes: &[u8; 8], quota: &CodecQuota) -> CodecResult<Self>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 8 バイト BE 配列と [`CodecQuota`](../../codec/CodecQuota.md) を受け取り、各フィールドを検証して `QoaFrameHeader` を返します。
- **エラー条件**: チャンネル範囲外は `InvalidChannelCount`、サンプルレート範囲外は `InvalidSampleRate`、サンプル数・フレームサイズ不整合は `CorruptHeader`、クォータ超過は `QuotaExceeded`。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoaframeheader_parse_bytes`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoaframeheader_parse_bytes)

### qoaframeheader_encode_bytes

- **シグネチャ**: `pub const fn encode_bytes(&self) -> [u8; 8]`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `QoaFrameHeader` を 8 バイト BE 配列へ符号化します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoaframeheader_encode_bytes`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoaframeheader_encode_bytes)

### qoalms_new

- **シグネチャ**: `pub const fn new() -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `history = [0, 0, 0, 0]`、`weights = QOA_INITIAL_WEIGHTS` の初期状態を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_new`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_new)

### qoalms_from_i16_arrays

- **シグネチャ**: `pub const fn from_i16_arrays(history: [i16; 4], weights: [i16; 4]) -> Self`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 符号拡張して `QoaLms` を構築します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_from_i16_arrays`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_from_i16_arrays)

### qoalms_predict

- **シグネチャ**: `pub const fn predict(&self) -> i32`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 内積を `i64` で累積して `>> 13` シフトし、`i32` 範囲へクランプした予測値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_predict`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_predict)

### qoalms_reconstruct

- **シグネチャ**: `pub const fn reconstruct(predicted: i32, dequantized_residual: i32) -> i16`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `predicted + dequantized_residual` を `i16::MIN..=i16::MAX` へ飽和クランプして返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_reconstruct`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_reconstruct)

### qoalms_update

- **シグネチャ**: `pub const fn update(&mut self, reconstructed_sample: i16, dequantized_residual: i32)`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `delta = dequantized_residual >> 4` を履歴の符号に応じて各重みへ飽和加減算し、履歴をシフトして末尾へ `reconstructed_sample` を格納します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_update`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_update)

### qoalms_weights_sq_sum

- **シグネチャ**: `pub const fn weights_sq_sum(&self) -> i64`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 4 つの重み要素の二乗和を `i64` で返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_weights_sq_sum`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_weights_sq_sum)

### qoalms_weights_penalty

- **シグネチャ**: `pub const fn weights_penalty(&self) -> u64`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 重み発散を抑止するためのエンコーダ探索ペナルティを返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_weights_penalty`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_weights_penalty)

### qoalms_prepare_for_frame_header

- **シグネチャ**: `pub fn prepare_for_frame_header(&mut self) -> ([i16; 4], [i16; 4])`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 重み二乗和上限や `i16` 範囲逸脱を検査し、必要時はリセットしてヘッダ書き出し用 `[i16; 4]` ペアと内部状態を完全同期します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_prepare_for_frame_header`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_prepare_for_frame_header)

### qoalms_from_be_bytes

- **シグネチャ**: `pub fn from_be_bytes(bytes: &[u8]) -> Option<Self>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 先頭 16 バイト以上の BE スライスから `history` と `weights` を復元します。長さが不足している場合は `None` を返します。
- **エラー条件**: なし（長さ不足は `Option::None`）。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_from_be_bytes`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_from_be_bytes)

### qoalms_to_be_bytes_from_arrays

- **シグネチャ**: `pub fn to_be_bytes_from_arrays(history: [i16; 4], weights: [i16; 4]) -> [u8; 16]`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `history` と `weights` を Big-Endian 16 バイト配列へ変換します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_to_be_bytes_from_arrays`](../../../examples/codec_qoa/types/QoaHeaderAndLms.md#qoalms_to_be_bytes_from_arrays)

## 関連型・クロスリファレンス

- [`QoaPrimitives`](../QoaPrimitives.md) — `expected_qoa_frame_bytes` / `QOA_INITIAL_WEIGHTS` / `QOA_MAX_CHANNELS` / `QOA_MAX_SAMPLE_RATE`
- [`QoaDecoder`](../QoaDecoder.md) — ストリーミングデコーダ
- [`QoaEncoder`](../QoaEncoder.md) — ストリーミングエンコーダ
- [`CodecQuota`](../../codec/CodecQuota.md) — 検証クォータ
- [`CodecError`](../../codec/types/CodecError.md) — `CodecResult`
