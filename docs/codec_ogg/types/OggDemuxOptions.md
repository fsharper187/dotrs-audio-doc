[仕様トップ](../../index.md) > [codec_ogg](../index.md) > OggDemuxOptions ｜ [この型のコード例一覧へ](../../../examples/codec_ogg/types/OggDemuxOptions.md)

# OggDemuxOptions

[OggDemuxer](../OggDemuxer.md) の検証厳格度・連鎖ストリーム対応・破損再同期・リソース上限を設定する不変ビルダー型です。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::demuxer::OggDemuxOptions`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OggDemuxOptions { /* 全 9 フィールド非公開 */ }
```

- 実装トレイト：`Default`（`Self::new()` を返却）、`Clone`、`Copy`、`Debug`、`Eq`、`PartialEq`

## 既定値と実効上限

| 項目 | 既定値 | 実効上限ルール |
| :--- | :--- | :--- |
| `target_serial` | `None` | `None` は主ストリーム自動選択 |
| `strict_sequence` | `true` | `false` で連番飛びを許容し継続パケットを破棄 |
| `strict_flags` | `true` | `false` で予約ヘッダフラグビットを許容 |
| `allow_chained_streams` | `false` | `true` で `EOS` 後の連鎖ストリームを継続読取 |
| `resync_corrupt_pages` | `false` | `true` で破損／偽 `"OggS"` を CRC 検証で再同期 |
| `max_packet_bytes` | `16 * 1024 * 1024`（16 MiB） | `max_packet_bytes.min(quota.max_decode_alloc_bytes())` |
| `max_resync_bytes` | `1_048_576`（1 MiB） | そのまま適用 |
| `max_skipped_pages` | `4_096` | `max_skipped_pages.min(quota.max_chunks())` |
| `quota` | `CodecQuota::new()` | 共通コーデッククォータ |

## メソッド詳細（全 19 件・すべて `const fn`）

### new

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#new)

```rust
pub const fn new() -> Self
```

既定オプション（厳格連番検証・厳格フラグ検証・連鎖無効・再同期無効・上限 16 MiB）を構築します。

### with_target_serial

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_target_serial)

```rust
pub const fn with_target_serial(mut self, serial: Option<u32>) -> Self
```

抽出対象の論理シリアル番号を指定します（`None` は自動選択）。

### with_strict_sequence

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_strict_sequence)

```rust
pub const fn with_strict_sequence(mut self, strict: bool) -> Self
```

ページ連番検証の厳格モードを設定します。

### with_strict_flags

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_strict_flags)

```rust
pub const fn with_strict_flags(mut self, strict: bool) -> Self
```

未定義予約ヘッダフラグの厳格拒否を設定します。

### with_allow_chained_streams

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_allow_chained_streams)

```rust
pub const fn with_allow_chained_streams(mut self, allow: bool) -> Self
```

`EOS` 後の連鎖論理ストリーム（Chained Ogg）継続読み取りを設定します。

### with_resync_corrupt_pages

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_resync_corrupt_pages)

```rust
pub const fn with_resync_corrupt_pages(mut self, resync: bool) -> Self
```

破損領域／偽 `"OggS"` を CRC 検証で読み飛ばす再同期モードを設定します。

### with_max_packet_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_max_packet_bytes)

```rust
pub const fn with_max_packet_bytes(mut self, max_bytes: usize) -> Self
```

1 パケットあたりの最大累積バイト数を設定します（クォータ上限以下で適用）。

### with_max_resync_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_max_resync_bytes)

```rust
pub const fn with_max_resync_bytes(mut self, max_bytes: usize) -> Self
```

再同期時にスキップを許可する最大バイト数を設定します。

### with_max_skipped_pages

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_max_skipped_pages)

```rust
pub const fn with_max_skipped_pages(mut self, max_pages: usize) -> Self
```

非対象シリアルページをスキップできる最大件数を設定します。

### with_quota

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

共通コーデッククォータ（`CodecQuota`）を設定します。

### target_serial

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#target_serial)

```rust
pub const fn target_serial(&self) -> Option<u32>
```

設定中のターゲットシリアル番号を返します。

### strict_sequence

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#strict_sequence)

```rust
pub const fn strict_sequence(&self) -> bool
```

連番検証の厳格モード設定を返します。

### strict_flags

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#strict_flags)

```rust
pub const fn strict_flags(&self) -> bool
```

予約フラグ厳格拒否設定を返します。

### allow_chained_streams

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#allow_chained_streams)

```rust
pub const fn allow_chained_streams(&self) -> bool
```

連鎖ストリーム継続読み取り設定を返します。

### resync_corrupt_pages

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#resync_corrupt_pages)

```rust
pub const fn resync_corrupt_pages(&self) -> bool
```

破損ページ再同期モード設定を返します。

### max_packet_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#max_packet_bytes)

```rust
pub const fn max_packet_bytes(&self) -> usize
```

1 パケット最大累積バイト数設定を返します。

### max_resync_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#max_resync_bytes)

```rust
pub const fn max_resync_bytes(&self) -> usize
```

再同期時スキップ上限バイト数設定を返します。

### max_skipped_pages

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#max_skipped_pages)

```rust
pub const fn max_skipped_pages(&self) -> usize
```

非対象ページスキップ上限件数設定を返します。

### quota

[コード例を見る](../../../examples/codec_ogg/types/OggDemuxOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

設定中の `CodecQuota` を返します。

関連：[OggDemuxer](../OggDemuxer.md)、[codec ドメイン](../../codec/index.md)
