[サンプル集トップ](../index.md) > [codec_qoa](./index.md) > QoaPrimitives ｜ [仕様リファレンスへ戻る](../../docs/codec_qoa/QoaPrimitives.md)

# QoaPrimitives コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## expected_qoa_frame_bytes

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#expected_qoa_frame_bytes)

```rust
use dotrs_audio::codec::expected_qoa_frame_bytes;

// ステレオ 5,120 サンプルのフレーム総バイト長（ヘッダ 8B 込）を計算する
pub const STEREO_FULL_FRAME_BYTES: Option<u16> = expected_qoa_frame_bytes(2, 5_120);
```

## pack_qoa_slice

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#pack_qoa_slice)

```rust
use dotrs_audio::codec::pack_qoa_slice;

// スケールファクタと 3-bit 残差コード列を 64-bit スライスへパックする
pub fn pack_sample_slice(sf_quant: usize, qr_codes: &[u8]) -> u64 {
    pack_qoa_slice(sf_quant, qr_codes)
}
```

## qoa_dequant

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_dequant)

```rust
use dotrs_audio::codec::qoa_dequant;

// 指定スケールファクタと 3-bit コードの逆量子化残差を取得する
pub fn dequant_step(sf_quant: usize, qr: usize) -> i32 {
    qoa_dequant(sf_quant, qr)
}
```

## qoa_div

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_div)

```rust
use dotrs_audio::codec::qoa_div;

// 残差値をオーバーフロー安全な Q.16 逆数固定小数点除算でスケーリングする
pub fn scale_residual(residual: i32, sf_quant: usize) -> i32 {
    qoa_div(residual, sf_quant)
}
```

## qoa_quant

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_quant)

```rust
use dotrs_audio::codec::qoa_quant;

// スケーリング残差を 3-bit 量子化残差コードへ変換する
pub fn quantize_residual(scaled: i32) -> u8 {
    qoa_quant(scaled)
}
```

## qoa_scalefactor

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_scalefactor)

```rust
use dotrs_audio::codec::qoa_scalefactor;

// スケールファクタインデックス（0..=15）からスケール値を取得する
pub fn get_scale(sf_quant: usize) -> i32 {
    qoa_scalefactor(sf_quant)
}
```

## unpack_qoa_slice

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#unpack_qoa_slice)

```rust
use dotrs_audio::codec::{QOA_SLICE_LEN, unpack_qoa_slice};

// 64-bit スライスから sf_quant と最大 20 個の残差コードを展開する
pub fn unpack_sample_slice(slice: u64, valid_len: usize) -> (usize, [u8; QOA_SLICE_LEN]) {
    let mut out = [0u8; QOA_SLICE_LEN];
    let sf_quant = unpack_qoa_slice(slice, valid_len, &mut out);
    (sf_quant, out)
}
```

## qoa_magic

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_magic)

```rust
use dotrs_audio::codec::QOA_MAGIC;

// 先頭 4 バイトが QOA マジックバイト "qoaf" と一致するか確認する
pub fn is_qoa_header(bytes: &[u8]) -> bool {
    bytes.first_chunk::<4>() == Some(&QOA_MAGIC)
}
```

## qoa_file_header_bytes

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_file_header_bytes)

```rust
use dotrs_audio::codec::QOA_FILE_HEADER_BYTES;

// ファイル全体がファイルヘッダ長以上か確認する
pub const fn has_file_header(byte_len: usize) -> bool {
    byte_len >= QOA_FILE_HEADER_BYTES
}
```

## qoa_frame_header_bytes

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_frame_header_bytes)

```rust
use dotrs_audio::codec::QOA_FRAME_HEADER_BYTES;

// フレームヘッダ長を返す定数参照
pub const FRAME_HEADER_LEN: usize = QOA_FRAME_HEADER_BYTES;
```

## qoa_lms_len

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_lms_len)

```rust
use dotrs_audio::codec::QOA_LMS_LEN;

// 4-tap LMS のタップ数で履歴バッファを初期化する
pub const EMPTY_HISTORY: [i32; QOA_LMS_LEN] = [0; QOA_LMS_LEN];
```

