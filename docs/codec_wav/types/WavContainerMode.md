[仕様トップ](../../index.md) > [codec_wav](../index.md) > WavContainerMode ｜ [この型のコード例一覧へ](../../../examples/codec_wav/types/WavContainerMode.md)

# WavContainerMode

[WavEncoder](../WavEncoder.md) および [WavEncodeOptions](../WavEncodeOptions.md) で出力コンテナ形式を選択する列挙型です。

* **ファサード公開パス：** `dotrs_audio::codec::WavContainerMode`
* **基盤クレート公開パス：** `dotrs_audio_codec::WavContainerMode`
* **必要な Cargo Feature：** **`dotrs-audio` は `feature = "codec"` のみで常時公開**（`codec-wav` / `wav` 不要。`dotrs-audio-codec` クレートでは feature なしで常時公開）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum WavContainerMode {
    AutoRf64,
    Rf64,
    Wav,
    Wave64,
}
```

### variants

| # | バリアント | 動作仕様 |
| ---: | :--- | :--- |
| 1 | `AutoRf64` | 4 GiB 未満は標準 RIFF WAVE、以上到達時は先頭 `JUNK` 領域を置換し RF64 + `ds64` へ自動昇格 |
| 2 | `Rf64` | 最初から RF64 + `ds64` 形式で出力 |
| 3 | `Wav` | 標準 RIFF WAVE 固定（`u32::MAX` 到達時は `ContainerSizeOverflow`）。`WavEncodeOptions::new` の既定値 |
| 4 | `Wave64` | Sony Wave64（`.w64`）形式で出力（8 バイト境界パディング、64-bit サイズフィールド） |
