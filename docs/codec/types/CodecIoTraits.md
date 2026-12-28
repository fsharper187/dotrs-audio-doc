[仕様トップ](../../index.md) > [codec](../index.md) > CodecIoTraits ｜ [この型のコード例一覧へ](../../../examples/codec/types/CodecIoTraits.md)

# CodecIoTraits

`#![no_std]` 環境でコーデック入出力を抽象化する 5 つのトレイト（`CodecRead`, `CodecSeek`, `CodecReadSeek`, `CodecWrite`, `CodecWriteSeek`）です。具象実装は [CodecIoStreams](../CodecIoStreams.md) を参照してください。

* **ファサード公開パス：** `dotrs_audio::codec::{CodecRead, CodecSeek, CodecReadSeek, CodecWrite, CodecWriteSeek}`
* **基盤クレート公開パス：** `dotrs_audio_codec::{CodecRead, CodecSeek, CodecReadSeek, CodecWrite, CodecWriteSeek}`
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`dotrs-audio-codec` は常時公開）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## スーパートレイトとブランケット実装

* `pub trait CodecReadSeek: CodecRead + CodecSeek {}`
  * `impl<T: CodecRead + CodecSeek + ?Sized> CodecReadSeek for T {}`
* `pub trait CodecWriteSeek: CodecWrite + CodecSeek {}`
  * `impl<T: CodecWrite + CodecSeek + ?Sized> CodecWriteSeek for T {}`
* `CodecRead`, `CodecSeek`, `CodecWrite` はそれぞれ `&mut T` および `Box<T>`（`T: Trait + ?Sized`）に対してブランケット実装されています。

---

## メソッド詳細

### read_up_to

```rust
pub trait CodecRead {
    fn read_up_to(&mut self, out: &mut [u8]) -> CodecResult<usize>;
}
```

最大 `out.len()` バイトを読み取り、実際に読み取ったバイト数を返します（EOF では `Ok(0)`）。

### read_exact_bytes

```rust
pub trait CodecRead {
    fn read_exact_bytes(&mut self, out: &mut [u8]) -> CodecResult<()>;
}
```

`out.len()` バイトを厳密に読み取ります。既定実装は途中で EOF に到達すると `CodecErrorKind::UnexpectedEof`、`read_up_to` が残りバッファ長を超える値を返した場合は `CodecErrorKind::IoError` を返します。

### position

```rust
pub trait CodecSeek {
    fn position(&mut self) -> CodecResult<u64>;
}
```

現在のバイト位置を返します。

### seek_abs

```rust
pub trait CodecSeek {
    fn seek_abs(&mut self, pos: u64) -> CodecResult<u64>;
}
```

先頭からの絶対バイト位置へ移動し、移動後の位置を返します。

### stream_len

```rust
pub trait CodecSeek {
    fn stream_len(&mut self) -> CodecResult<Option<u64>>;
}
```

ストリーム総バイト長が判明している場合に `Ok(Some(len))` を返します。

### write_all_bytes

```rust
pub trait CodecWrite {
    fn write_all_bytes(&mut self, data: &[u8]) -> CodecResult<()>;
}
```

`data` の全バイトを書き込みます。

### write_zero_bytes

```rust
pub trait CodecWrite {
    fn write_zero_bytes(&mut self, count: u64) -> CodecResult<()>;
}
```

`count` バイト分のゼロを書き込みます。既定実装は 64 バイト単位の固定ゼロ配列で書き込みます。

### flush_bytes

```rust
pub trait CodecWrite {
    fn flush_bytes(&mut self) -> CodecResult<()>;
}
```

内部バッファをフラッシュします。
