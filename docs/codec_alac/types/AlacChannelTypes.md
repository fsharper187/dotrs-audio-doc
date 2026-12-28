[仕様トップ](../../index.md) > [codec_alac](../index.md) > AlacChannelTypes ｜ [この型のコード例一覧へ](../../../examples/codec_alac/types/AlacChannelTypes.md)

# `AlacChannelTypes`

ALAC 標準チャンネルレイアウトタグ定数群 `AlacChannelLayoutTag` と、マルチチャンネル入出力順序を指定する列挙型 `AlacChannelOrder` を収録しています。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

- **収録公開シンボル数**: **2 件**（`AlacChannelLayoutTag`, `AlacChannelOrder`）
- **定義元**: `crates/dotrs-audio-codec/src/alac/types.rs`

## 1. `AlacChannelLayoutTag`

```rust
pub struct AlacChannelLayoutTag;
```

- 導出トレイト: なし（Core Audio 公開仕様準拠の定数名前空間ユニット構造体）

### 関連定数

| 定数名 | 宣言 | 説明 |
| :--- | :--- | :--- |
| `MONO` | `pub const MONO: u32 = (100 << 16) \| 1;` | 1ch Mono |
| `STEREO` | `pub const STEREO: u32 = (101 << 16) \| 2;` | 2ch Stereo |
| `MPEG_3_0_B` | `pub const MPEG_3_0_B: u32 = (113 << 16) \| 3;` | 3ch MPEG 3.0B (C, L, R) |
| `MPEG_4_0_B` | `pub const MPEG_4_0_B: u32 = (116 << 16) \| 4;` | 4ch MPEG 4.0B (C, L, R, Cs) |
| `MPEG_5_0_D` | `pub const MPEG_5_0_D: u32 = (120 << 16) \| 5;` | 5ch MPEG 5.0D (C, L, R, Ls, Rs) |
| `MPEG_5_1_D` | `pub const MPEG_5_1_D: u32 = (124 << 16) \| 6;` | 6ch MPEG 5.1D (C, L, R, Ls, Rs, LFE) |
| `AAC_6_1` | `pub const AAC_6_1: u32 = (142 << 16) \| 7;` | 7ch AAC 6.1 (C, L, R, Ls, Rs, Cs, LFE) |
| `MPEG_7_1_B` | `pub const MPEG_7_1_B: u32 = (127 << 16) \| 8;` | 8ch MPEG 7.1B (C, Lc, Rc, L, R, Ls, Rs, LFE) |

### メソッド詳細

### for_channels

[コード例を見る](../../../examples/codec_alac/types/AlacChannelTypes.md#for_channels)

```rust
pub const fn for_channels(channels: u8) -> Option<u32>
```

チャンネル数 `1..=8` に対応する標準レイアウトタグ定数を返します。範囲外（`0` または `9` 以上）では `None` を返します。

## 2. `AlacChannelOrder`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum AlacChannelOrder {
    ElementOrder,
    WaveOrder,
}
```

- 導出トレイト: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

| バリアント | 説明 |
| :--- | :--- |
| `ElementOrder` | ALAC パケット内のエレメント出現順をそのまま入出力します。 |
| `WaveOrder` | 標準エレメント編成時に SMPTE/WAV 順（L, R, C, LFE, Ls, Rs, Lc, Rc の規定順）と相互変換します。 |

## 関連リンク

- [AlacConfig](./AlacConfig.md)
- [AlacEncodeOptions](./AlacEncodeOptions.md)
- [AlacPacketDecoder](../AlacPacketDecoder.md)
- [AlacPacketEncoder](../AlacPacketEncoder.md)
- [AlacBitAndDsp](../AlacBitAndDsp.md)
