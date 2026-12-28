[仕様トップ](../../index.md) > [core](../index.md) > IntoAudioError ｜ [この型のコード例一覧へ](../../../examples/core/types/IntoAudioError.md)

# IntoAudioError

各種サブクレートのエラー値を [`AudioError`](./AudioError.md) へ統一変換する拡張トレイトです。孤児ルール回避のため、定義元は上位クレート `dotrs-audio::synth_bridge` に配置されています。

- **定義元：** `dotrs-audio::synth_bridge::IntoAudioError`
- **再エクスポート：** `dotrs_audio::IntoAudioError`
- **Feature 条件：** 常時有効（`no_std`・ヒープ確保不要）

---

## トレイト定義

```rust
pub trait IntoAudioError {
    fn into_audio_error(self) -> AudioError;
}
```

---

## 実装型一覧（全 3 型）

| 実装型 | 変換動作 |
| :--- | :--- |
| `AudioError` | 自身をそのまま返します（恒等変換）。 |
| `SynthError` | `dotrs_audio::synth_bridge::map_synth_error(self)` を用い、元の `err.message()` を保持しつつ対応する `AudioErrorKind` へ変換します。 |
| `MmlParseError` | `dotrs_audio::synth_bridge::map_mml_error(self)` を用い、`err.is_limit_exceeded()` が真なら `AudioErrorKind::SequencerLimitExceeded`、偽なら `AudioErrorKind::MmlSyntaxError` を設定し、`err.kind().default_message()` を保持して変換します。 |

## `SynthErrorKind` → `AudioErrorKind` 対応表

| `SynthErrorKind` | 変換後 `AudioErrorKind` |
| :--- | :--- |
| `BufferAlignment` | `InvalidDataLength` |
| `DataTooLarge` | `QuotaExceeded` |
| `InvalidChannelCount` | `InvalidChannelCount` |
| `InvalidFrequency` | `InvalidFrequency` |
| `InvalidNote` | `InvalidNote` |
| `InvalidParameter` | `InvalidParameter` |
| `InvalidSampleRate` | `InvalidSampleRate` |
| `MmlSyntaxError` | `MmlSyntaxError` |
| `SequencerLimitExceeded` | `SequencerLimitExceeded` |

---

## 必須メソッド詳細

### into_audio_error

[コード例を見る](../../../examples/core/types/IntoAudioError.md#into_audio_error)

```rust
fn into_audio_error(self) -> AudioError
```

実装型のエラー値を消費し、対応する [`AudioError`](./AudioError.md) へ変換して返します。

---

## 関連項目

- [AudioError](./AudioError.md)
- [SynthError](../../synth/types/SynthError.md)
- [MmlParseError](../../sequencer/types/MmlParseError.md)
