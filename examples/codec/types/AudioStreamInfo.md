[サンプル集トップ](../../index.md) > [codec](../index.md) > AudioStreamInfo ｜ [仕様リファレンスへ戻る](../../../docs/codec/types/AudioStreamInfo.md)

# AudioStreamInfo コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## basic_usage

[仕様を見る](../../../docs/codec/types/AudioStreamInfo.md)

```rust
use dotrs_audio::codec::{AudioStreamInfo, ContainerFormat, WaveSampleEncoding};

fn make_stereo_pcm_info(frames: u64) -> AudioStreamInfo {
    let channels = 2u16;
    let block_align = (channels as u32) * 2;
    AudioStreamInfo {
        container: ContainerFormat::Wav,
        encoding: WaveSampleEncoding::LpcmI16Le,
        sample_rate: 48_000,
        channels,
        bits_per_sample: 16,
        valid_bits_per_sample: 16,
        channel_mask: AudioStreamInfo::default_channel_mask(channels),
        block_align,
        samples_per_block: 1,
        total_frames: Some(frames),
        data_byte_len: frames.saturating_mul(block_align as u64),
        is_extensible: false,
    }
}
```
