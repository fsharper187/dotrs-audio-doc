[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacStreamInfo ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacStreamInfo.md)

# FlacStreamInfo

RFC 9639 §8.2 の `STREAMINFO` メタデータブロック（固定長 34 バイト）を表す構造体です。

* **所属クレート / モジュール：** `dotrs_audio_codec::FlacStreamInfo`（定義：`dotrs_audio_codec::flac::metadata::FlacStreamInfo`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・公開フィールド・実装トレイト

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct FlacStreamInfo {
    pub min_block_size: u16,
    pub max_block_size: u16,
    pub min_frame_size: u32,
    pub max_frame_size: u32,
    pub sample_rate: u32,
    pub channels: u8,
    pub bits_per_sample: u8,
    pub total_samples: u64,
    pub md5_signature: [u8; 16],
}
```

| トレイト | 備考 |
| :--- | :--- |
| `Clone`, `Copy` | 軽量値型 |
| `Debug` | デバッグ整形出力 |
| `Eq`, `PartialEq` | 値比較 |

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `min_block_size` | `u16` | 最小ブロックサイズ（サンプル数、`16..=65_535`） |
| `max_block_size` | `u16` | 最大ブロックサイズ（サンプル数、`16..=65_535`） |
| `min_frame_size` | `u32` | 最小フレームサイズ（バイト、`0` は不明） |
| `max_frame_size` | `u32` | 最大フレームサイズ（バイト、`0` は不明） |
| `sample_rate` | `u32` | サンプルレート（Hz、20-bit） |
| `channels` | `u8` | チャンネル数（`1..=8`） |
| `bits_per_sample` | `u8` | 量子化ビット深度（`4..=32`） |
| `total_samples` | `u64` | 総サンプルフレーム数（36-bit、`0` は不明） |
| `md5_signature` | `[u8; 16]` | 未圧縮音声の MD5 署名（全ゼロは未記録） |

---

## メソッド一覧

| メソッド | 概要 | コード例 |
| :--- | :--- | :--- |
| `parse_bytes` | 34 バイト配列を厳格解析・クォータ検証 | [例](../../../examples/codec_flac/types/FlacStreamInfo.md#parse_bytes) |
| `encode_bytes` | 34 バイト Big-Endian 配列へ符号化（`const fn`） | [例](../../../examples/codec_flac/types/FlacStreamInfo.md#encode_bytes) |
| `has_md5` | 非ゼロ MD5 署名が記録されているか判定（`const fn`） | [例](../../../examples/codec_flac/types/FlacStreamInfo.md#has_md5) |

---

## メソッド詳細

### parse_bytes

[コード例を見る](../../../examples/codec_flac/types/FlacStreamInfo.md#parse_bytes)

```rust
pub fn parse_bytes(bytes: &[u8; 34], quota: &CodecQuota) -> CodecResult<Self>
```

RFC 9639 §8.2 に従い、固定長 34 バイト（[FLAC_STREAMINFO_BYTES](../FlacConstants.md#flac_streaminfo_bytes)）の `STREAMINFO` ペイロードを厳格に解析・検証します。

* **検証項目：**
  * `min_block_size >= 16`、`max_block_size >= 16`、`min_block_size <= max_block_size`
  * `min_frame_size > 0 && max_frame_size > 0` 時に `min_frame_size <= max_frame_size`
  * `sample_rate > 0` および `quota.validate_sample_rate`
  * `quota.validate_channels`
  * `bits_per_sample` が `4..=32`
  * `total_samples > 0` 時に `quota.validate_frames`

### encode_bytes

[コード例を見る](../../../examples/codec_flac/types/FlacStreamInfo.md#encode_bytes)

```rust
pub const fn encode_bytes(&self) -> [u8; 34]
```

構造体の内容を RFC 9639 §8.2 形式の Big-Endian 34 バイト配列へ符号化します。

### has_md5

[コード例を見る](../../../examples/codec_flac/types/FlacStreamInfo.md#has_md5)

```rust
pub const fn has_md5(&self) -> bool
```

`md5_signature` に非ゼロバイトが 1 つ以上含まれている場合に `true` を返します。