## qoa_lms_bytes_per_channel

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_lms_bytes_per_channel)

```rust
use dotrs_audio::codec::QOA_LMS_BYTES_PER_CHANNEL;

// 指定チャンネル数の LMS 状態合計バイト数を算出する
pub const fn lms_section_bytes(channels: usize) -> Option<usize> {
    channels.checked_mul(QOA_LMS_BYTES_PER_CHANNEL)
}
```

## qoa_slice_len

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_slice_len)

```rust
use dotrs_audio::codec::QOA_SLICE_LEN;

// 指定サンプル数に必要なスライス数を算出する
pub const fn slices_needed(samples: usize) -> usize {
    samples.div_ceil(QOA_SLICE_LEN)
}
```

## qoa_slice_bytes

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_slice_bytes)

```rust
use dotrs_audio::codec::QOA_SLICE_BYTES;

// 1 スライスあたりの固定バイト長を返す
pub const SLICE_BYTE_WIDTH: usize = QOA_SLICE_BYTES;
```

## qoa_slices_per_frame

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_slices_per_frame)

```rust
use dotrs_audio::codec::QOA_SLICES_PER_FRAME;

// 1 フレーム・1 チャンネルあたりの最大スライス数
pub const MAX_SLICES: usize = QOA_SLICES_PER_FRAME;
```

## qoa_frame_len

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_frame_len)

```rust
use dotrs_audio::codec::QOA_FRAME_LEN;

// 1 フレーム・1 チャンネルあたりの最大サンプル数
pub const MAX_FRAME_SAMPLES: usize = QOA_FRAME_LEN;
```

## qoa_max_channels

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_max_channels)

```rust
use dotrs_audio::codec::QOA_MAX_CHANNELS;

// QOA v1.1 のチャンネル数上限内か判定する
pub const fn valid_channels(channels: u8) -> bool {
    channels >= 1 && channels <= QOA_MAX_CHANNELS
}
```

## qoa_max_sample_rate

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_max_sample_rate)

```rust
use dotrs_audio::codec::QOA_MAX_SAMPLE_RATE;

// 24-bit サンプルレート上限内か判定する
pub const fn valid_sample_rate(rate: u32) -> bool {
    rate >= 1 && rate <= QOA_MAX_SAMPLE_RATE
}
```

## qoa_initial_weights

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_initial_weights)

```rust
use dotrs_audio::codec::QOA_INITIAL_WEIGHTS;

// 既定 LMS 重みベクトルの参照
pub const INITIAL_WEIGHTS_COPY: [i32; 4] = QOA_INITIAL_WEIGHTS;
```

## qoa_scalefactor_tab

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_scalefactor_tab)

```rust
use dotrs_audio::codec::QOA_SCALEFACTOR_TAB;

// 安全な .get() 参照でスケールファクタ表の要素を読む
pub fn lookup_scalefactor(idx: usize) -> Option<i32> {
    QOA_SCALEFACTOR_TAB.get(idx).copied()
}
```

## qoa_reciprocal_tab

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_reciprocal_tab)

```rust
use dotrs_audio::codec::QOA_RECIPROCAL_TAB;

// 安全な .get() 参照で Q.16 逆数表の要素を読む
pub fn lookup_reciprocal(idx: usize) -> Option<i32> {
    QOA_RECIPROCAL_TAB.get(idx).copied()
}
```

## qoa_dequant_tab

[仕様を見る](../../docs/codec_qoa/QoaPrimitives.md#qoa_dequant_tab)

```rust
use dotrs_audio::codec::QOA_DEQUANT_TAB;

// 安全な .get() 連鎖で逆量子化テーブルの要素を読む
pub fn lookup_dequant(sf_idx: usize, qr_idx: usize) -> Option<i32> {
    QOA_DEQUANT_TAB
        .get(sf_idx)
        .and_then(|row| row.get(qr_idx))
        .copied()
}
```
