[仕様トップ](../index.md) > [codec_qoa](./index.md) > QoaPrimitives ｜ [この型のコード例一覧へ](../../examples/codec_qoa/QoaPrimitives.md)

# QoaPrimitives

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::qoa::{header,lms,tables}`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec-qoa"` / `dotrs_audio_codec` 側は `feature = "qoa"`
- **概要**: QOA（Quite OK Audio Format v1.1）フレーム長計算・64-bit スライス梱包／展開・量子化／逆量子化・Q.16 固定小数点除算のプリミティブ関数 7 件と、仕様定数・テーブル定数 15 件（計 22 公開シンボル）を収録しています。

## 定義・トレイト実装・関連定数

本ページは自由関数と `pub const` 定数のみで構成されます。テーブル定数（`QOA_SCALEFACTOR_TAB`・`QOA_RECIPROCAL_TAB`・`QOA_DEQUANT_TAB`）の全要素は `crates/dotrs-audio-codec/src/qoa/tables.rs` に定義されています。

## 公開 API 一覧

| シンボル | 種別 | Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `expected_qoa_frame_bytes` | 自由関数（`const fn`） | `codec-qoa` / `qoa` | 期待フレーム総バイト長（ヘッダ 8B 込）を算出 |
| `pack_qoa_slice` | 自由関数 | `codec-qoa` / `qoa` | `sf_quant` と最大 20 個の 3-bit 残差コードを 64-bit 値へパック |
| `qoa_dequant` | 自由関数 | `codec-qoa` / `qoa` | 逆量子化済み残差値を返す |
| `qoa_div` | 自由関数 | `codec-qoa` / `qoa` | Q.16 逆数固定小数点除算（0 から遠ざかる丸め） |
| `qoa_quant` | 自由関数 | `codec-qoa` / `qoa` | クランプ済み残差（`-8..=8`）から 3-bit コードを引く |
| `qoa_scalefactor` | 自由関数 | `codec-qoa` / `qoa` | スケールファクタ値を返す |
| `unpack_qoa_slice` | 自由関数 | `codec-qoa` / `qoa` | 64-bit スライスから `sf_quant` と残差コード列を展開 |
| `QOA_MAGIC` | 定数（`[u8; 4]`） | `codec-qoa` / `qoa` | ファイル先頭マジックバイト（`*b"qoaf"`） |
| `QOA_FILE_HEADER_BYTES` | 定数（`usize`） | `codec-qoa` / `qoa` | ファイルヘッダ長（`8`） |
| `QOA_FRAME_HEADER_BYTES` | 定数（`usize`） | `codec-qoa` / `qoa` | フレームヘッダ長（`8`） |
| `QOA_LMS_LEN` | 定数（`usize`） | `codec-qoa` / `qoa` | 4-tap LMS タップ数（`4`） |
| `QOA_LMS_BYTES_PER_CHANNEL` | 定数（`usize`） | `codec-qoa` / `qoa` | 1ch あたり LMS 状態バイト長（`16`） |
| `QOA_SLICE_LEN` | 定数（`usize`） | `codec-qoa` / `qoa` | 1 スライスあたりサンプル数（`20`） |
| `QOA_SLICE_BYTES` | 定数（`usize`） | `codec-qoa` / `qoa` | 1 スライスあたりバイト長（`8`） |
| `QOA_SLICES_PER_FRAME` | 定数（`usize`） | `codec-qoa` / `qoa` | 1 フレーム・1ch あたり最大スライス数（`256`） |
| `QOA_FRAME_LEN` | 定数（`usize`） | `codec-qoa` / `qoa` | 1 フレーム・1ch あたり最大サンプル数（`5120`） |
| `QOA_MAX_CHANNELS` | 定数（`u8`） | `codec-qoa` / `qoa` | QOA v1.1 最大チャンネル数上限（`31`） |
| `QOA_MAX_SAMPLE_RATE` | 定数（`u32`） | `codec-qoa` / `qoa` | 24-bit サンプルレート上限（`16_777_215`） |
| `QOA_INITIAL_WEIGHTS` | 定数（`[i32; 4]`） | `codec-qoa` / `qoa` | 既定 LMS 重みベクトル（`[0, 0, -8192, 16384]`） |
| `QOA_SCALEFACTOR_TAB` | テーブル定数（`[i32; 16]`） | `codec-qoa` / `qoa` | 16 要素スケールファクタ量子化表（`1`〜`2048`） |
| `QOA_RECIPROCAL_TAB` | テーブル定数（`[i32; 16]`） | `codec-qoa` / `qoa` | 16 要素 Q.16 固定小数点逆数表（`65536`〜`32`） |
| `QOA_DEQUANT_TAB` | テーブル定数（`[[i32; 8]; 16]`） | `codec-qoa` / `qoa` | 16 × 8 要素逆量子化残差テーブル |

