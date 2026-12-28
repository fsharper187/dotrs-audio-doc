[サンプル集トップ](../../index.md) > [codec_aiff_au](../index.md) > AiffEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md)

# AiffEncodeOptions コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## new

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#new)

```rust
use dotrs_audio::codec::{AiffEncodeOptions, AiffSampleEncoding};

// 既定設定（Auto モード・既定クォータ）を構築する
pub const DEFAULT_AIFF_OPTS: AiffEncodeOptions =
    AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI16Be);
```

## with_container_mode

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_container_mode)

```rust
use dotrs_audio::codec::{AiffContainerMode, AiffEncodeOptions, AiffSampleEncoding};

// 出力コンテナ形式を AIFC に固定する
pub const FORCE_AIFC: AiffEncodeOptions =
    AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::LpcmI16Be)
        .with_container_mode(AiffContainerMode::Aifc);
```

## with_encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_encoding)

```rust
use dotrs_audio::codec::{AiffEncodeOptions, AiffSampleEncoding};

// サンプル符号化形式を 24-bit BE へ変更する
pub const fn as_i24(opts: AiffEncodeOptions) -> AiffEncodeOptions {
    opts.with_encoding(AiffSampleEncoding::LpcmI24Be)
}
```

## with_sample_rate

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_sample_rate)

```rust
use dotrs_audio::codec::AiffEncodeOptions;

// サンプルレートを 96kHz へ変更する
pub const fn as_96k(opts: AiffEncodeOptions) -> AiffEncodeOptions {
    opts.with_sample_rate(96_000)
}
```

## with_channels

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_channels)

```rust
use dotrs_audio::codec::AiffEncodeOptions;

// チャンネル数をモノラルへ変更する
pub const fn as_mono(opts: AiffEncodeOptions) -> AiffEncodeOptions {
    opts.with_channels(1)
}
```

## with_compression_type

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_compression_type)

```rust
use dotrs_audio::codec::{AiffContainerMode, AiffEncodeOptions, AiffSampleEncoding};

// AIFC 書き出し時の FourCC を明示指定する
pub const FLOAT_FL32_UPPER: AiffEncodeOptions =
    AiffEncodeOptions::new(48_000, 2, AiffSampleEncoding::IeeeFloat32Be)
        .with_container_mode(AiffContainerMode::Aifc)
        .with_compression_type(*b"FL32");
```

## with_ima4_comm_packet_count

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_ima4_comm_packet_count)

```rust
use dotrs_audio::codec::{AiffEncodeOptions, AiffSampleEncoding};

// ima4 書き出し時に COMM.numSampleFrames へパケット数を記録する
pub const IMA4_PACKET_COUNT_OPTS: AiffEncodeOptions =
    AiffEncodeOptions::new(22_050, 1, AiffSampleEncoding::Ima4Adpcm)
        .with_ima4_comm_packet_count(true);
```

## with_quota

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{AiffEncodeOptions, CodecQuota};

// メモリ上限クォータを差し替える
pub const fn with_custom_quota(opts: AiffEncodeOptions, quota: CodecQuota) -> AiffEncodeOptions {
    opts.with_quota(quota)
}
```

## container_mode

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#container_mode)

```rust
use dotrs_audio::codec::{AiffContainerMode, AiffEncodeOptions};

// 設定中のコンテナモードを取得する
pub const fn get_mode(opts: &AiffEncodeOptions) -> AiffContainerMode {
    opts.container_mode()
}
```

## encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#encoding)

```rust
use dotrs_audio::codec::{AiffEncodeOptions, AiffSampleEncoding};

// 設定中のサンプル符号化形式を取得する
pub const fn get_encoding(opts: &AiffEncodeOptions) -> AiffSampleEncoding {
    opts.encoding()
}
```

## sample_rate

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#sample_rate)

```rust
use dotrs_audio::codec::AiffEncodeOptions;

// 設定中のサンプルレートを取得する
pub const fn get_rate(opts: &AiffEncodeOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#channels)

```rust
use dotrs_audio::codec::AiffEncodeOptions;

// 設定中のチャンネル数を取得する
pub const fn get_channels(opts: &AiffEncodeOptions) -> u16 {
    opts.channels()
}
```

## compression_type

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#compression_type)

```rust
use dotrs_audio::codec::AiffEncodeOptions;

// 明示指定されている FourCC を取得する
pub const fn get_fourcc(opts: &AiffEncodeOptions) -> Option<[u8; 4]> {
    opts.compression_type()
}
```

## ima4_comm_packet_count

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#ima4_comm_packet_count)

```rust
use dotrs_audio::codec::AiffEncodeOptions;

// ima4 パケット数記録フラグを取得する
pub const fn get_packet_count_flag(opts: &AiffEncodeOptions) -> bool {
    opts.ima4_comm_packet_count()
}
```

## quota

[仕様を見る](../../../docs/codec_aiff_au/types/AiffEncodeOptions.md#quota)

```rust
use dotrs_audio::codec::{AiffEncodeOptions, CodecQuota};

// 適用中のクォータを取得する
pub const fn get_quota(opts: &AiffEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
