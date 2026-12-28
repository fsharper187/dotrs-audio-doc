[仕様トップ](../index.md) > [codec_alac](./index.md) > AlacPacketEncoder ｜ [この型のコード例一覧へ](../../examples/codec_alac/AlacPacketEncoder.md)

# `AlacPacketEncoder`

16 / 20 / 24 / 32-bit・1〜8ch 標準エレメント編成で完全可逆 ALAC パケットを符号化するエンコーダです。適応 FIR LMS 予測・ステレオ相関除去・Shifted LSB 分離を組み合わせ、圧縮後のサイズが非圧縮より大きくなる場合や符号化に失敗した場合は escape 非圧縮フレームへ安全に退避します。

> [!NOTE]
> 有効化 Feature: `dotrs_audio_codec` では `feature = "alac"`、`dotrs_audio::codec` では `feature = "codec-alac"`。

## 概要

- **公開パス**: `dotrs_audio_codec::AlacPacketEncoder` / `dotrs_audio::codec::AlacPacketEncoder`
- **定義元**: `crates/dotrs-audio-codec/src/alac/packet_enc.rs`
- **関連補助型**: [`AlacConfig`](./types/AlacConfig.md)、[`AlacEncodeOptions`](./types/AlacEncodeOptions.md)、[`AlacChannelOrder`](./types/AlacChannelTypes.md)
- **標準エレメント編成**: `1:[SCE]`, `2:[CPE]`, `3:[SCE,CPE]`, `4:[SCE,CPE,SCE]`, `5:[SCE,CPE,CPE]`, `6:[SCE,CPE,CPE,LFE]`, `7:[SCE,CPE,CPE,SCE,LFE]`, `8:[SCE,CPE,CPE,CPE,LFE]`。
- **Shifted LSB 既定値**: 24-bit では `bytes_shifted = 1`、32-bit では `bytes_shifted = 2`、16 / 20-bit では `bytes_shifted = 0` が既定で適用されます。
- **予測器選定**: 通常時は 4 次 Levinson-Durbin 初期予測 LMS・1 次差分・無予測を自動比較選定します。`AlacEncodeOptions::with_fast_mode(true)` 指定時は 4 次 LMS のみを使用します。

## 定義 / シグネチャ

```rust
pub struct AlacPacketEncoder { /* 内部フィールド非公開 */ }
```

- 導出トレイト: なし

## メソッド一覧

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `CodecResult<Self>` | 設定とエンコードオプション内のクォータを検証してエンコーダを構築 | [例](../../examples/codec_alac/AlacPacketEncoder.md#create) |
| `config` | `&AlacConfig` | 現在の `AlacConfig` 参照を取得 | [例](../../examples/codec_alac/AlacPacketEncoder.md#config) |
| `encode_packet_i32` | `CodecResult<()>` | 右詰め符号付き `i32` インターリーブ PCM を 1 パケットへ符号化 | [例](../../examples/codec_alac/AlacPacketEncoder.md#encode_packet_i32) |

## メソッド詳細

### create

[コード例を見る](../../examples/codec_alac/AlacPacketEncoder.md#create)

```rust
pub fn create(config: AlacConfig, options: &AlacEncodeOptions) -> CodecResult<Self>
```

- **Feature 条件**: `feature = "alac"` / `feature = "codec-alac"`
- **概要**: [`validate_alac_config`](./AlacBitAndDsp.md#validate_alac_config)`(&config, &options.quota())` で設定およびクォータ上限を検証し、エンコーダを構築します。
- **引数**:
  - `config: AlacConfig` — 符号化対象の ALAC 設定
  - `options: &AlacEncodeOptions` — 高速モード・チャンネル順序・クォータを保持するオプション
- **戻り値**: 初期化済み `AlacPacketEncoder`
- **エラー条件**: `validate_alac_config` が返す検証エラー（未対応 `compatible_version`、ビット深度・チャンネル数・`frame_length`・`kb` の範囲外、クォータ超過、`ArithmeticOverflow`）。

### config

[コード例を見る](../../examples/codec_alac/AlacPacketEncoder.md#config)

```rust
pub const fn config(&self) -> &AlacConfig
```

- **Feature 条件**: `feature = "alac"` / `feature = "codec-alac"`
- **概要**: エンコーダが保持している現在の `AlacConfig` への不変参照を返します。

### encode_packet_i32

[コード例を見る](../../examples/codec_alac/AlacPacketEncoder.md#encode_packet_i32)

```rust
pub fn encode_packet_i32(
    &mut self,
    interleaved: &[i32],
    out_packet: &mut Vec<u8>,
) -> CodecResult<()>
```

- **Feature 条件**: `feature = "alac"` / `feature = "codec-alac"`
- **概要**: 宣言ビット深度の右詰め符号付き `i32` インターリーブ PCM（`1..=frame_length` フレーム）を 1 個の ALAC パケットへ符号化します。書き込み前に `out_packet.clear()` が実行されるため、呼び出し側で `Vec<u8>` を再利用できます。
- **引数**:
  - `interleaved: &[i32]` — 右詰め符号付きインターリーブ PCM 入力（長さはチャンネル数の整数倍かつ `1..=frame_length` フレーム）
  - `out_packet: &mut Vec<u8>` — 出力パケット格納先（既存内容はクリアされます）
- **戻り値**: 成功時は `Ok(())`
- **エラー条件**:
  - `InvalidDataLength`: 入力スライス長がチャンネル数で割り切れない
  - `InvalidParameter`: フレーム数が `0` または `config.frame_length` 超過
  - `ArithmeticOverflow`: 内部演算での桁あふれ

## 関連リンク

- [AlacPacketDecoder](./AlacPacketDecoder.md)
- [AlacBitAndDsp](./AlacBitAndDsp.md)
- [AlacConfig](./types/AlacConfig.md)
- [AlacEncodeOptions](./types/AlacEncodeOptions.md)
- [AlacChannelTypes](./types/AlacChannelTypes.md)
- [CafEncoder](./CafEncoder.md)
- [M4aEncoder](./M4aEncoder.md)
- [codec ドメイン](../codec/index.md)
