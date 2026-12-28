[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusDecodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusDecodeOptions.md)

# OpusDecodeOptions

`OpusDecoder` の動作オプション型 `OpusDecodeOptions` と、一括デコード関数の戻り値型エイリアス `OpusDecodedAudio<T>` のリファレンスです。

- **クレート／モジュール：** `dotrs_audio_codec::OpusDecodeOptions`, `dotrs_audio_codec::OpusDecodedAudio`
- **必要な Cargo Feature：** `opus`

## 型 1：`OpusDecodeOptions`

定義元は `opus::ogg_decoder_core`（`opus::ogg_decoder` 経由で再エクスポート）です。内部フィールドは非公開で、`Default`（`Self::new()`）を実装します。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OpusDecodeOptions { /* 内部フィールド非公開 */ }
```

### new

[コード例を見る](../../../examples/codec_opus/types/OpusDecodeOptions.md#new)

```rust
pub const fn new() -> Self
```

既定 `CodecQuota::new()` および厳格 Ogg 検証（`resync_corrupt_pages = false`）でオプションを構築します。

### with_quota

[コード例を見る](../../../examples/codec_opus/types/OpusDecodeOptions.md#with_quota)

```rust
pub const fn with_quota(mut self, quota: CodecQuota) -> Self
```

適用する `CodecQuota` を設定した新しい `OpusDecodeOptions` を返します。

### with_resync_corrupt_pages

[コード例を見る](../../../examples/codec_opus/types/OpusDecodeOptions.md#with_resync_corrupt_pages)

```rust
pub const fn with_resync_corrupt_pages(mut self, resync: bool) -> Self
```

破損 Ogg ページ検出時の CRC 再同期スキップを有効・無効にします。

### quota

[コード例を見る](../../../examples/codec_opus/types/OpusDecodeOptions.md#quota)

```rust
pub const fn quota(&self) -> CodecQuota
```

現在設定されている `CodecQuota` を返します。

### resync_corrupt_pages

[コード例を見る](../../../examples/codec_opus/types/OpusDecodeOptions.md#resync_corrupt_pages)

```rust
pub const fn resync_corrupt_pages(&self) -> bool
```

破損 Ogg ページの再同期スキップが有効かどうかを返します。

---

## 型 2：`OpusDecodedAudio<T>`

定義元は `opus::mod.rs` です。ループ情報付き一括デコード関数（`decode_opus_bytes_f32_with_loop` 等）の戻り値タプル型エイリアスです。固有メソッドはありません。

```rust
pub type OpusDecodedAudio<T> = (AudioStreamInfo, Option<OpusLoopInfo>, Vec<T>);
```

- 第 1 要素：`AudioStreamInfo`（出力ストリーム情報、48 kHz）
- 第 2 要素：`Option<OpusLoopInfo>`（`OpusTags` から抽出されたループ情報）
- 第 3 要素：`Vec<T>`（インターリーブ PCM 波形）

使用例は [コード例（basic_usage）](../../../examples/codec_opus/types/OpusDecodeOptions.md#basic_usage) を参照してください。
