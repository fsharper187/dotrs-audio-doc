[仕様トップ](../../index.md) > [synth](../index.md) > SynthError ｜ [この型のコード例一覧へ](../../../examples/synth/types/SynthError.md)

# SynthError

シンセサイザ処理のエラー種別 `SynthErrorKind`、エラー値 `SynthError`、および [`AudioError`](../../core/types/AudioError.md) への変換関数 `map_synth_error` を収録します。

* **収録シンボル：** `SynthError`, `SynthErrorKind`, `map_synth_error`
* **再公開パス：**
  * `SynthError` / `SynthErrorKind`：`dotrs_audio::<Sym>` / `dotrs_audio::synth::<Sym>` / `dotrs_audio_synth::<Sym>`
  * `map_synth_error`：`dotrs_audio::map_synth_error` / `dotrs_audio::synth::map_synth_error` / `dotrs_audio::synth_bridge::map_synth_error`
* **Feature 条件：** 常時有効（`default-features = false` でも利用可能）

> [!NOTE]
> `SynthError` から `AudioError` への変換トレイト `IntoAudioError` は [`core` ドメイン](../../core/types/IntoAudioError.md)、`MmlParseError` および `map_mml_error` は [`sequencer` ドメイン](../../sequencer/types/MmlParseError.md) に所属します。

## SynthErrorKind

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum SynthErrorKind {
    BufferAlignment,
    DataTooLarge,
    InvalidChannelCount,
    InvalidFrequency,
    InvalidNote,
    InvalidParameter,
    InvalidSampleRate,
    MmlSyntaxError,
    SequencerLimitExceeded,
}
```

* **トレイト実装：** `core::fmt::Display`

### バリアント一覧

| バリアント | 既定メッセージ（`default_message`） | `map_synth_error` 変換先 `AudioErrorKind` |
| :--- | :--- | :--- |
| `BufferAlignment` | `"出力バッファ長がチャンネル数の倍数ではありません"` | `InvalidDataLength` |
| `DataTooLarge` | `"サンプルデータが許可上限サイズを超過しました"` | `QuotaExceeded` |
| `InvalidChannelCount` | `"チャンネル数は 1 または 2 のみ指定できます"` | `InvalidChannelCount` |
| `InvalidFrequency` | `"周波数の指定値が不正です"` | `InvalidFrequency` |
| `InvalidNote` | `"音階ノート指定が有効範囲外です"` | `InvalidNote` |
| `InvalidParameter` | `"パラメータの指定値が不正です"` | `InvalidParameter` |
| `InvalidSampleRate` | `"サンプルレートは 8,000〜384,000 Hz の範囲で指定してください"` | `InvalidSampleRate` |
| `MmlSyntaxError` | `"MML 構文解析エラーが発生しました"` | `MmlSyntaxError` |
| `SequencerLimitExceeded` | `"シーケンサの上限設定を超過しました"` | `SequencerLimitExceeded` |

### synth_error_kind_default_message

```rust
pub const fn default_message(self) -> &'static str
```

エラー種別に対応する既定の日本語メッセージを返します。

## SynthError

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct SynthError { /* 内部フィールド非公開 */ }
```

* **トレイト実装：** `core::fmt::Display`

### syntherror_new

```rust
pub const fn new(kind: SynthErrorKind, message: &'static str) -> Self
```

種別と詳細メッセージからエラー値を構築します。

### syntherror_from_kind

```rust
pub const fn from_kind(kind: SynthErrorKind) -> Self
```

種別に対応する既定メッセージを用いてエラー値を構築します。

### syntherror_kind

```rust
pub const fn kind(&self) -> SynthErrorKind
```

エラー種別を返します。

### syntherror_message

```rust
pub const fn message(&self) -> &'static str
```

エラーメッセージを返します。

## 自由関数

### map_synth_error

```rust
pub const fn map_synth_error(err: SynthError) -> AudioError
```

元の日本語メッセージを保持したまま `SynthError` を [`AudioError`](../../core/types/AudioError.md) へ変換します。

## 関連項目

* [`AudioError`](../../core/types/AudioError.md) / [`IntoAudioError`](../../core/types/IntoAudioError.md) / [`MmlParseError`](../../sequencer/types/MmlParseError.md)
