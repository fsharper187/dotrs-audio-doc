[サンプル集トップ](../index.md) > [codec_wavpack](./index.md) > WavPackCrcAndConstants ｜ [仕様リファレンスへ戻る](../../docs/codec_wavpack/WavPackCrcAndConstants.md)

# `WavPackCrcAndConstants` コード例

## wavpack_crc_init

[仕様へ戻る](../../docs/codec_wavpack/WavPackCrcAndConstants.md#wavpack_crc_init)

```rust
use dotrs_audio::codec::{
    WAVPACK_HEADER_BYTES, WAVPACK_MAGIC, WAVPACK_STANDARD_SAMPLE_RATES,
    WAVPACK_TOTAL_SAMPLES_UNKNOWN, WAVPACK_VERSION_ENCODE, WAVPACK_VERSION_MAX,
    WAVPACK_VERSION_MIN, wavpack_crc_init,
};

pub fn inspect_wavpack_constants() -> (u32, usize, [u8; 4], Option<u32>, u64, u16, u16, u16) {
    let init_crc = wavpack_crc_init();
    let sr_48k = WAVPACK_STANDARD_SAMPLE_RATES.get(10).copied();
    (
        init_crc,
        WAVPACK_HEADER_BYTES,
        WAVPACK_MAGIC,
        sr_48k,
        WAVPACK_TOTAL_SAMPLES_UNKNOWN,
        WAVPACK_VERSION_ENCODE,
        WAVPACK_VERSION_MIN,
        WAVPACK_VERSION_MAX,
    )
}
```

## wavpack_crc_update

[仕様へ戻る](../../docs/codec_wavpack/WavPackCrcAndConstants.md#wavpack_crc_update)

```rust
use dotrs_audio::codec::{wavpack_crc_init, wavpack_crc_update};

pub fn compute_samples_crc(samples: &[i32]) -> u32 {
    let mut crc = wavpack_crc_init();
    for &sample in samples {
        crc = wavpack_crc_update(crc, sample);
    }
    crc
}
```
