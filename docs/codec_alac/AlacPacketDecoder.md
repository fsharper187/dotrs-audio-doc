[仕様トップ](../index.md) > [codec_alac](./index.md) > AlacPacketDecoder ｜ [この型のコード例一覧へ](../../examples/codec_alac/AlacPacketDecoder.md)

# `AlacPacketDecoder`

ALAC 1 パケットを宣言ビット深度の右詰め符号付き `i32` インターリーブ PCM へ復号するデコーダです。`ID_SCE` / `ID_CPE` / `ID_LFE` / `ID_DSE` / `ID_FIL` / `ID_END` の各エレメント、escape 非圧縮フレーム、`prediction_type` `0` および `15`、Shifted LSB 再結合、ステレオ相関復元に対応します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **公開パス**: `dotrs_audio_codec::AlacPacketDecoder` / `dotrs_audio::codec::AlacPacketDecoder`
- **定義元**: `crates/dotrs-audio-codec/src/alac/packet_dec.rs`
- **関連補助型**: [`AlacConfig`](./types/AlacConfig.md)、[`AlacChannelOrder`](./types/AlacChannelTypes.md)
- **出力表現**: 各サンプルは `config.bit_depth`（16 / 20 / 24 / 32）に応じた右詰め符号付き `i32` で書き込まれます。
- **防御設計**: `create` 時に `validate_alac_config` で設定値および `CodecQuota` の上限（チャンネル数・フレーム長・サンプルレート・デコード確保バイト数）を検証します。内部バッファは Panic-Free・添字ゼロで処理されます。

## 定義 / シグネチャ

```rust
pub struct AlacPacketDecoder { /* 内部フィールド非公開 */ }
```

- 導出トレイト: なし

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `CodecResult<Self>` | 設定とクォータを検証してデコーダを構築 | [例](../../examples/codec_alac/AlacPacketDecoder.md#create) |
| `set_channel_order` | `()` | マルチチャンネル時の出力順序マッピング方式を設定 | [例](../../examples/codec_alac/AlacPacketDecoder.md#set_channel_order) |
| `config` | `&AlacConfig` | 現在の `AlacConfig` 参照を取得 | [例](../../examples/codec_alac/AlacPacketDecoder.md#config) |
| `decode_packet_i32` | `CodecResult<usize>` | ALAC 1 パケットを右詰め符号付き `i32` へ復号しフレーム数を返却 | [例](../../examples/codec_alac/AlacPacketDecoder.md#decode_packet_i32) |

## メソッド詳細

### create

[コード例を見る](../../examples/codec_alac/AlacPacketDecoder.md#create)

```rust
pub fn create(config: AlacConfig, quota: &CodecQuota) -> CodecResult<Self>
```

- **Feature 条件**: `feature = "alac"`（`dotrs_audio_codec`）/ `feature = "codec-alac"`（`dotrs_audio::codec`）
- **概要**: [`validate_alac_config`](./AlacBitAndDsp.md#validate_alac_config) で設定とクォータ上限を検証し、既定の `AlacChannelOrder::WaveOrder` でデコーダを構築します。内部ワークバッファは `frame_length * num_channels` 規模で事前確保されます。
- **引数**:
  - `config: AlacConfig` — 対象ストリームの ALAC 設定
  - `quota: &CodecQuota` — チャンネル数・フレーム長・確保サイズ上限を定義するクォータ
- **戻り値**: 初期化済み `AlacPacketDecoder`
- **エラー条件**: `UnsupportedEncoding`（`compatible_version != 0`）、`InvalidBitsPerSample`（16 / 20 / 24 / 32 以外）、`InvalidChannelCount`（1〜8 以外）、`InvalidParameter`（`kb > 31` または `frame_length` が `1..=65536` 外）、クォータ超過、`ArithmeticOverflow`。

### set_channel_order

[コード例を見る](../../examples/codec_alac/AlacPacketDecoder.md#set_channel_order)

```rust
pub fn set_channel_order(&mut self, order: AlacChannelOrder)
```

- **Feature 条件**: `feature = "alac"` / `feature = "codec-alac"`
- **概要**: マルチチャンネル時のチャンネル順序マッピング方式を設定します。標準エレメント編成（1:`[SCE]`, 2:`[CPE]`, 3:`[SCE,CPE]`, 4:`[SCE,CPE,SCE]`, 5:`[SCE,CPE,CPE]`, 6:`[SCE,CPE,CPE,LFE]`, 7:`[SCE,CPE,CPE,SCE,LFE]`, 8:`[SCE,CPE,CPE,CPE,LFE]`）時のみ `WaveOrder` 変換が適用され、非標準編成時はエレメント出現順を維持します。
- **引数**:
  - `order: AlacChannelOrder` — `ElementOrder` または `WaveOrder`

### config

[コード例を見る](../../examples/codec_alac/AlacPacketDecoder.md#config)

```rust
pub const fn config(&self) -> &AlacConfig
```

- **Feature 条件**: `feature = "alac"` / `feature = "codec-alac"`
- **概要**: 構築時に渡された現在の `AlacConfig` への不変参照を返します。

### decode_packet_i32

[コード例を見る](../../examples/codec_alac/AlacPacketDecoder.md#decode_packet_i32)

```rust
pub fn decode_packet_i32(
    &mut self,
    packet: &[u8],
    out_interleaved: &mut [i32],
) -> CodecResult<usize>
```

- **Feature 条件**: `feature = "alac"` / `feature = "codec-alac"`
- **概要**: 1 個の ALAC パケットを復号して `out_interleaved`（宣言ビット深度の右詰め符号付き `i32`）へ書き込み、実際に復号したサンプルフレーム数を返します。
- **引数**:
  - `packet: &[u8]` — 単一 ALAC パケットバイト列
  - `out_interleaved: &mut [i32]` — 出力先インターリーブ PCM バッファ（少なくとも `decoded_frames * num_channels` 要素以上が必要）
- **戻り値**: 実際に復号したサンプルフレーム数（`usize`）
- **エラー条件**:
  - `InvalidDataLength`: 出力スライス長が不足
  - `CorruptData`: 不正な `prediction_type`、`unused_header != 0`、`bytes_shifted == 3`、ビット深度超過、チャンネル数不一致、`chan_bits` 範囲外、エレメント間サンプル数不一致
  - `UnsupportedEncoding`: 未対応エレメントタグ
  - `UnexpectedEof`: パケット終端の早期到達
  - `ArithmeticOverflow`: 内部演算での桁あふれ

## 関連リンク

- [AlacPacketEncoder](./AlacPacketEncoder.md)
- [AlacBitAndDsp](./AlacBitAndDsp.md)
- [AlacConfig](./types/AlacConfig.md)
- [AlacChannelTypes](./types/AlacChannelTypes.md)
- [CafDecoder](./CafDecoder.md)
- [M4aDecoder](./M4aDecoder.md)
- [codec ドメイン](../codec/index.md)
