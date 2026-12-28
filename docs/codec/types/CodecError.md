[仕様トップ](../../index.md) > [codec](../index.md) > CodecError ｜ [この型のコード例一覧へ](../../../examples/codec/types/CodecError.md)

# CodecError

コーデック処理のエラー型 `CodecError`、全 21 バリアントのエラー種別 `CodecErrorKind`、結果型エイリアス `CodecResult<T>`、およびコア側の `AudioError` への変換関数 `map_codec_error` をまとめます。

* **ファサード公開パス：** `dotrs_audio::codec::{CodecError, CodecErrorKind, CodecResult, map_codec_error}`（`map_codec_error` は `dotrs-audio` 固有ブリッジ）
* **基盤クレート公開パス：** `dotrs_audio_codec::{CodecError, CodecErrorKind, CodecResult}`（常時公開）
* **必要な Cargo Feature：** `dotrs-audio` は `codec`
* **関連参照：** `AudioError` / `AudioErrorKind` / `IntoAudioError`（[core ドメイン](../../core/index.md)）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct CodecError { /* 内部フィールド非公開 */ }

pub type CodecResult<T> = Result<T, CodecError>;
```

* `CodecError` は `core::fmt::Display`（`message` 出力）および `dotrs_audio::IntoAudioError`（`map_codec_error` 委譲）を実装しています。
* `CodecErrorKind` は `#[derive(Clone, Copy, Debug, Eq, PartialEq)]` および `core::fmt::Display`（`default_message()` 出力）を実装しています。

---

## `CodecErrorKind` 全 21 バリアントと変換表

| # | バリアント | `default_message()` | `map_codec_error` 先 `AudioErrorKind` |
| ---: | :--- | :--- | :--- |
| 1 | `AlreadyFinalized` | `"エンコーダはすでに確定済みです"` | `InvalidParameter` |
| 2 | `ArithmeticOverflow` | `"コーデックのサイズ計算で桁あふれが発生しました"` | `ArithmeticOverflow` |
| 3 | `ChecksumMismatch` | `"オーディオストリームのチェックサムまたは整合性ハッシュが一致しません"` | `UnsupportedFormat` |
| 4 | `ContainerSizeOverflow` | `"コンテナ形式が表現できるサイズ上限を超過しました"` | `ArithmeticOverflow` |
| 5 | `CorruptData` | `"オーディオストリームのデータ部が破損しています"` | `UnsupportedFormat` |
| 6 | `CorruptHeader` | `"オーディオコンテナのヘッダが破損しています"` | `UnsupportedFormat` |
| 7 | `InvalidBitsPerSample` | `"ビット深度の指定が不正です"` | `InvalidParameter` |
| 8 | `InvalidBlockAlign` | `"ブロック境界サイズ（block_align）が不正です"` | `InvalidParameter` |
| 9 | `InvalidChannelCount` | `"チャンネル数が不正です"` | `InvalidChannelCount` |
| 10 | `InvalidDataLength` | `"サンプルデータ長がチャンネル数の倍数ではありません"` | `InvalidDataLength` |
| 11 | `InvalidMagic` | `"コンテナのマジックバイトが認識できません"` | `UnsupportedFormat` |
| 12 | `InvalidParameter` | `"コーデックパラメータが不正です"` | `InvalidParameter` |
| 13 | `InvalidSampleRate` | `"サンプルレートが不正です"` | `InvalidSampleRate` |
| 14 | `IoError` | `"コーデック入出力処理に失敗しました"` | `IoError` |
| 15 | `NotFinalized` | `"エンコーダはまだ確定されていません"` | `InvalidParameter` |
| 16 | `QuotaExceeded` | `"コーデックのリソース上限クォータを超過しました"` | `QuotaExceeded` |
| 17 | `SeekOutOfRange` | `"シーク位置がストリーム範囲外です"` | `InvalidParameter` |
| 18 | `SeekUnsupported` | `"このストリームはシークに対応していません"` | `InvalidParameter` |
| 19 | `UnexpectedEof` | `"必要なデータを読み取る前に終端へ到達しました"` | `IoError` |
| 20 | `UnsupportedContainer` | `"このコンテナ形式のデコード・エンコードは未対応です"` | `UnsupportedFormat` |
| 21 | `UnsupportedEncoding` | `"このサンプル符号化形式は未対応です"` | `UnsupportedFormat` |

---

## API リファレンス

### codecerror_new

```rust
impl CodecError {
    pub const fn new(kind: CodecErrorKind, message: &'static str) -> Self
}
```

種別と詳細メッセージからエラー値を構築します。

### codecerror_from_kind

```rust
impl CodecError {
    pub const fn from_kind(kind: CodecErrorKind) -> Self
}
```

種別の既定メッセージ（`default_message()`）でエラー値を構築します。

### codecerror_kind

```rust
impl CodecError {
    pub const fn kind(&self) -> CodecErrorKind
}
```

保持している `CodecErrorKind` を返します。

### codecerror_message

```rust
impl CodecError {
    pub const fn message(&self) -> &'static str
}
```

保持している日本語エラーメッセージを返します。

### codecerrorkind_default_message

```rust
impl CodecErrorKind {
    pub const fn default_message(self) -> &'static str
}
```

各バリアントに対応する既定の日本語メッセージを返します。

### map_codec_error

[コード例を見る](../../../examples/codec/types/CodecError.md#map_codec_error)

```rust
pub const fn map_codec_error(err: CodecError) -> AudioError
```

`CodecError` を日本語メッセージ `err.message()` を保持したまま `AudioError::new(kind, err.message())` へ変換して返します。
