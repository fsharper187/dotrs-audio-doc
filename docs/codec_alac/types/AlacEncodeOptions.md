[仕様トップ](../../index.md) > [codec_alac](../index.md) > AlacEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/AlacEncodeOptions.md)

# `AlacEncodeOptions`

ALAC パケット・CAF・M4A エンコード時に共通で用いるエンコード詳細オプション構造体です。全フィールドは非公開で、`const fn` ビルダーメソッドで構築できます。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 定義 / シグネチャ

- **定義元**: `crates/dotrs-audio-codec/src/alac/types.rs`
- **導出トレイト**: `#[derive(Clone, Copy, Debug, Eq, PartialEq)]`
- **トレイト実装**: `Default`（`AlacEncodeOptions::new()` を返します）

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct AlacEncodeOptions { /* 内部フィールド非公開 */ }
```

内部に保持する項目: `frame_length`、`fast_mode`、`channel_order`、`include_channel_layout`、`verify`、`quota`。

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定オプションを構築（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#new) |
| `with_frame_length` | `Self` | 基準フレーム長を設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_frame_length) |
| `with_fast_mode` | `Self` | 高速モードを設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_fast_mode) |
| `with_channel_order` | `Self` | チャンネル順序マッピングを設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_channel_order) |
| `with_include_channel_layout` | `Self` | `chan` レイアウト情報付与を設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_include_channel_layout) |
| `with_verify` | `Self` | 復号自己検証フラグを設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_verify) |
| `with_quota` | `Self` | クォータ上限を設定（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_quota) |
| `frame_length` | `u32` | 基準フレーム長を取得（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#frame_length) |
| `fast_mode` | `bool` | 高速モードの有効状態を取得（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#fast_mode) |
| `channel_order` | `AlacChannelOrder` | チャンネル順序方式を取得（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#channel_order) |
| `include_channel_layout` | `bool` | `chan` チャンク付与設定を取得（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#include_channel_layout) |
| `verify` | `bool` | 自己検証フラグを取得（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#verify) |
| `quota` | `CodecQuota` | 適用中の `CodecQuota` を取得（`const fn`） | [例](../../../examples/codec_alac/types/AlacEncodeOptions.md#quota) |

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`frame_length = 4096`、`fast_mode = false`、`channel_order = AlacChannelOrder::WaveOrder`、`include_channel_layout = true`、`verify = false`、`quota = CodecQuota::new()`）で構築します。

### with_frame_length

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_frame_length)

```rust
pub const fn with_frame_length(mut self, frame_length: u32) -> Self
```

1 パケットあたりの基準フレーム長（`1..=65536`、標準 `4096`）を設定します。

### with_fast_mode

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_fast_mode)

```rust
pub const fn with_fast_mode(mut self, fast_mode: bool) -> Self
```

高速モード（4 次固定初期予測 LMS のみを使用し、他の予測候補との比較を省略する）の有効・無効を設定します。

### with_channel_order

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_channel_order)

```rust
pub const fn with_channel_order(mut self, channel_order: AlacChannelOrder) -> Self
```

マルチチャンネル順序マッピング方式（[`AlacChannelOrder`](./AlacChannelTypes.md)）を設定します。

### with_include_channel_layout

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_include_channel_layout)

```rust
pub const fn with_include_channel_layout(mut self, include: bool) -> Self
```

`chan` レイアウト情報チャンクを付与するかどうかを設定します。

### with_verify

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_verify)

```rust
pub const fn with_verify(mut self, verify: bool) -> Self
```

エンコード直後の復号自己検証フラグを設定します（プロパティ保持）。

### with_quota

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

適用する `CodecQuota` 上限を設定します。

### frame_length

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#frame_length)

```rust
pub const fn frame_length(&self) -> u32
```

設定中の基準フレーム長を返します。

### fast_mode

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#fast_mode)

```rust
pub const fn fast_mode(&self) -> bool
```

高速モードが有効な場合に `true` を返します。

### channel_order

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#channel_order)

```rust
pub const fn channel_order(&self) -> AlacChannelOrder
```

設定中のチャンネル順序マッピング方式を返します。

### include_channel_layout

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#include_channel_layout)

```rust
pub const fn include_channel_layout(&self) -> bool
```

`chan` レイアウト情報付与が有効な場合に `true` を返します。

### verify

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#verify)

```rust
pub const fn verify(&self) -> bool
```

自己検証フラグが有効な場合に `true` を返します。

### quota

[コード例を見る](../../../examples/codec_alac/types/AlacEncodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の `CodecQuota` 値（コピー）を返します。

## 関連リンク

- [AlacPacketEncoder](../AlacPacketEncoder.md)
- [AlacChannelTypes](./AlacChannelTypes.md)
- [CafEncodeOptions](./CafEncodeOptions.md)
- [M4aEncodeOptions](./M4aEncodeOptions.md)
- [codec ドメイン](../../codec/index.md)