## 詳細リファレンス

### expected_qoa_frame_bytes

- **シグネチャ**: `pub const fn expected_qoa_frame_bytes(channels: u8, fsamples: u16) -> Option<u16>`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: チャンネル数（`1..=31`）とフレーム内サンプル数（`1..=5120`）からヘッダ 8 バイト・LMS 状態・全スライスを含む期待総バイト長を返します。範囲外または `u16::MAX` 超過時は `None`。
- **エラー条件**: なし（`Option::None`）。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#expected_qoa_frame_bytes`](../../examples/codec_qoa/QoaPrimitives.md#expected_qoa_frame_bytes)

### pack_qoa_slice

- **シグネチャ**: `pub fn pack_qoa_slice(sf_quant: usize, qr_codes: &[u8]) -> u64`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 上位 4-bit スケールファクタ（下位 4-bit を使用）と最大 20 個の 3-bit 残差コード（各下位 3-bit を使用）を 64-bit 値へパックします。20 個未満の場合は下位ビットをゼロ詰めします。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#pack_qoa_slice`](../../examples/codec_qoa/QoaPrimitives.md#pack_qoa_slice)

### qoa_dequant

- **シグネチャ**: `pub fn qoa_dequant(sf_quant: usize, qr: usize) -> i32`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `sf_quant & 0x0F` 行・`qr & 0x07` 列の逆量子化済み残差値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_dequant`](../../examples/codec_qoa/QoaPrimitives.md#qoa_dequant)

### qoa_div

- **シグネチャ**: `pub fn qoa_div(v: i32, sf_quant: usize) -> i32`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `i64` 昇格と `QOA_RECIPROCAL_TAB` を用いたオーバーフロー安全な Q.16 逆数固定小数点除算（0 から遠ざかる丸め）の結果を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_div`](../../examples/codec_qoa/QoaPrimitives.md#qoa_div)

### qoa_quant

- **シグネチャ**: `pub fn qoa_quant(scaled_clamped: i32) -> u8`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 入力を `-8..=8` にクランプし、対応する 3-bit 量子化残差コード（`0..=7`）を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_quant`](../../examples/codec_qoa/QoaPrimitives.md#qoa_quant)

### qoa_scalefactor

- **シグネチャ**: `pub fn qoa_scalefactor(sf_quant: usize) -> i32`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: `sf_quant & 0x0F` に対応するスケールファクタ値を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_scalefactor`](../../examples/codec_qoa/QoaPrimitives.md#qoa_scalefactor)

### unpack_qoa_slice

- **シグネチャ**: `pub fn unpack_qoa_slice(slice: u64, valid_len: usize, out_qr: &mut [u8]) -> usize`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 64-bit スライスから上位 4-bit の `sf_quant` を抽出し、`valid_len.min(20).min(out_qr.len())` 個の 3-bit 残差コードを `out_qr` へ展開して `sf_quant` を返します。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#unpack_qoa_slice`](../../examples/codec_qoa/QoaPrimitives.md#unpack_qoa_slice)

### qoa_magic

- **シグネチャ**: `pub const QOA_MAGIC: [u8; 4] = *b"qoaf";`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: QOA ファイル先頭の 4 バイトマジック識別子です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_magic`](../../examples/codec_qoa/QoaPrimitives.md#qoa_magic)

### qoa_file_header_bytes

- **シグネチャ**: `pub const QOA_FILE_HEADER_BYTES: usize = 8;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: ファイルヘッダ長（4 バイトマジック＋4 バイト BE 総サンプル数）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_file_header_bytes`](../../examples/codec_qoa/QoaPrimitives.md#qoa_file_header_bytes)

### qoa_frame_header_bytes

- **シグネチャ**: `pub const QOA_FRAME_HEADER_BYTES: usize = 8;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: フレームヘッダ長（1B `channels`＋3B BE `sample_rate`＋2B BE `fsamples`＋2B BE `fsize`）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_frame_header_bytes`](../../examples/codec_qoa/QoaPrimitives.md#qoa_frame_header_bytes)

### qoa_lms_len

- **シグネチャ**: `pub const QOA_LMS_LEN: usize = 4;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 4-tap LMS 適応予測フィルタのタップ数です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_lms_len`](../../examples/codec_qoa/QoaPrimitives.md#qoa_lms_len)

### qoa_lms_bytes_per_channel

- **シグネチャ**: `pub const QOA_LMS_BYTES_PER_CHANNEL: usize = 16;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 1 チャンネルあたり LMS 状態の格納バイト長（`history: [i16; 4]`＋`weights: [i16; 4]`）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_lms_bytes_per_channel`](../../examples/codec_qoa/QoaPrimitives.md#qoa_lms_bytes_per_channel)

### qoa_slice_len

- **シグネチャ**: `pub const QOA_SLICE_LEN: usize = 20;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 1 スライスに含まれる 1 チャンネルあたりのサンプル数です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_slice_len`](../../examples/codec_qoa/QoaPrimitives.md#qoa_slice_len)

### qoa_slice_bytes

- **シグネチャ**: `pub const QOA_SLICE_BYTES: usize = 8;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 1 スライスの固定バイト長（64-bit BE）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_slice_bytes`](../../examples/codec_qoa/QoaPrimitives.md#qoa_slice_bytes)

### qoa_slices_per_frame

- **シグネチャ**: `pub const QOA_SLICES_PER_FRAME: usize = 256;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 1 フレーム・1 チャンネルあたりの最大スライス数です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_slices_per_frame`](../../examples/codec_qoa/QoaPrimitives.md#qoa_slices_per_frame)

### qoa_frame_len

- **シグネチャ**: `pub const QOA_FRAME_LEN: usize = QOA_SLICES_PER_FRAME * QOA_SLICE_LEN;`（値: `5120`）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 1 フレーム・1 チャンネルあたりの最大サンプル数です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_frame_len`](../../examples/codec_qoa/QoaPrimitives.md#qoa_frame_len)

### qoa_max_channels

- **シグネチャ**: `pub const QOA_MAX_CHANNELS: u8 = 31;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: QOA v1.1 の最大チャンネル数上限です（32 チャンネル以上は 16-bit `fsize` 上限を超過）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_max_channels`](../../examples/codec_qoa/QoaPrimitives.md#qoa_max_channels)

### qoa_max_sample_rate

- **シグネチャ**: `pub const QOA_MAX_SAMPLE_RATE: u32 = 16_777_215;`
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: フレームヘッダの 24-bit フィールドに格納可能なサンプルレート上限（`0x00FF_FFFF`）です。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_max_sample_rate`](../../examples/codec_qoa/QoaPrimitives.md#qoa_max_sample_rate)

### qoa_initial_weights

- **シグネチャ**: `pub const QOA_INITIAL_WEIGHTS: [i32; 4] = [0, 0, -(1 << 13), 1 << 14];`（`[0, 0, -8192, 16384]`）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: エンコーダ初期化時および LMS 重みリセット時の既定重みベクトルです。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_initial_weights`](../../examples/codec_qoa/QoaPrimitives.md#qoa_initial_weights)

### qoa_scalefactor_tab

- **シグネチャ**: `pub const QOA_SCALEFACTOR_TAB: [i32; 16]`（全要素は `crates/dotrs-audio-codec/src/qoa/tables.rs` 定数 `QOA_SCALEFACTOR_TAB` 参照）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 要素数 16 のスケールファクタ量子化テーブルです（`round((s + 1)^2.75)`、最小値 `1`・最大値 `2048`）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_scalefactor_tab`](../../examples/codec_qoa/QoaPrimitives.md#qoa_scalefactor_tab)

### qoa_reciprocal_tab

- **シグネチャ**: `pub const QOA_RECIPROCAL_TAB: [i32; 16]`（全要素は `crates/dotrs-audio-codec/src/qoa/tables.rs` 定数 `QOA_RECIPROCAL_TAB` 参照）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 要素数 16 の Q.16 固定小数点逆数テーブルです（`ceil(65536 / sf)`、先頭 `65536`・末尾 `32`）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_reciprocal_tab`](../../examples/codec_qoa/QoaPrimitives.md#qoa_reciprocal_tab)

### qoa_dequant_tab

- **シグネチャ**: `pub const QOA_DEQUANT_TAB: [[i32; 8]; 16]`（全要素は `crates/dotrs-audio-codec/src/qoa/tables.rs` 定数 `QOA_DEQUANT_TAB` 参照）
- **Feature**: `dotrs_audio`: `codec-qoa` / `dotrs_audio_codec`: `qoa`
- **引数 / 戻り値**: 16 行 × 8 列（計 128 要素）の逆量子化・スケーリング残差テーブルです（`sf * [0.75, -0.75, 2.5, -2.5, 4.5, -4.5, 7.0, -7.0]` の四捨五入）。
- **エラー条件**: なし。
- **コード例**: [`examples/codec_qoa/QoaPrimitives.md#qoa_dequant_tab`](../../examples/codec_qoa/QoaPrimitives.md#qoa_dequant_tab)

## 関連型・クロスリファレンス

- [`QoaEncoder`](./QoaEncoder.md) — エンコーダ本体
- [`QoaHeaderAndLms`](./types/QoaHeaderAndLms.md) — `QoaFrameHeader` / `QoaLms`
