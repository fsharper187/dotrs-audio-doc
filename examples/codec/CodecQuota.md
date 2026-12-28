[サンプル集トップ](../index.md) > [codec](./index.md) > CodecQuota ｜ [仕様リファレンスへ戻る](../../docs/codec/CodecQuota.md)

# CodecQuota コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## new

[仕様を見る](../../docs/codec/CodecQuota.md#new)

```rust
use dotrs_audio::codec::CodecQuota;

const DEFAULT_QUOTA: CodecQuota = CodecQuota::new();

fn build_quota() -> CodecQuota {
    DEFAULT_QUOTA
}
```

## with_max_sample_rate

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_sample_rate)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_sample_rate(192_000);
```

## with_max_channels

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_channels)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_channels(8);
```

## with_max_frames

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_frames)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_frames(48_000 * 600);
```

## with_max_decode_alloc_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_decode_alloc_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_decode_alloc_bytes(64 * 1024 * 1024);
```

## with_max_memory_encode_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_memory_encode_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_memory_encode_bytes(64 * 1024 * 1024);
```

## with_max_stream_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_stream_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_stream_bytes(128 * 1024 * 1024);
```

## with_max_chunks

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_chunks)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_chunks(1_024);
```

## with_max_metadata_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_metadata_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_metadata_bytes(256 * 1024);
```

## with_max_block_align

[仕様を見る](../../docs/codec/CodecQuota.md#with_max_block_align)

```rust
use dotrs_audio::codec::CodecQuota;

const Q: CodecQuota = CodecQuota::new().with_max_block_align(4_096);
```

## max_sample_rate

[仕様を見る](../../docs/codec/CodecQuota.md#max_sample_rate)

```rust
use dotrs_audio::codec::CodecQuota;

fn rate_limit(quota: &CodecQuota) -> u32 {
    quota.max_sample_rate()
}
```

## max_channels

[仕様を見る](../../docs/codec/CodecQuota.md#max_channels)

```rust
use dotrs_audio::codec::CodecQuota;

fn channel_limit(quota: &CodecQuota) -> u16 {
    quota.max_channels()
}
```

## max_frames

[仕様を見る](../../docs/codec/CodecQuota.md#max_frames)

```rust
use dotrs_audio::codec::CodecQuota;

fn frame_limit(quota: &CodecQuota) -> u64 {
    quota.max_frames()
}
```

## max_decode_alloc_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#max_decode_alloc_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

fn decode_limit(quota: &CodecQuota) -> usize {
    quota.max_decode_alloc_bytes()
}
```

## max_memory_encode_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#max_memory_encode_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

fn encode_limit(quota: &CodecQuota) -> usize {
    quota.max_memory_encode_bytes()
}
```

## max_stream_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#max_stream_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

fn stream_limit(quota: &CodecQuota) -> u64 {
    quota.max_stream_bytes()
}
```

## max_chunks

[仕様を見る](../../docs/codec/CodecQuota.md#max_chunks)

```rust
use dotrs_audio::codec::CodecQuota;

fn chunk_limit(quota: &CodecQuota) -> usize {
    quota.max_chunks()
}
```

## max_metadata_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#max_metadata_bytes)

```rust
use dotrs_audio::codec::CodecQuota;

fn metadata_limit(quota: &CodecQuota) -> usize {
    quota.max_metadata_bytes()
}
```

## max_block_align

[仕様を見る](../../docs/codec/CodecQuota.md#max_block_align)

```rust
use dotrs_audio::codec::CodecQuota;

fn block_align_limit(quota: &CodecQuota) -> usize {
    quota.max_block_align()
}
```

## validate_sample_rate

[仕様を見る](../../docs/codec/CodecQuota.md#validate_sample_rate)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_rate(quota: &CodecQuota, sr: u32) -> CodecResult<()> {
    quota.validate_sample_rate(sr)
}
```

## validate_channels

[仕様を見る](../../docs/codec/CodecQuota.md#validate_channels)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_channels(quota: &CodecQuota, ch: u16) -> CodecResult<()> {
    quota.validate_channels(ch)
}
```

## validate_frames

[仕様を見る](../../docs/codec/CodecQuota.md#validate_frames)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_frames(quota: &CodecQuota, frames: u64) -> CodecResult<()> {
    quota.validate_frames(frames)
}
```

## validate_decode_alloc_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#validate_decode_alloc_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_decode_bytes(quota: &CodecQuota, bytes: usize) -> CodecResult<()> {
    quota.validate_decode_alloc_bytes(bytes)
}
```

## validate_memory_encode_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#validate_memory_encode_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_encode_bytes(quota: &CodecQuota, bytes: usize) -> CodecResult<()> {
    quota.validate_memory_encode_bytes(bytes)
}
```

## validate_stream_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#validate_stream_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_stream_bytes(quota: &CodecQuota, bytes: u64) -> CodecResult<()> {
    quota.validate_stream_bytes(bytes)
}
```

## validate_chunk_count

[仕様を見る](../../docs/codec/CodecQuota.md#validate_chunk_count)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_chunk_count(quota: &CodecQuota, count: usize) -> CodecResult<()> {
    quota.validate_chunk_count(count)
}
```

## validate_metadata_bytes

[仕様を見る](../../docs/codec/CodecQuota.md#validate_metadata_bytes)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_metadata_bytes(quota: &CodecQuota, bytes: u64) -> CodecResult<()> {
    quota.validate_metadata_bytes(bytes)
}
```

## validate_block_align

[仕様を見る](../../docs/codec/CodecQuota.md#validate_block_align)

```rust
use dotrs_audio::codec::{CodecQuota, CodecResult};

fn check_block_align(quota: &CodecQuota, align: u32) -> CodecResult<()> {
    quota.validate_block_align(align)
}
```

## quota_to_codec_quota

[仕様を見る](../../docs/codec/CodecQuota.md#quota_to_codec_quota)

```rust
use dotrs_audio::AudioQuota;
use dotrs_audio::codec::{CodecQuota, quota_to_codec_quota};

fn convert_quota(core_quota: &AudioQuota) -> CodecQuota {
    quota_to_codec_quota(core_quota)
}
```
