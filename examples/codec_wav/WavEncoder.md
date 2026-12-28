[サンプル集トップ](../index.md) > [codec_wav](./index.md) > WavEncoder ｜ [仕様リファレンスへ戻る](../../docs/codec_wav/WavEncoder.md)

# WavEncoder コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## create

[仕様を見る](../../docs/codec_wav/WavEncoder.md#create)

```rust
#[cfg(feature = "codec-wav")]
fn encode_rf64_sine_like(samples_f32: &[f32]) -> dotrs_audio::codec::CodecResult<alloc::vec::Vec<u8>> {
    use alloc::boxed::Box;
    use dotrs_audio::codec::{
        AudioEncoder, CodecWriteSeek, VecWriter, WavContainerMode, WavEncodeOptions, WavEncoder,
        WaveSampleEncoding,
    };

    let opts = WavEncodeOptions::new(48_000, 2, WaveSampleEncoding::IeeeFloat32Le)
        .with_container_mode(WavContainerMode::AutoRf64);
    let mut writer = VecWriter::new(opts.quota().max_memory_encode_bytes());
    {
        let boxed: Box<dyn CodecWriteSeek + '_> = Box::new(&mut writer);
        let mut enc = WavEncoder::create(boxed, &opts)?;
        let _ = enc.encode_frames_f32(samples_f32)?;
        let _ = enc.encode_silence_frames(480)?;
        let _ = enc.finalize()?;
    }
    Ok(writer.into_vec())
}
```

## DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK

[仕様を見る](../../docs/codec_wav/WavEncoder.md#default_ima_adpcm_samples_per_block)

```rust
#[cfg(feature = "codec-wav")]
fn ima_default_options() -> dotrs_audio::codec::WavEncodeOptions {
    use dotrs_audio::codec::{
        DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK, WavEncodeOptions, WaveSampleEncoding,
    };

    WavEncodeOptions::new(44_100, 1, WaveSampleEncoding::ImaAdpcm)
        .with_adpcm_samples_per_block(DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK)
}
```

## DEFAULT_MS_ADPCM_COEFFS

[仕様を見る](../../docs/codec_wav/WavEncoder.md#default_ms_adpcm_coeffs)

```rust
#[cfg(feature = "codec-wav")]
fn ms_coeff_count() -> usize {
    dotrs_audio::codec::DEFAULT_MS_ADPCM_COEFFS.len()
}
```

## DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK

[仕様を見る](../../docs/codec_wav/WavEncoder.md#default_ms_adpcm_samples_per_block)

```rust
#[cfg(feature = "codec-wav")]
fn ms_default_options() -> dotrs_audio::codec::WavEncodeOptions {
    use dotrs_audio::codec::{
        DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK, WavEncodeOptions, WaveSampleEncoding,
    };

    WavEncodeOptions::new(44_100, 2, WaveSampleEncoding::MsAdpcm)
        .with_adpcm_samples_per_block(DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK)
}
```
