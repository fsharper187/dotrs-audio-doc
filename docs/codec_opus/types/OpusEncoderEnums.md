[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusEncoderEnums ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusEncoderEnums.md)

# OpusEncoderEnums

Opus エンコーダの設定に使用する 3 つの純粋列挙型（`OpusApplication`, `OpusModePolicy`, `OpusBitrateMode`）のリファレンスです。固有メソッドはなく、`OpusEncodeOptions`（[OpusEncodeOptions](./OpusEncodeOptions.md)）と組み合わせて使用します。

- **クレート／モジュール：** `dotrs_audio_codec::opus::enc_types`
- **必要な Cargo Feature：** `opus`

## 一覧

| 型名 | derive | バリアント（全件） | 既定値 | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| `OpusApplication` | `Clone, Copy, Debug, Default, Eq, PartialEq` | `Voip`, `Audio`, `LowDelay` | `Audio` | 用途別プロファイル |
| `OpusModePolicy` | `Clone, Copy, Debug, Default, Eq, PartialEq` | `Auto`, `ForceSilk`, `ForceHybrid`, `ForceCelt` | `Auto` | 動作モード選択ポリシー |
| `OpusBitrateMode` | `Clone, Copy, Debug, Default, Eq, PartialEq` | `Vbr`, `Cvbr`, `Cbr` | `Cvbr` | ビットレート制御方式 |

## 型定義

## 型 1：`OpusApplication`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum OpusApplication {
    Voip,
    #[default]
    Audio,
    LowDelay,
}
```

- `Voip`：音声通話向け（SILK / Hybrid 優先）。
- `Audio`：音楽・汎用オーディオ向け（既定）。
- `LowDelay`：低遅延向け（CELT-only 強制、`pre_skip` 推奨値 `120`）。

## 型 2：`OpusModePolicy`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum OpusModePolicy {
    #[default]
    Auto,
    ForceSilk,
    ForceHybrid,
    ForceCelt,
}
```

- `Auto`：用途・フレーム長・サンプルレート・ビットレート・信号特性から自動選択（既定）。
- `ForceSilk`：SILK-only を強制（2.5 / 5 ms 指定時はエラー）。
- `ForceHybrid`：Hybrid を強制（SWB / FB かつ 10 / 20 ms かつ 24 / 48 kHz のみ有効）。
- `ForceCelt`：CELT-only を強制（40 / 60 ms 指定時は非対応）。

## 型 3：`OpusBitrateMode`

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum OpusBitrateMode {
    Vbr,
    #[default]
    Cvbr,
    Cbr,
}
```

- `Vbr`：非制約可変ビットレート。
- `Cvbr`：制約付き可変ビットレート（既定）。
- `Cbr`：厳密固定ビットレート（全パケット同一バイト長）。

使用例は [コード例（basic_usage）](../../../examples/codec_opus/types/OpusEncoderEnums.md#basic_usage) を参照してください。
