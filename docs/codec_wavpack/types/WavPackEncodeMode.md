[仕様トップ](../../index.md) > [codec_wavpack](../index.md) > WavPackEncodeMode ｜ [この型のコード例一覧へ](../../../examples/codec_wavpack/types/WavPackEncodeMode.md)

# `WavPackEncodeMode`

- クレート／公開経路：`dotrs_audio_codec::WavPackEncodeMode` / `dotrs_audio::codec::WavPackEncodeMode`
- Feature 条件：`dotrs-audio-codec` では `wavpack` ／ `dotrs-audio` では `codec-wavpack`
- 定義元：`crates/dotrs-audio-codec/src/wavpack/encode_options.rs`

WavPack エンコード時の可逆／ハイブリッド非可逆モードを表す列挙型です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum WavPackEncodeMode {
    Lossless,
    HybridLossy {
        target_bps_q8: u16,
        noise_shaping: bool,
    },
}
```

## 関連定数・トレイト実装

- 導出トレイト：`Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
- バリアント：
  - `Lossless` — ビット完全可逆モード。
  - `HybridLossy { target_bps_q8: u16, noise_shaping: bool }` — ハイブリッド非可逆モード（`.wvc` 補正ストリーム同時生成により完全可逆復元可能）。

## API 一覧

### hybrid_bps

- シグネチャ：`pub fn hybrid_bps(bits_per_sample: f32, noise_shaping: bool) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：目標ビット/サンプル（例：`4.0`）からハイブリッド設定を構築します。有限値は `2.0..=24.0` にクランプし、非有限値は `4.0` として Q8 固定小数点へ丸めます。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeMode.md#hybrid_bps)

### hybrid_kbps

- シグネチャ：`pub fn hybrid_kbps(kbps: u32, sample_rate: u32, channels: u16, noise_shaping: bool) -> Self`
- Feature 条件：`wavpack`（`dotrs-audio` では `codec-wavpack`）
- 動作：目標ビットレート（kbps）・サンプルレート・チャンネル数からハイブリッド設定を構築します。分母が `0` のときは `target_bps_q8: 1_024`、通常時は `512..=6_144` にクランプします。
- [コード例へ](../../../examples/codec_wavpack/types/WavPackEncodeMode.md#hybrid_kbps)

## 関連リンク

- [WavPackEncodeOptions](./WavPackEncodeOptions.md)
- [WavPackEncoder](../WavPackEncoder.md)
- [WavPackCorrectionDecoder](../WavPackCorrectionDecoder.md)
