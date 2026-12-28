[サンプル集トップ](../../index.md) > [codec_qoa](../index.md) > QoaEncodeOptions ｜ [仕様リファレンスへ戻る](../../../docs/codec_qoa/types/QoaEncodeOptions.md)

# QoaEncodeOptions コード例

> [!NOTE]
> 全コード例は `#![no_std]`（`extern crate alloc;`）環境で Panic-Free・直接添字ゼロ・範囲スライスゼロを遵守します。

## new

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#new)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// 既定設定（静的ファイルモード・既定クォータ）を構築する
pub const DEFAULT_QOA_OPTS: QoaEncodeOptions = QoaEncodeOptions::new(48_000, 2);
```

## with_sample_rate

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#with_sample_rate)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// サンプルレートを 44.1kHz に変更する
pub const OPTS_44K: QoaEncodeOptions = QoaEncodeOptions::new(48_000, 2).with_sample_rate(44_100);
```

## with_channels

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#with_channels)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// チャンネル数をモノラルに変更する
pub const MONO_QOA_OPTS: QoaEncodeOptions = QoaEncodeOptions::new(48_000, 2).with_channels(1);
```

## with_streaming

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#with_streaming)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// ストリーミングヘッダモード（samples = 0・シークバック不要）を有効化する
pub const STREAMING_QOA_OPTS: QoaEncodeOptions =
    QoaEncodeOptions::new(48_000, 2).with_streaming(true);
```

## with_quota

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#with_quota)

```rust
use dotrs_audio::codec::{CodecQuota, QoaEncodeOptions};

// カスタムクォータを設定する
pub const fn with_custom_quota(quota: CodecQuota) -> QoaEncodeOptions {
    QoaEncodeOptions::new(48_000, 2).with_quota(quota)
}
```

## sample_rate

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#sample_rate)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// 設定中のサンプルレートを取得する
pub const fn get_rate(opts: &QoaEncodeOptions) -> u32 {
    opts.sample_rate()
}
```

## channels

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#channels)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// 設定中のチャンネル数を取得する
pub const fn get_channels(opts: &QoaEncodeOptions) -> u16 {
    opts.channels()
}
```

## is_streaming

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#is_streaming)

```rust
use dotrs_audio::codec::QoaEncodeOptions;

// ストリーミングヘッダモード有効判定を取得する
pub const fn get_streaming(opts: &QoaEncodeOptions) -> bool {
    opts.is_streaming()
}
```

## quota

[仕様を見る](../../../docs/codec_qoa/types/QoaEncodeOptions.md#quota)

```rust
use dotrs_audio::codec::{CodecQuota, QoaEncodeOptions};

// 適用中のクォータを取得する
pub const fn get_quota(opts: &QoaEncodeOptions) -> CodecQuota {
    opts.quota()
}
```
