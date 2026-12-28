[サンプル集トップ](../../index.md) > [codec_qoa](../index.md) > QoaHeaderAndLms ｜ [仕様リファレンスへ戻る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md)

# QoaHeaderAndLms コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## qoaframeheader_parse_bytes

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoaframeheader_parse_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult, QoaFrameHeader};

// 8 バイト BE 配列からフレームヘッダを解析・検証する
pub fn parse_header(raw: &[u8; 8]) -> CodecResult<QoaFrameHeader> {
    let quota = CodecQuota::new();
    QoaFrameHeader::parse_bytes(raw, &quota)
}
```

## qoaframeheader_encode_bytes

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoaframeheader_encode_bytes)

```rust
use dotrs_audio::codec::QoaFrameHeader;

// フレームヘッダを 8 バイト BE 配列へ符号化する
pub const fn encode_header(header: &QoaFrameHeader) -> [u8; 8] {
    header.encode_bytes()
}
```

## qoalms_new

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_new)

```rust
use dotrs_audio::codec::QoaLms;

// 初期 LMS 状態（履歴ゼロ・既定重み）を構築する
pub const INITIAL_LMS: QoaLms = QoaLms::new();
```

## qoalms_from_i16_arrays

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_from_i16_arrays)

```rust
use dotrs_audio::codec::QoaLms;

// i16 配列ペアから LMS 状態を復元する
pub const fn restore_lms(history: [i16; 4], weights: [i16; 4]) -> QoaLms {
    QoaLms::from_i16_arrays(history, weights)
}
```

## qoalms_predict

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_predict)

```rust
use dotrs_audio::codec::QoaLms;

// 次のサンプル値を予測する
pub const fn predict_next(lms: &QoaLms) -> i32 {
    lms.predict()
}
```

## qoalms_reconstruct

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_reconstruct)

```rust
use dotrs_audio::codec::QoaLms;

// 予測値と逆量子化残差から 16-bit サンプルを再構成する
pub const fn reconstruct_sample(predicted: i32, dequant_residual: i32) -> i16 {
    QoaLms::reconstruct(predicted, dequant_residual)
}
```

## qoalms_update

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_update)

```rust
use dotrs_audio::codec::QoaLms;

// 再構成サンプルと逆量子化残差で LMS 状態を更新する
pub const fn step_lms(lms: &mut QoaLms, sample: i16, dequant_residual: i32) {
    lms.update(sample, dequant_residual);
}
```

## qoalms_weights_sq_sum

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_weights_sq_sum)

```rust
use dotrs_audio::codec::QoaLms;

// 重みベクトルの二乗和を取得する
pub const fn weight_energy(lms: &QoaLms) -> i64 {
    lms.weights_sq_sum()
}
```

## qoalms_weights_penalty

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_weights_penalty)

```rust
use dotrs_audio::codec::QoaLms;

// 重み発散抑止用の探索ペナルティを取得する
pub const fn weight_penalty(lms: &QoaLms) -> u64 {
    lms.weights_penalty()
}
```

## qoalms_prepare_for_frame_header

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_prepare_for_frame_header)

```rust
use dotrs_audio::codec::QoaLms;

// フレーム境界で重み発散を検査してヘッダ用配列と内部状態を同期する
pub fn sync_frame_header(lms: &mut QoaLms) -> ([i16; 4], [i16; 4]) {
    lms.prepare_for_frame_header()
}
```

## qoalms_from_be_bytes

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_from_be_bytes)

```rust
use dotrs_audio::codec::QoaLms;

// 16 バイト BE LMS ブロックから状態を復元する
pub fn parse_lms_block(bytes: &[u8]) -> Option<QoaLms> {
    QoaLms::from_be_bytes(bytes)
}
```

## qoalms_to_be_bytes_from_arrays

[仕様を見る](../../../docs/codec_qoa/types/QoaHeaderAndLms.md#qoalms_to_be_bytes_from_arrays)

```rust
use dotrs_audio::codec::QoaLms;

// [i16; 4] ペアを 16 バイト BE LMS ブロックへ変換する
pub fn encode_lms_block(history: [i16; 4], weights: [i16; 4]) -> [u8; 16] {
    QoaLms::to_be_bytes_from_arrays(history, weights)
}
```
