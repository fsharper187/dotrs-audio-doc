[仕様トップ](../../index.md) > [core](../index.md) > AudioError ｜ [この型のコード例一覧へ](../../../examples/core/types/AudioError.md)

# AudioError

`dotrs-audio` のコア層・出力層・録音層・ミキサー層・シーケンサ連携層で共通利用されるエラー種別 `AudioErrorKind` とエラー値 `AudioError` です。ヒープ確保不要の `Copy` 値型であり、静的日本語メッセージを保持します。

- **定義元：** `dotrs-audio-core::error::{AudioError, AudioErrorKind}`
- **再エクスポート：** `dotrs_audio::{AudioError, AudioErrorKind}`
- **Feature 条件：** 常時有効（`no_std`・ヒープ確保不要）

---

## 列挙体 `AudioErrorKind`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum AudioErrorKind {
    ArithmeticOverflow,
    BackendUnavailable,
    BufferFull,
    DeviceInUse,
    DeviceNotFound,
    DeviceUnavailable,
    ExclusiveModeUnavailable,
    InvalidBufferFrames,
    InvalidChannelCount,
    InvalidDataLength,
    InvalidFrequency,
    InvalidNote,
    InvalidParameter,
    InvalidSampleRate,
    IoError,
    MmlSyntaxError,
    QuotaExceeded,
    SequencerLimitExceeded,
    StreamClosed,
    StreamDisconnected,
    UnsupportedFormat,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- **トレイト実装：** `core::fmt::Display`（`self.default_message()` を出力）

## 全 21 バリアントと既定日本語メッセージ

| バリアント | 既定日本語メッセージ |
| :--- | :--- |
| `ArithmeticOverflow` | `オーディオサイズ計算で桁あふれが発生しました` |
| `BackendUnavailable` | `要求されたオーディオバックエンドは利用できません` |
| `BufferFull` | `リングバッファが満杯です` |
| `DeviceInUse` | `オーディオデバイスが他のプロセスまたは排他セッションで使用中です` |
| `DeviceNotFound` | `指定されたオーディオデバイスが見つかりません` |
| `DeviceUnavailable` | `オーディオ出力デバイスが利用できません` |
| `ExclusiveModeUnavailable` | `排他モードでのオーディオデバイス利用が許可されていません` |
| `InvalidBufferFrames` | `バッファフレーム数が不正です` |
| `InvalidChannelCount` | `チャンネル数が不正です` |
| `InvalidDataLength` | `サンプルデータ長がチャンネル数の倍数ではありません` |
| `InvalidFrequency` | `周波数が不正です` |
| `InvalidNote` | `音階ノート指定が不正です` |
| `InvalidParameter` | `パラメータ指定が不正です` |
| `InvalidSampleRate` | `サンプルレートが不正です` |
| `IoError` | `入出力処理に失敗しました` |
| `MmlSyntaxError` | `MML 構文解析エラーが発生しました` |
| `QuotaExceeded` | `設定されたリソース上限クォータを超過しました` |
| `SequencerLimitExceeded` | `シーケンサの上限設定を超過しました` |
| `StreamClosed` | `オーディオストリームは既に閉じられています` |
| `StreamDisconnected` | `オーディオストリームが切断されています` |
| `UnsupportedFormat` | `サポートされていないオーディオ形式です` |

---

## 構造体 `AudioError`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct AudioError { /* 内部フィールド非公開 */ }
```

- **内部フィールド（非公開）：** `kind: AudioErrorKind`, `message: &'static str`
- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- **トレイト実装：** `core::fmt::Display`（`self.message` を出力）

---

## 公開メソッド・関連関数詳細

### default_message

[コード例を見る](../../../examples/core/types/AudioError.md#default_message)

```rust
pub const fn default_message(self) -> &'static str
```

`AudioErrorKind` のメソッドです。上表に示す既定の静的日本語メッセージを返します。

### new

[コード例を見る](../../../examples/core/types/AudioError.md#new)

```rust
pub const fn new(kind: AudioErrorKind, message: &'static str) -> Self
```

`AudioError` の関連関数です。任意のエラー種別と静的メッセージ文字列を指定して構築します。

### from_kind

[コード例を見る](../../../examples/core/types/AudioError.md#from_kind)

```rust
pub const fn from_kind(kind: AudioErrorKind) -> Self
```

`AudioError` の関連関数です。`kind.default_message()` をメッセージとして設定し構築します。

### kind

[コード例を見る](../../../examples/core/types/AudioError.md#kind)

```rust
pub const fn kind(&self) -> AudioErrorKind
```

`AudioError` のメソッドです。保持しているエラー種別を返します。

### message

[コード例を見る](../../../examples/core/types/AudioError.md#message)

```rust
pub const fn message(&self) -> &'static str
```

`AudioError` のメソッドです。保持している静的エラーメッセージを返します。

---

## 関連項目

- [IntoAudioError](./IntoAudioError.md)
- [AudioCaptureStream](../../capture/AudioCaptureStream.md)
- [CodecError](../../codec/types/CodecError.md)（エラー体系の対比）
