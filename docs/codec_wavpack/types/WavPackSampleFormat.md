[仕様トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackSampleFormat ｜ [この型のコード例一覧へ](../../../examples/codec_wavpack/types/WavPackSampleFormat.md)

# `WavPackSampleFormat`

- クレート／公開経路：`dotrs_audio_codec::WavPackSampleFormat` / `dotrs_audio::codec::WavPackSampleFormat`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/encode_options.rs`

WavPack エンコーダ出力のサンプル表現形式を表す純粋データ列挙型です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum WavPackSampleFormat {
    Lpcm { bits_per_sample: u8 },
    Float32,
}
```

## 関連定数・トレイト実装

- 導出トレイト：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## API 一覧

本型は公開固有メソッドを持たない純粋データ列挙型です。各バリアントの概要は以下のとおりです。

- `Lpcm { bits_per_sample: u8 }`：符号付き整数 LPCM（`8..=32` bit）。
- `Float32`：32-bit IEEE 754 浮動小数点（完全可逆）。

コード例は [basic_usage](../../../examples/codec_wavpack/types/WavPackSampleFormat.md#basic_usage) を参照してください。

## 関連リンク

- [WavPackEncodeOptions](./WavPackEncodeOptions.md)
- [WavPackEncoder](../WavPackEncoder.md)
