[仕様トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackBlockHeader ｜ [この型のコード例一覧へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md)

# `WavPackBlockHeader`

- クレート／公開経路：`dotrs_audio_codec::WavPackBlockHeader` / `dotrs_audio::codec::WavPackBlockHeader`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/header.rs`

WavPack 4/5 の 32 バイト `"wvpk"` ブロックヘッダを表す構造体です。バイナリ解析・検証・シリアライズおよび各種フラグ判定メソッドを提供します。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct WavPackBlockHeader {
    pub ck_size: u32,
    pub version: u16,
    pub block_index: u64,
    pub total_samples: Option<u64>,
    pub block_samples: u32,
    pub flags: u32,
    pub crc: u32,
}
```

## 関連定数・トレイト実装

- 導出トレイト：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- 関連定数：[`WavPackCrcAndConstants`](../WavPackCrcAndConstants.md)（`WAVPACK_HEADER_BYTES`, `WAVPACK_MAGIC`, `WAVPACK_STANDARD_SAMPLE_RATES`, `WAVPACK_TOTAL_SAMPLES_UNKNOWN`, `WAVPACK_VERSION_*`）

## API 一覧

### parse_bytes

- シグネチャ：`pub fn parse_bytes(raw: &[u8; WAVPACK_HEADER_BYTES], quota: &CodecQuota) -> CodecResult<Self>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：32 バイトのリトルエンディアンヘッダを解析します。マジック `"wvpk"`、偶数かつ `24` 以上の `ck_size`、バージョン範囲（`0x0402..=0x0410`）、DSD フラグ非対応、および `quota` 上限を検証します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#parse_bytes)

### read_from

- シグネチャ：`pub fn read_from(reader: &mut dyn CodecRead, quota: &CodecQuota) -> CodecResult<Self>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：`CodecRead` から 32 バイトを読み取り、`parse_bytes` で解析・検証します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#read_from)

### to_bytes

- シグネチャ：`pub fn to_bytes(&self) -> [u8; WAVPACK_HEADER_BYTES]`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：32 バイトのリトルエンディアン表現へシリアライズします。`total_samples` が `None` の場合は `WAVPACK_TOTAL_SAMPLES_UNKNOWN` を書き込みます。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#to_bytes)

### body_bytes

- シグネチャ：`pub const fn body_bytes(&self) -> usize`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ヘッダ後続のボディ長（`ck_size - 24`、saturating 減算）をバイト単位で返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#body_bytes)

### bytes_stored

- シグネチャ：`pub const fn bytes_stored(&self) -> u8`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：サンプル格納バイト幅（`1..=4`）を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#bytes_stored)

### is_mono_flag

- シグネチャ：`pub const fn is_mono_flag(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ブロック内部がモノラル符号化（`MONO_FLAG`）かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_mono_flag)

### is_hybrid

- シグネチャ：`pub const fn is_hybrid(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ハイブリッドモード（`HYBRID_FLAG`）かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_hybrid)

### is_joint_stereo

- シグネチャ：`pub const fn is_joint_stereo(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：Joint Stereo M/S 相関除去が有効かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_joint_stereo)

### is_hybrid_shape

- シグネチャ：`pub const fn is_hybrid_shape(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：ハイブリッドノイズシェーピングが有効かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_hybrid_shape)

### is_float

- シグネチャ：`pub const fn is_float(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：IEEE 754 `f32` データかどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_float)

### is_int32_data

- シグネチャ：`pub const fn is_int32_data(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：拡張整数情報（`ID_INT32_INFO`）使用かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_int32_data)

### is_initial_block

- シグネチャ：`pub const fn is_initial_block(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：マルチチャンネルブロック群の先頭かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_initial_block)

### is_final_block

- シグネチャ：`pub const fn is_final_block(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：マルチチャンネルブロック群の末尾かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_final_block)

### is_false_stereo

- シグネチャ：`pub const fn is_false_stereo(&self) -> bool`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：左右同一波形の擬似ステレオ（`FALSE_STEREO`）かどうかを返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#is_false_stereo)

### shift_lsb

- シグネチャ：`pub const fn shift_lsb(&self) -> u8`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：整数左シフト量（`0..=31`）を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#shift_lsb)

### max_magnitude

- シグネチャ：`pub const fn max_magnitude(&self) -> u8`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：最大振幅ビット位置（`0..=31`）を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#max_magnitude)

### sample_rate_index

- シグネチャ：`pub const fn sample_rate_index(&self) -> u8`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：標準サンプルレート表インデックス（`0..=15`）を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#sample_rate_index)

### standard_sample_rate

- シグネチャ：`pub fn standard_sample_rate(&self) -> Option<u32>`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：標準サンプルレート表から対応レート（Hz）を返します。カスタムレートインデックス `15` の場合は `None` を返します。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackBlockHeader.md#standard_sample_rate)

## 関連リンク

- [WavPackDecoder](../WavPackDecoder.md)
- [WavPackEncoder](../WavPackEncoder.md)
- [WavPackCrcAndConstants](../WavPackCrcAndConstants.md)
