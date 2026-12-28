[仕様トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackCompressionLevel ｜ [この型のコード例一覧へ](../../../examples/codec_wavpack/types/WavPackCompressionLevel.md)

# `WavPackCompressionLevel`

- クレート／公開経路：`dotrs_audio_codec::WavPackCompressionLevel` / `dotrs_audio::codec::WavPackCompressionLevel`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/encode_options.rs`

WavPack エンコード時の圧縮レベル（デコリレーションパス段数）を表す純粋データ列挙型です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub enum WavPackCompressionLevel {
    Fast,
    #[default]
    Normal,
    High,
}
```

## 関連定数・トレイト実装

- 導出トレイト：`Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`
- 既定値：`WavPackCompressionLevel::Normal`

## API 一覧

本型は公開固有メソッドを持たない純粋データ列挙型です。各バリアントの概要は以下のとおりです。

- `Fast`：高速エンコード向けの軽量なデコリレーション設定。
- `Normal`：速度と圧縮率のバランスを取った既定設定（`#[default]`）。
- `High`：より多くのデコリレーションパスを適用する高圧縮設定。

コード例は [basic_usage](../../../examples/codec_wavpack/types/WavPackCompressionLevel.md#basic_usage) を参照してください。

## 関連リンク

- [WavPackEncodeOptions](./WavPackEncodeOptions.md)
- [WavPackEncoder](../WavPackEncoder.md)
