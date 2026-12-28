[仕様トップ](../../index.md) > [codec_aiff_au](../index.md) > AiffContainerMode ｜ [この型のコード例一覧へ](../../../examples/codec_aiff_au/types/AiffContainerMode.md)

# AiffContainerMode

- **クレート / モジュール**: `dotrs_audio::codec`（基盤: `dotrs_audio_codec::types`）
- **Feature 条件**: `dotrs_audio` 側は `feature = "codec"`（個別コーデック Feature 不要・常時公開） / `dotrs_audio_codec` 側は常時公開
- **概要**: AIFF / AIFF-C エンコード時の出力コンテナ形式（標準 `AIFF` / `AIFC` / 自動選択）を指定する純粋列挙型です。

## 定義・トレイト実装・関連定数

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum AiffContainerMode {
    Aifc,
    Aiff,
    Auto,
}
```

| バリアント | 説明 |
| :--- | :--- |
| `Aifc` | 圧縮タイプ付きの `AIFC`（`FVER` チャンク付き）で出力 |
| `Aiff` | 標準非圧縮 `AIFF` で出力（非圧縮 BE LPCM 以外はエンコーダ作成時に `Err(UnsupportedEncoding)`） |
| `Auto` | 非圧縮 BE LPCM かつ `compression_type == None` は `AIFF`、それ以外は自動的に `AIFC` で出力 |

## 公開 API 一覧

本型は固有メソッドを持たない純粋列挙型です。使用例は [`examples/codec_aiff_au/types/AiffContainerMode.md`](../../../examples/codec_aiff_au/types/AiffContainerMode.md) を参照してください。

## 関連型・クロスリファレンス

- [`AiffEncodeOptions`](./AiffEncodeOptions.md) — `with_container_mode` / `container_mode`
- [`AiffEncoder`](../AiffEncoder.md) — コンテナモード解釈を行うエンコーダ本体
- [`AiffSampleEncoding`](./AiffSampleEncoding.md) — 標準 `AIFF` 可否を判定する符号化形式
- [`CodecError`](../../codec/types/CodecError.md) — `UnsupportedEncoding` / `InvalidParameter`
