[仕様トップ](../index.md) > [codec](./index.md) > CodecIoStreams ｜ [この型のコード例一覧へ](../../examples/codec/CodecIoStreams.md)

# CodecIoStreams

[CodecIoTraits](./types/CodecIoTraits.md) を実装したメモリ・ファイル向け具象入出力ストリーム型群（`SliceReader` / `VecWriter` / `FileReader` / `FileWriter`）です。

* **ファサード公開パス：**
  * `dotrs_audio::codec::{SliceReader, VecWriter}`（`feature = "codec"`）
  * `dotrs_audio::codec::{FileReader, FileWriter}`（`feature = "codec"` + `feature = "fs"`）
* **基盤クレート公開パス：**
  * `dotrs_audio_codec::{SliceReader, VecWriter}`（常時公開）
  * `dotrs_audio_codec::{FileReader, FileWriter}`（`feature = "fs"`）
* **外部参照型：** `dotrs::System::IO::{AsPath, File}`（`dotrs-doc` の `System_IO` ドメイン参照）
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> `VecWriter::with_capacity_capped` は不正なサイズヒントによる過大予約を防ぐため、内部定数 `INITIAL_VEC_CAP_LIMIT = 65_536`（64 KiB）を初期予約上限としています。

---

## 収録型一覧

| 型 | Feature（`dotrs-audio` / `codec` クレート） | 実装トレイト | 概要 |
| :--- | :--- | :--- | :--- |
| `SliceReader<'a>` | `codec` / 常時 | `CodecRead`, `CodecSeek`（自動 `CodecReadSeek`） | バイトスライス読み取りリーダー |
| `VecWriter` | `codec` / 常時 | `CodecWrite`, `CodecSeek`（自動 `CodecWriteSeek`） | 上限バイト数付きインメモリライター |
| `FileReader` | `codec` + `fs` / `fs` | `CodecRead`, `CodecSeek`（自動 `CodecReadSeek`） | `dotrs::System::IO::File` 読み取りラッパー |
| `FileWriter` | `codec` + `fs` / `fs` | `CodecWrite`, `CodecSeek`（自動 `CodecWriteSeek`） | `dotrs::System::IO::File` 書き込みラッパー |

---

## API リファレンス

### slicereader_new

[コード例を見る](../../examples/codec/CodecIoStreams.md#slicereader_new)

```rust
impl<'a> SliceReader<'a> {
    pub const fn new(data: &'a [u8]) -> Self
}
```

位置 `0` から `data` を読み取る `SliceReader` を構築します。

### slicereader_remaining_len

[コード例を見る](../../examples/codec/CodecIoStreams.md#slicereader_remaining_len)

```rust
impl<'a> SliceReader<'a> {
    pub const fn remaining_len(&self) -> usize
}
```

現在位置から終端までの残りバイト数を返します。

### slicereader_as_slice

[コード例を見る](../../examples/codec/CodecIoStreams.md#slicereader_as_slice)

```rust
impl<'a> SliceReader<'a> {
    pub const fn as_slice(&self) -> &'a [u8]
}
```

背後の元スライス全体を返します。`seek_abs` が `data.len()` を超過した場合は `CodecErrorKind::SeekOutOfRange` を返し、`stream_len` は常に `Ok(Some(len))` を返します。

### vecwriter_new

[コード例を見る](../../examples/codec/CodecIoStreams.md#vecwriter_new)

```rust
impl VecWriter {
    pub fn new(max_bytes: usize) -> Self
}
```

出力上限バイト数 `max_bytes` を持つ空の `VecWriter` を作成します。

### vecwriter_with_capacity_capped

[コード例を見る](../../examples/codec/CodecIoStreams.md#vecwriter_with_capacity_capped)

```rust
impl VecWriter {
    pub fn with_capacity_capped(capacity_hint: usize, max_bytes: usize) -> Self
}
```

`capacity_hint.min(max_bytes).min(65_536)` で初期予約した `VecWriter` を作成します。

### vecwriter_len

[コード例を見る](../../examples/codec/CodecIoStreams.md#vecwriter_len)

```rust
impl VecWriter {
    pub const fn len(&self) -> usize
}
```

現在保持しているバッファのバイト長を返します。

### vecwriter_is_empty

[コード例を見る](../../examples/codec/CodecIoStreams.md#vecwriter_is_empty)

```rust
impl VecWriter {
    pub const fn is_empty(&self) -> bool
}
```

バッファ長が `0` のとき `true` を返します。

### vecwriter_as_slice

[コード例を見る](../../examples/codec/CodecIoStreams.md#vecwriter_as_slice)

```rust
impl VecWriter {
    pub fn as_slice(&self) -> &[u8]
}
```

現在までに書き込まれたバイト列の参照を返します。`max_bytes` 超過書き込み・シークは `QuotaExceeded`、桁あふれは `ArithmeticOverflow` を返します。`pos > buf.len()` へシークまたは書き込みした場合はゼロ埋めで拡張され、`flush_bytes` は常に `Ok(())` を返します。

### vecwriter_into_vec

[コード例を見る](../../examples/codec/CodecIoStreams.md#vecwriter_into_vec)

```rust
impl VecWriter {
    pub fn into_vec(self) -> Vec<u8>
}
```

所有権を移動して内部の `Vec<u8>` を取り出します。

### filereader_open

[コード例を見る](../../examples/codec/CodecIoStreams.md#filereader_open)

```rust
impl FileReader {
    pub fn open(path: impl AsPath) -> CodecResult<Self>
}
```

指定パスを読み取り専用で開きます（`fs` Feature 必須）。ファイル I/O 失敗は `CodecErrorKind::IoError` に写像されます。

### filereader_from_file

[コード例を見る](../../examples/codec/CodecIoStreams.md#filereader_from_file)

```rust
impl FileReader {
    pub const fn from_file(file: File) -> Self
}
```

既存の `dotrs::System::IO::File` をラップして `FileReader` を構築します（`fs` Feature 必須）。

### filewriter_create

[コード例を見る](../../examples/codec/CodecIoStreams.md#filewriter_create)

```rust
impl FileWriter {
    pub fn create(path: impl AsPath) -> CodecResult<Self>
}
```

指定パスを新規作成または上書きモードで開きます（`fs` Feature 必須）。ファイル I/O 失敗は `CodecErrorKind::IoError` に写像されます。

### filewriter_from_file

[コード例を見る](../../examples/codec/CodecIoStreams.md#filewriter_from_file)

```rust
impl FileWriter {
    pub const fn from_file(file: File) -> Self
}
```

既存の `dotrs::System::IO::File` をラップして `FileWriter` を構築します（`fs` Feature 必須）。
