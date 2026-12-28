[仕様トップ](../index.md) > [codec_opus](./index.md) > OpusConstants ｜ [この型のコード例一覧へ](../../examples/codec_opus/OpusConstants.md)

# OpusConstants

RFC 6716 / RFC 7845 Opus 実装で公開されている全 15 件の定数リファレンスです。

- **クレート／モジュール：** `dotrs_audio_codec::opus`（ルート `dotrs_audio_codec` でも全件再エクスポート）
- **必要な Cargo Feature：** `opus`

## 定数一覧

| 定数 | 型 | 確定値 | 用途 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `OPUS_DEFAULT_MONO_BITRATE_BPS` | `u32` | `64_000` | モノラル既定ターゲットビットレート（bps） | [例](../../examples/codec_opus/OpusConstants.md#opus_default_mono_bitrate_bps) |
| `OPUS_DEFAULT_PRESKIP_48K` | `u16` | `312` | 標準モード既定 `pre_skip`（48 kHz 基準 6.5 ms） | [例](../../examples/codec_opus/OpusConstants.md#opus_default_preskip_48k) |
| `OPUS_DEFAULT_SAMPLE_RATE` | `u32` | `48_000` | 標準デコード出力サンプルレート（Hz、RFC 7845 固定） | [例](../../examples/codec_opus/OpusConstants.md#opus_default_sample_rate) |
| `OPUS_DEFAULT_STEREO_BITRATE_BPS` | `u32` | `96_000` | ステレオ既定ターゲットビットレート（bps） | [例](../../examples/codec_opus/OpusConstants.md#opus_default_stereo_bitrate_bps) |
| `OPUS_DEFAULT_VENDOR_STRING` | `&str` | `"dotrs-audio 0.1.9"` | `OpusTags` の既定ベンダ文字列 | [例](../../examples/codec_opus/OpusConstants.md#opus_default_vendor_string) |
| `OPUS_HEAD_MAGIC` | `[u8; 8]` | `*b"OpusHead"` | RFC 7845 `OpusHead` 識別マジック | [例](../../examples/codec_opus/OpusConstants.md#opus_head_magic) |
| `OPUS_HEAD_MIN_BYTES` | `usize` | `19` | `OpusHead` 最小バイト長（Family 0 固定長） | [例](../../examples/codec_opus/OpusConstants.md#opus_head_min_bytes) |
| `OPUS_LOWDELAY_PRESKIP_48K` | `u16` | `120` | `LowDelay` / `ForceCelt` 既定 `pre_skip`（48 kHz 基準 2.5 ms） | [例](../../examples/codec_opus/OpusConstants.md#opus_lowdelay_preskip_48k) |
| `OPUS_MAX_BITRATE_BPS` | `u32` | `510_000` | RFC 6716 最大ビットレート（bps） | [例](../../examples/codec_opus/OpusConstants.md#opus_max_bitrate_bps) |
| `OPUS_MAX_FRAME_SAMPLES_48K` | `usize` | `2_880` | 1 Opus フレーム最大サンプル数（48 kHz 基準 60 ms） | [例](../../examples/codec_opus/OpusConstants.md#opus_max_frame_samples_48k) |
| `OPUS_MAX_FRAMES_PER_PACKET` | `usize` | `48` | 1 パケット内の最大フレーム数（RFC 6716 §3.2.5） | [例](../../examples/codec_opus/OpusConstants.md#opus_max_frames_per_packet) |
| `OPUS_MAX_PACKET_SAMPLES_48K` | `usize` | `5_760` | 1 パケット最大総再生サンプル数（48 kHz 基準 120 ms） | [例](../../examples/codec_opus/OpusConstants.md#opus_max_packet_samples_48k) |
| `OPUS_MIN_BITRATE_BPS` | `u32` | `6_000` | RFC 6716 最小ビットレート（bps） | [例](../../examples/codec_opus/OpusConstants.md#opus_min_bitrate_bps) |
| `OPUS_PREROLL_SAMPLES_48K` | `u64` | `3_840` | シーク時プリロール推奨サンプル数（48 kHz 基準 80 ms） | [例](../../examples/codec_opus/OpusConstants.md#opus_preroll_samples_48k) |
| `OPUS_TAGS_MAGIC` | `[u8; 8]` | `*b"OpusTags"` | RFC 7845 `OpusTags` 識別マジック | [例](../../examples/codec_opus/OpusConstants.md#opus_tags_magic) |

## 定数詳細

### OPUS_DEFAULT_MONO_BITRATE_BPS

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_default_mono_bitrate_bps)

```rust
pub const OPUS_DEFAULT_MONO_BITRATE_BPS: u32 = 64_000;
```

- **定義元：** `opus::enc_types`

`OpusEncodeOptions::bitrate_bps == 0`（自動）かつモノラル（1ch）のときに選択される既定ビットレート（64,000 bps）です。

### OPUS_DEFAULT_PRESKIP_48K

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_default_preskip_48k)

```rust
pub const OPUS_DEFAULT_PRESKIP_48K: u16 = 312;
```

- **定義元：** `opus::enc_types`

標準モード（SILK / Hybrid / 自動選択）のエンコーダ遅延補償値（48 kHz 基準 312 サンプル＝6.5 ms）です。

### OPUS_DEFAULT_SAMPLE_RATE

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_default_sample_rate)

```rust
pub const OPUS_DEFAULT_SAMPLE_RATE: u32 = 48_000;
```

- **定義元：** `opus::types`

RFC 7845 で規定された Opus デコーダ標準出力サンプルレート（48,000 Hz）です。

### OPUS_DEFAULT_STEREO_BITRATE_BPS

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_default_stereo_bitrate_bps)

```rust
pub const OPUS_DEFAULT_STEREO_BITRATE_BPS: u32 = 96_000;
```

- **定義元：** `opus::enc_types`

`OpusEncodeOptions::bitrate_bps == 0`（自動）かつ 2ch 以上のときに選択される既定ビットレート（96,000 bps）です。

### OPUS_DEFAULT_VENDOR_STRING

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_default_vendor_string)

```rust
pub const OPUS_DEFAULT_VENDOR_STRING: &str = "dotrs-audio 0.1.9";
```

- **定義元：** `opus::enc_types`

`OggOpusEncodeOptions::vendor` が `None` の場合に `OpusTags` へ書き出される既定のベンダ文字列です。

### OPUS_HEAD_MAGIC

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_head_magic)

```rust
pub const OPUS_HEAD_MAGIC: [u8; 8] = *b"OpusHead";
```

- **定義元：** `opus::header`

RFC 7845 §5.1 の `OpusHead` 識別ヘッダ先頭 8 バイトのマジックシグネチャです。

### OPUS_HEAD_MIN_BYTES

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_head_min_bytes)

```rust
pub const OPUS_HEAD_MIN_BYTES: usize = 19;
```

- **定義元：** `opus::header`

`OpusHead` パケットの最小バイト長です。Mapping Family `0` ではちょうど 19 バイト固定となります。

### OPUS_LOWDELAY_PRESKIP_48K

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_lowdelay_preskip_48k)

```rust
pub const OPUS_LOWDELAY_PRESKIP_48K: u16 = 120;
```

- **定義元：** `opus::enc_types`

`OpusApplication::LowDelay` または `OpusModePolicy::ForceCelt` 時に推奨される `pre_skip`（48 kHz 基準 120 サンプル＝2.5 ms）です。

### OPUS_MAX_BITRATE_BPS

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_max_bitrate_bps)

```rust
pub const OPUS_MAX_BITRATE_BPS: u32 = 510_000;
```

- **定義元：** `opus::enc_types`

RFC 6716 で許可される最大ターゲットビットレート（510,000 bps）です。

### OPUS_MAX_FRAME_SAMPLES_48K

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_max_frame_samples_48k)

```rust
pub const OPUS_MAX_FRAME_SAMPLES_48K: usize = 2_880;
```

- **定義元：** `opus::types`

1 Opus フレームあたりの最大サンプルフレーム数（48 kHz 基準 60 ms＝2,880 サンプル）です。

### OPUS_MAX_FRAMES_PER_PACKET

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_max_frames_per_packet)

```rust
pub const OPUS_MAX_FRAMES_PER_PACKET: usize = 48;
```

- **定義元：** `opus::types`

RFC 6716 §3.2.5 で規定される 1 パケット内の最大フレーム数（48 フレーム）です。

### OPUS_MAX_PACKET_SAMPLES_48K

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_max_packet_samples_48k)

```rust
pub const OPUS_MAX_PACKET_SAMPLES_48K: usize = 5_760;
```

- **定義元：** `opus::types`

1 Opus パケットあたりの最大総再生サンプルフレーム数（48 kHz 基準 120 ms＝5,760 サンプル）です。

### OPUS_MIN_BITRATE_BPS

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_min_bitrate_bps)

```rust
pub const OPUS_MIN_BITRATE_BPS: u32 = 6_000;
```

- **定義元：** `opus::enc_types`

RFC 6716 で許可される最小ターゲットビットレート（6,000 bps）です。

### OPUS_PREROLL_SAMPLES_48K

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_preroll_samples_48k)

```rust
pub const OPUS_PREROLL_SAMPLES_48K: u64 = 3_840;
```

- **定義元：** `opus::types`

RFC 7845 §4.6 で推奨されるシーク時プリロールサンプル数（48 kHz 基準 80 ms＝3,840 サンプル）です。

### OPUS_TAGS_MAGIC

[コード例を見る](../../examples/codec_opus/OpusConstants.md#opus_tags_magic)

```rust
pub const OPUS_TAGS_MAGIC: [u8; 8] = *b"OpusTags";
```

- **定義元：** `opus::header`

RFC 7845 §5.2 の `OpusTags` コメントヘッダ先頭 8 バイトのマジックシグネチャです。
