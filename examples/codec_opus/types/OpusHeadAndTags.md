[サンプル集トップ](../../index.md) > [codec_opus](../index.md) > OpusHeadAndTags ｜ [仕様リファレンスへ戻る](../../../docs/codec_opus/types/OpusHeadAndTags.md)

# OpusHeadAndTags コード例

各セクションは [OpusHeadAndTags 仕様](../../../docs/codec_opus/types/OpusHeadAndTags.md) に対応します。

## opushead_parse_packet

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opushead_parse_packet)

```rust
use dotrs_audio_codec::{CodecQuota, OpusHead};

fn example_head_parse(packet: &[u8]) {
    let quota = CodecQuota::new();
    let Ok(head) = OpusHead::parse_packet(packet, &quota) else {
        return;
    };
    let _ = (head.version, head.channels, head.pre_skip);
}
```

## opushead_output_gain_linear

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opushead_output_gain_linear)

```rust
use dotrs_audio_codec::{CodecQuota, OpusHead};

fn example_head_gain_linear(packet: &[u8]) {
    let quota = CodecQuota::new();
    let Ok(head) = OpusHead::parse_packet(packet, &quota) else {
        return;
    };
    let _gain = head.output_gain_linear();
}
```

## opushead_channel_mask

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opushead_channel_mask)

```rust
use dotrs_audio_codec::{CodecQuota, OpusHead};

fn example_head_channel_mask(packet: &[u8]) {
    let quota = CodecQuota::new();
    let Ok(head) = OpusHead::parse_packet(packet, &quota) else {
        return;
    };
    let _mask = head.channel_mask();
}
```

## opushead_encode_packet

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opushead_encode_packet)

```rust
use dotrs_audio_codec::{CodecQuota, OpusHead};

fn example_head_encode() {
    let head = OpusHead {
        version: 1,
        channels: 2,
        pre_skip: 312,
        input_sample_rate: 48_000,
        output_gain_q8: 0,
        mapping_family: 0,
        stream_count: 1,
        coupled_count: 1,
        channel_mapping: vec![0, 1],
    };
    let quota = CodecQuota::new();
    let Ok(bytes) = head.encode_packet(&quota) else {
        return;
    };
    let _len = bytes.len();
}
```

## basic_usage

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md)

```rust
use alloc::string::ToString;
use dotrs_audio_codec::{CodecQuota, OpusTagEntry, OpusTags};

fn example_tag_entry_basic() {
    let entry = OpusTagEntry {
        key: "TITLE".to_string(),
        value: "Track One".to_string(),
    };
    let quota = CodecQuota::new();
    let Ok(tags) = OpusTags::create("dotrs-demo", vec![entry], &quota) else {
        return;
    };
    let _title = tags.get_first("title");
}
```

## opustags_empty

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_empty)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_empty() {
    let tags = OpusTags::empty();
    let _count = tags.entries().len();
}
```

## opustags_create

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_create)

```rust
use alloc::string::ToString;
use dotrs_audio_codec::{CodecQuota, OpusTagEntry, OpusTags};

fn example_tags_create() {
    let entries = vec![OpusTagEntry {
        key: "LOOPSTART".to_string(),
        value: "4800".to_string(),
    }];
    let quota = CodecQuota::new();
    let Ok(tags) = OpusTags::create("dotrs-demo", entries, &quota) else {
        return;
    };
    let _loop = tags.loop_info();
}
```

## opustags_encode_packet

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_encode_packet)

```rust
use dotrs_audio_codec::{CodecQuota, OpusTags};

fn example_tags_encode() {
    let tags = OpusTags::empty();
    let quota = CodecQuota::new();
    let Ok(bytes) = tags.encode_packet(&quota) else {
        return;
    };
    let _len = bytes.len();
}
```

## opustags_parse_packet

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_parse_packet)

```rust
use dotrs_audio_codec::{CodecQuota, OpusTags};

fn example_tags_parse(packet: &[u8]) {
    let quota = CodecQuota::new();
    let Ok(tags) = OpusTags::parse_packet(packet, &quota) else {
        return;
    };
    let _vendor = tags.vendor();
}
```

## opustags_vendor

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_vendor)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_vendor(tags: &OpusTags) {
    let _vendor: &str = tags.vendor();
}
```

## opustags_entries

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_entries)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_entries(tags: &OpusTags) {
    for entry in tags.entries() {
        let _ = (&entry.key, &entry.value);
    }
}
```

## opustags_get_first

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_get_first)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_get_first(tags: &OpusTags) {
    if let Some(artist) = tags.get_first("ARTIST") {
        let _ = artist;
    }
}
```

## opustags_r128_track_gain_q8

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_r128_track_gain_q8)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_r128_track(tags: &OpusTags) {
    let _track_q8 = tags.r128_track_gain_q8();
}
```

## opustags_r128_album_gain_q8

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_r128_album_gain_q8)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_r128_album(tags: &OpusTags) {
    let _album_q8 = tags.r128_album_gain_q8();
}
```

## opustags_loop_info

[仕様を見る](../../../docs/codec_opus/types/OpusHeadAndTags.md#opustags_loop_info)

```rust
use dotrs_audio_codec::OpusTags;

fn example_tags_loop_info(tags: &OpusTags) {
    let _info = tags.loop_info();
}
```
