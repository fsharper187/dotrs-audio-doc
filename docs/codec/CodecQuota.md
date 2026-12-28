[仕様トップ](../index.md) > [codec](./index.md) > CodecQuota ｜ [この型のコード例一覧へ](../../examples/codec/CodecQuota.md)

# CodecQuota

不正ヘッダによる巨大メモリ確保・チャンク洪水・DoS を防止するコーデック上限設定型と、コア側の `AudioQuota` から変換するブリッジ関数をまとめます。

* **ファサード公開パス：** `dotrs_audio::codec::{CodecQuota, quota_to_codec_quota}`（`quota_to_codec_quota` は `dotrs-audio` 固有ブリッジ）
* **基盤クレート公開パス：** `dotrs_audio_codec::CodecQuota`（常時公開）
* **必要な Cargo Feature：** `dotrs-audio` は `codec`
* **関連型：** `AudioQuota`（[core ドメイン](../core/index.md)） / [CodecError](./types/CodecError.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・既定値

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct CodecQuota { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`, `Default`（`Self::new()` を返します）
* 全公開メソッドは `pub const fn` であり、`const` コンテキストでも構築・設定・検証できます。

| 非公開フィールド | 型 | 既定値 | 用途 |
| :--- | :--- | :--- | :--- |
| `max_sample_rate` | `u32` | `384_000`（384 kHz） | 最大サンプルレート |
| `max_channels` | `u16` | `32` | 最大チャンネル数 |
| `max_frames` | `u64` | `1_073_741_824` | 最大フレーム数 |
| `max_decode_alloc_bytes` | `usize` | `268_435_456`（256 MiB） | 一括デコード時の最大メモリ確保バイト数 |
| `max_memory_encode_bytes` | `usize` | `268_435_456`（256 MiB） | インメモリエンコード時の最大出力バイト数 |
| `max_stream_bytes` | `u64` | `u64::MAX` | 処理対象の最大ストリーム総バイト数 |
| `max_chunks` | `usize` | `4_096` | コンテナ走査時の最大チャンク数 |
| `max_metadata_bytes` | `usize` | `1_048_576`（1 MiB） | メタデータ／拡張ヘッダチャンク最大バイト数 |
| `max_block_align` | `usize` | `65_536`（64 KiB） | 許可する最大 `block_align` バイト数 |

---

## API リファレンス

### new

[コード例を見る](../../examples/codec/CodecQuota.md#new)

```rust
pub const fn new() -> Self
```

既定値（384 kHz / 32 ch / 256 MiB / 4,096 チャンク）の `CodecQuota` を返します。

### with_max_sample_rate

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_sample_rate)

```rust
pub const fn with_max_sample_rate(mut self, max_sample_rate: u32) -> Self
```

最大サンプルレート（Hz）を設定して返します。

### with_max_channels

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_channels)

```rust
pub const fn with_max_channels(mut self, max_channels: u16) -> Self
```

最大チャンネル数を設定して返します。

### with_max_frames

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_frames)

```rust
pub const fn with_max_frames(mut self, max_frames: u64) -> Self
```

最大フレーム数を設定して返します。

### with_max_decode_alloc_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_decode_alloc_bytes)

```rust
pub const fn with_max_decode_alloc_bytes(mut self, max_decode_alloc_bytes: usize) -> Self
```

一括デコード時の最大メモリ確保バイト数を設定して返します。

### with_max_memory_encode_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_memory_encode_bytes)

```rust
pub const fn with_max_memory_encode_bytes(mut self, max_memory_encode_bytes: usize) -> Self
```

インメモリエンコード時の最大出力バイト数を設定して返します。

### with_max_stream_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_stream_bytes)

```rust
pub const fn with_max_stream_bytes(mut self, max_stream_bytes: u64) -> Self
```

処理対象の最大ストリーム総バイト数を設定して返します。

### with_max_chunks

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_chunks)

```rust
pub const fn with_max_chunks(mut self, max_chunks: usize) -> Self
```

コンテナ走査時の最大チャンク数を設定して返します。

### with_max_metadata_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_metadata_bytes)

```rust
pub const fn with_max_metadata_bytes(mut self, max_metadata_bytes: usize) -> Self
```

メタデータ／拡張ヘッダチャンクの最大バイト数を設定して返します。

### with_max_block_align

[コード例を見る](../../examples/codec/CodecQuota.md#with_max_block_align)

```rust
pub const fn with_max_block_align(mut self, max_block_align: usize) -> Self
```

許可する最大 `block_align` バイト数を設定して返します。

### max_sample_rate

[コード例を見る](../../examples/codec/CodecQuota.md#max_sample_rate)

```rust
pub const fn max_sample_rate(&self) -> u32
```

最大サンプルレート（Hz）を返します。

### max_channels

[コード例を見る](../../examples/codec/CodecQuota.md#max_channels)

```rust
pub const fn max_channels(&self) -> u16
```

最大チャンネル数を返します。

### max_frames

[コード例を見る](../../examples/codec/CodecQuota.md#max_frames)

```rust
pub const fn max_frames(&self) -> u64
```

最大フレーム数を返します。

### max_decode_alloc_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#max_decode_alloc_bytes)

```rust
pub const fn max_decode_alloc_bytes(&self) -> usize
```

一括デコード時の最大メモリ確保バイト数を返します。

### max_memory_encode_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#max_memory_encode_bytes)

```rust
pub const fn max_memory_encode_bytes(&self) -> usize
```

インメモリエンコード時の最大出力バイト数を返します。

### max_stream_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#max_stream_bytes)

```rust
pub const fn max_stream_bytes(&self) -> u64
```

最大ストリーム総バイト数を返します。

### max_chunks

[コード例を見る](../../examples/codec/CodecQuota.md#max_chunks)

```rust
pub const fn max_chunks(&self) -> usize
```

最大チャンク数を返します。

### max_metadata_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#max_metadata_bytes)

```rust
pub const fn max_metadata_bytes(&self) -> usize
```

最大メタデータバイト数を返します。

### max_block_align

[コード例を見る](../../examples/codec/CodecQuota.md#max_block_align)

```rust
pub const fn max_block_align(&self) -> usize
```

最大 `block_align` バイト数を返します。

### validate_sample_rate

[コード例を見る](../../examples/codec/CodecQuota.md#validate_sample_rate)

```rust
pub const fn validate_sample_rate(&self, sample_rate: u32) -> CodecResult<()>
```

* **失敗条件：** `sample_rate == 0` は `InvalidSampleRate`、`max_sample_rate` 超過は `QuotaExceeded` を返します。

### validate_channels

[コード例を見る](../../examples/codec/CodecQuota.md#validate_channels)

```rust
pub const fn validate_channels(&self, channels: u16) -> CodecResult<()>
```

* **失敗条件：** `channels == 0` は `InvalidChannelCount`、`max_channels` 超過は `QuotaExceeded` を返します。

### validate_frames

[コード例を見る](../../examples/codec/CodecQuota.md#validate_frames)

```rust
pub const fn validate_frames(&self, frames: u64) -> CodecResult<()>
```

* **失敗条件：** `max_frames` 超過は `QuotaExceeded` を返します。

### validate_decode_alloc_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#validate_decode_alloc_bytes)

```rust
pub const fn validate_decode_alloc_bytes(&self, bytes: usize) -> CodecResult<()>
```

* **失敗条件：** `max_decode_alloc_bytes` 超過は `QuotaExceeded` を返します。

### validate_memory_encode_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#validate_memory_encode_bytes)

```rust
pub const fn validate_memory_encode_bytes(&self, bytes: usize) -> CodecResult<()>
```

* **失敗条件：** `max_memory_encode_bytes` 超過は `QuotaExceeded` を返します。

### validate_stream_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#validate_stream_bytes)

```rust
pub const fn validate_stream_bytes(&self, bytes: u64) -> CodecResult<()>
```

* **失敗条件：** `max_stream_bytes` 超過は `QuotaExceeded` を返します。

### validate_chunk_count

[コード例を見る](../../examples/codec/CodecQuota.md#validate_chunk_count)

```rust
pub const fn validate_chunk_count(&self, count: usize) -> CodecResult<()>
```

* **失敗条件：** `max_chunks` 超過は `QuotaExceeded` を返します。

### validate_metadata_bytes

[コード例を見る](../../examples/codec/CodecQuota.md#validate_metadata_bytes)

```rust
pub const fn validate_metadata_bytes(&self, bytes: u64) -> CodecResult<()>
```

* **失敗条件：** `bytes > (self.max_metadata_bytes as u64)` の場合は `QuotaExceeded` を返します。

### validate_block_align

[コード例を見る](../../examples/codec/CodecQuota.md#validate_block_align)

```rust
pub const fn validate_block_align(&self, block_align: u32) -> CodecResult<()>
```

* **失敗条件：** `block_align == 0` は `InvalidBlockAlign`、`(block_align as usize) > self.max_block_align` は `QuotaExceeded` を返します。

### quota_to_codec_quota

[コード例を見る](../../examples/codec/CodecQuota.md#quota_to_codec_quota)

```rust
pub const fn quota_to_codec_quota(quota: &AudioQuota) -> CodecQuota
```

`CodecQuota::new()` を起点として、`AudioQuota`（[core ドメイン](../core/index.md)）から以下の 4 項目を転写し、その他の項目は既定値を維持します。

| `CodecQuota` 項目 | 転写元 |
| :--- | :--- |
| `max_sample_rate` | `quota.max_sample_rate()` |
| `max_channels` | `quota.max_channels()` |
| `max_decode_alloc_bytes` | `quota.max_wav_bytes()` |
| `max_memory_encode_bytes` | `quota.max_wav_bytes()` |
