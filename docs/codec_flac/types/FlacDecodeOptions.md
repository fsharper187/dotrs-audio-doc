[仕様トップ](../../index.md) > [codec_flac](../index.md) > FlacDecodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_flac/types/FlacDecodeOptions.md)

# FlacDecodeOptions

[FlacDecoder](../FlacDecoder.md) および [decode_flac_i32_with_options](../FlacDecodeHelpers.md#decode_flac_i32_with_options) で使用するデコード動作設定型です。

* **所属クレート / モジュール：** `dotrs_audio_codec::FlacDecodeOptions`（定義：`dotrs_audio_codec::flac::decoder::FlacDecodeOptions`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・実装トレイト

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct FlacDecodeOptions { /* 内部フィールド非公開 */ }
```

| トレイト | 備考 |
| :--- | :--- |
| `Default` | `FlacDecodeOptions::new()` を返します |
| `Clone`, `Copy` | 軽量値型としてコピー可能 |
| `Debug` | デバッグ整形出力 |
| `Eq`, `PartialEq` | 値比較 |

---

## メソッド一覧

| メソッド | 既定値・概要 | コード例 |
| :--- | :--- | :--- |
| `new` | `verify_md5: true`, `quota: CodecQuota::new()` で構築（`const fn`） | [例](../../../examples/codec_flac/types/FlacDecodeOptions.md#new) |
| `with_verify_md5` | 終端 MD5 検証の有効／無効を設定（`const fn`） | [例](../../../examples/codec_flac/types/FlacDecodeOptions.md#with_verify_md5) |
| `with_quota` | コーデッククォータ上限を設定（`const fn`） | [例](../../../examples/codec_flac/types/FlacDecodeOptions.md#with_quota) |
| `verify_md5` | MD5 検証フラグを取得（`const fn`） | [例](../../../examples/codec_flac/types/FlacDecodeOptions.md#verify_md5) |
| `quota` | 適用中のクォータを取得（`const fn`） | [例](../../../examples/codec_flac/types/FlacDecodeOptions.md#quota) |

---

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_flac/types/FlacDecodeOptions.md#new)

```rust
pub const fn new() -> Self
```

既定オプション（MD5 検証有効・既定 `CodecQuota::new()`）を構築します。

### with_verify_md5

[コード例を見る](../../../examples/codec_flac/types/FlacDecodeOptions.md#with_verify_md5)

```rust
pub const fn with_verify_md5(mut self, verify_md5: bool) -> Self
```

ストリーム終端での `STREAMINFO.md5_signature` 整合性検証の有効／無効を切り替えます。

### with_quota

[コード例を見る](../../../examples/codec_flac/types/FlacDecodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

デコード時に適用する `CodecQuota` 上限（最大フレーム数・最大確保バイト数・最大サンプルレート・最大チャンネル数等）を設定します。

### verify_md5

[コード例を見る](../../../examples/codec_flac/types/FlacDecodeOptions.md#verify_md5)

```rust
pub const fn verify_md5(&self) -> bool
```

現在の MD5 検証フラグを返します。

### quota

[コード例を見る](../../../examples/codec_flac/types/FlacDecodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

適用中の `CodecQuota` のコピーを返します。
