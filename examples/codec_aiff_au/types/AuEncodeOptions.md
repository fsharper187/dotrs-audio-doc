[サンプル集トップ](../../index.md) > [codec_aiff_au](../index.md) > AuEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md)

# AuEncodeOptions コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## new

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#new)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// 既定設定（アノテーション空・既定クォータ）を構築する
pub const DEFAULT_AU_OPTS: AuEncodeOptions =
    AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be);
```

## with_annotation

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#with_annotation)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// UTF-8 アノテーション文字列を設定する
pub fn with_label(label: &str) -> AuEncodeOptions {
    AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be).with_annotation(label)
}
```

## with_annotation_bytes

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#with_annotation_bytes)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// 任意バイト列のアノテーションを設定する
pub fn with_raw_label(label: &[u8]) -> AuEncodeOptions {
    AuEncodeOptions::new(16_000, 1, AuSampleEncoding::G711ALaw).with_annotation_bytes(label)
}
```

## with_encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#with_encoding)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// サンプル符号化形式を 32-bit Float BE に変更する
pub const FLOAT_AU_OPTS: AuEncodeOptions =
    AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be)
        .with_encoding(AuSampleEncoding::IeeeFloat32Be);
```

## with_sample_rate

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#with_sample_rate)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// サンプルレートを 24kHz に変更する
pub const RATE_24K_OPTS: AuEncodeOptions =
    AuEncodeOptions::new(48_000, 1, AuSampleEncoding::LpcmI16Be).with_sample_rate(24_000);
```

## with_channels

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#with_channels)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// チャンネル数をステレオに変更する
pub const STEREO_AU_OPTS: AuEncodeOptions =
    AuEncodeOptions::new(48_000, 1, AuSampleEncoding::LpcmI16Be).with_channels(2);
```

## with_quota

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding, CodecQuota};

// カスタムクォータを設定する
pub const fn with_custom_quota(quota: CodecQuota) -> AuEncodeOptions {
    AuEncodeOptions::new(48_000, 2, AuSampleEncoding::LpcmI16Be).with_quota(quota)
}
```

## encoding

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#encoding)

```rust
use dotrs_audio::codec::{AuEncodeOptions, AuSampleEncoding};

// 設定中の符号化形式を取得する
pub const fn get_encoding(opts: &AuEncodeOptions) -> AuSampleEncoding {
    opts.encoding()
}
```

## sample_rate

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#sample_rate)

```rust
use dotrs_audio::codec::AuEncodeOptions;

// 設定中のサンプルレートを取得する
pub const fn get_rate(opts: &AuEncodeOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#channels)

```rust
use dotrs_audio::codec::AuEncodeOptions;

// 設定中のチャンネル数を取得する
pub const fn get_channels(opts: &AuEncodeOptions) -> u16 {
    opts.channels()
}
```

## annotation_bytes

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#annotation_bytes)

```rust
use dotrs_audio::codec::AuEncodeOptions;

// 設定中のアノテーションバイト列を取得する
pub fn get_annot(opts: &AuEncodeOptions) -> &[u8] {
    opts.annotation_bytes()
}
```

## quota

[仕様を見る](../../../docs/codec_aiff_au/types/AuEncodeOptions.md#quota)

```rust
use dotrs_audio::codec::{AuEncodeOptions, CodecQuota};

// 適用中のクォータを取得する
pub const fn get_quota(opts: &AuEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
