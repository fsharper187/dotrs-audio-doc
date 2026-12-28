[仕様トップ](../index.md) > [codec_wav](./index.md) > WavDecoder ｜ [この型のコード例一覧へ](../../examples/codec_wav/WavDecoder.md)

# WavDecoder

WAV（RIFF）、RF64、BW64、および Sony Wave64（`.w64`）に対応する統合ストリーミングデコーダです。

* **ファサード公開パス：** `dotrs_audio::codec::WavDecoder`
* **基盤クレート公開パス：** `dotrs_audio_codec::WavDecoder`
* **必要な Cargo Feature：** `dotrs-audio` は `codec-wav`、`dotrs-audio-codec` は `wav`
* **関連参照：** [AudioDecoder](../codec/AudioDecoder.md) / [CodecReadSeek](../codec/types/CodecIoTraits.md) / [CodecQuota](../codec/CodecQuota.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 対応符号化と内部設計

* 対応コンテナ：`WAV`（RIFF）、`RF64`、`BW64`、`Wave64`（`.w64`）
* 対応符号化：`LpcmU8`、`LpcmI16Le`、`LpcmI24Le`、`LpcmI32Le`、`IeeeFloat32Le`、`IeeeFloat64Le`、`G711ALaw`、`G711MuLaw`、`ImaAdpcm`、`MsAdpcm`（`WAVEFORMATEXTENSIBLE` `0xFFFE` を含む）
* メモリ防御：内部では 1 ブロック分のワークバッファのみ確保し、巨大確保を構造的に防止します。
* 数値品質：浮動小数点出力はサニタイズ済みで、有効ビット深度マスクが適用されます。
* シーク挙動：リニア PCM / G.711 は直接オフセット計算、ADPCM はブロック単位キャッシュ経由でサンプルフレーム精度シークに対応します。
* `AudioDecoder` 実装メソッド（`stream_info`、`position_frames`、`remaining_frames`、`is_finished`、`decode_frames_f32`、`decode_frames_i16`、`decode_frames_i32`、`decode_frames_f64`、`seek_to_frame`、`reset`）の共通規約は [AudioDecoder](../codec/AudioDecoder.md) を参照してください。
* 失敗条件：`out_interleaved.len() % channels != 0` の場合は `CodecErrorKind::InvalidDataLength` を返します。

---

## API リファレンス

### open

[コード例を見る](../../examples/codec_wav/WavDecoder.md#open)

```rust
pub struct WavDecoder<'a> { /* 内部フィールド非公開 */ }

impl<'a> WavDecoder<'a> {
    pub fn open(
        reader: Box<dyn CodecReadSeek + 'a>,
        quota: &CodecQuota,
    ) -> CodecResult<Self>
}

impl AudioDecoder for WavDecoder<'_> { /* AudioDecoder 実装 */ }
```

* **引数：**
  * `reader: Box<dyn CodecReadSeek + 'a>` — シーク可能な入力ストリーム
  * `quota: &CodecQuota` — ヘッダ・チャンク・`block_align`・ワークバッファ上限設定
* **戻り値：** 初期化済みの `WavDecoder<'a>`（データチャンク先頭へシーク済み）
* **失敗条件：** マジック不一致・ヘッダ破損・非対応符号化・クォータ超過・I/O 失敗時は対応する `CodecError` を返します。
