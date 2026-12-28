[仕様トップ](../../index.md) > [codec_mp3](../index.md) > Mp3DecodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/Mp3DecodeOptions.md)

# Mp3DecodeOptions

MP3 デコーダおよびギャップレス付き一括復号関数の設定構造体 `Mp3DecodeOptions` と、一括復号戻り値の型エイリアス `Mp3DecodedAudio<T>` を定義します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `Mp3DecodeOptions` は `crates/dotrs-audio-codec/src/mp3/decoder_core.rs`（`decoder.rs` 経由で再公開）、`Mp3DecodedAudio` は `crates/dotrs-audio-codec/src/mp3/mod.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 型エイリアス `Mp3DecodedAudio<T>`

```rust
pub type Mp3DecodedAudio<T> = (AudioStreamInfo, Mp3GaplessInfo, Vec<T>);
```

[`AudioStreamInfo`](../../codec/types/AudioStreamInfo.md)・[`Mp3GaplessInfo`](./Mp3GaplessInfo.md)・インターリーブ PCM サンプル列 `Vec<T>` をまとめたタプル型です。

## 構造体 `Mp3DecodeOptions`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct Mp3DecodeOptions { /* 内部フィールド非公開（gapless_trim, quota） */ }
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- **トレイト実装：** `Default`（`Self::new()` に委譲）

## メソッド一覧

| アンカー | シグネチャ | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `mp3decodeoptions_new` | `pub const fn new() -> Self` | 既定設定（`gapless_trim: true`, `quota: CodecQuota::new()`）を構築 | [例](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_new) |
| `mp3decodeoptions_with_gapless_trim` | `pub const fn with_gapless_trim(mut self, gapless_trim: bool) -> Self` | ギャップレストリムの有効／無効を設定 | [例](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_with_gapless_trim) |
| `mp3decodeoptions_with_quota` | `pub const fn with_quota(mut self, quota: CodecQuota) -> Self` | リソース上限クォータを設定 | [例](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_with_quota) |
| `mp3decodeoptions_gapless_trim` | `pub const fn gapless_trim(&self) -> bool` | ギャップレストリム設定値を返す | [例](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_gapless_trim) |
| `mp3decodeoptions_quota` | `pub const fn quota(&self) -> CodecQuota` | 設定された `CodecQuota` のコピーを返す | [例](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_quota) |

## メソッド詳細

### mp3decodeoptions_new

[コード例を見る](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_new)

```rust
pub const fn new() -> Self
```

既定設定（`gapless_trim: true`、`quota: CodecQuota::new()`）を構築します。

### mp3decodeoptions_with_gapless_trim

[コード例を見る](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_with_gapless_trim)

```rust
pub const fn with_gapless_trim(mut self, gapless_trim: bool) -> Self
```

ギャップレス遅延／パディング自動トリムの有効・無効を設定して返します。

### mp3decodeoptions_with_quota

[コード例を見る](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

リソース上限クォータ（[`CodecQuota`](../../codec/CodecQuota.md)）を設定して返します。

### mp3decodeoptions_gapless_trim

[コード例を見る](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_gapless_trim)

```rust
pub const fn gapless_trim(&self) -> bool
```

現在のギャップレストリム設定を返します。

### mp3decodeoptions_quota

[コード例を見る](../../../examples/codec_mp3/types/Mp3DecodeOptions.md#mp3decodeoptions_quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

設定されている [`CodecQuota`](../../codec/CodecQuota.md) のコピーを返します。

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/Mp3DecodeOptions.md)
- [Mp3Decoder](../Mp3Decoder.md)
- [Mp3DecodeHelpers](../Mp3DecodeHelpers.md)
- [Mp3GaplessInfo](./Mp3GaplessInfo.md)
- [CodecQuota](../../codec/CodecQuota.md)
