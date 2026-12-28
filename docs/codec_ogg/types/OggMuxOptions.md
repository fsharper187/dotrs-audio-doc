[仕様トップ](../../index.md) > [codec_ogg](../index.md) > OggMuxOptions ｜ [この型のコード例一覧へ](../../../examples/codec_ogg/types/OggMuxOptions.md)

# OggMuxOptions

[OggMuxer](../OggMuxer.md) の決定論的出力設定を保持するビルダー型です。

- 所属クレート / モジュール：`dotrs_audio_codec::ogg::muxer::OggMuxOptions`（ルート `dotrs_audio_codec::*` および `dotrs_audio::codec::*` で再エクスポート）
- Feature 条件：`#[cfg(feature = "ogg")]`
- ライセンス：`MITNC-1.0 OR Commercial`

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OggMuxOptions { /* 全 3 フィールド非公開 */ }
```

- 実装トレイト：`Default`（`Self::new()` を返却）、`Clone`、`Copy`、`Debug`、`Eq`、`PartialEq`

## メソッド詳細（全 7 件・すべて `const fn`）

### new

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#new)

```rust
pub const fn new() -> Self
```

既定オプション（`stream_serial = 1`、`max_page_payload_bytes = 4_096`、`quota = CodecQuota::new()`）を構築します。

### with_stream_serial

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#with_stream_serial)

```rust
pub const fn with_stream_serial(mut self, serial: u32) -> Self
```

論理ビットストリームシリアル番号を設定します。

### with_max_page_payload_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#with_max_page_payload_bytes)

```rust
pub const fn with_max_page_payload_bytes(mut self, max_bytes: usize) -> Self
```

1 ページあたりの最大ペイロード長を設定します。値は `255..=65_025`（`OGG_MAX_SEGMENT_LEN..=OGG_MAX_PAGE_BODY_BYTES`）の範囲へ自動的にクランプされます。

### with_quota

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

共通コーデッククォータ（`CodecQuota`）を設定します。

### stream_serial

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#stream_serial)

```rust
pub const fn stream_serial(&self) -> u32
```

設定中の論理ストリームシリアル番号を返します。

### max_page_payload_bytes

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#max_page_payload_bytes)

```rust
pub const fn max_page_payload_bytes(&self) -> usize
```

設定中の 1 ページあたり最大ペイロード長を返します。

### quota

[コード例を見る](../../../examples/codec_ogg/types/OggMuxOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

設定中の `CodecQuota` を返します。

関連：[OggMuxer](../OggMuxer.md)、[OggConstants](../OggConstants.md)、[codec ドメイン](../../codec/index.md)
