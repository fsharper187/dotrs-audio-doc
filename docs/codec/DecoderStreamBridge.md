[仕様トップ](../index.md) > [codec](./index.md) > DecoderStreamBridge ｜ [この型のコード例一覧へ](../../examples/codec/DecoderStreamBridge.md)

# DecoderStreamBridge

[AudioDecoder](./AudioDecoder.md) から [AudioOutputStream](../output/AudioOutputStream.md) へ、ヒープ確保ゼロの固定長スタックバッファ経由で PCM フレームを転送するブリッジ関数群です。

* **ファサード公開パス：** `dotrs_audio::codec::{pump_decoder_to_stream, fill_stream_from_decoder}`（`dotrs_audio::codec_bridge` でも公開）
* **必要な Cargo Feature：** `feature = "codec"`（`dotrs-audio` 固有ブリッジ）
* **内部バッファ仕様：** `PUMP_DECODER_STACK_SAMPLES = 512`（固定長 `[f32; 512]` スタック配列経由で転送）
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## API リファレンス

### pump_decoder_to_stream

[コード例を見る](../../examples/codec/DecoderStreamBridge.md#pump_decoder_to_stream)

```rust
pub fn pump_decoder_to_stream(
    decoder: &mut dyn AudioDecoder,
    stream: &mut AudioOutputStream,
    max_frames: usize,
) -> Result<usize, AudioError>
```

* **引数：**
  * `decoder: &mut dyn AudioDecoder` — 復号元デコーダ
  * `stream: &mut AudioOutputStream` — 書き込み先の出力ストリーム
  * `max_frames: usize` — 1 回の呼び出しで転送する最大フレーム数
* **戻り値：** 実際にストリームへ書き込んだフレーム数
* **挙動・失敗条件：**
  * `decoder.stream_info().channels != stream.app_format().channels()` の場合は `AudioErrorKind::InvalidChannelCount` を返します。
  * `channels == 0` または `max_frames == 0` の場合は `Ok(0)` を返します。
  * `512 / channels == 0`（512 ch 超）の場合は `AudioErrorKind::InvalidChannelCount` を返します。
  * `stream.available_write_frames().min(max_frames)` フレームを上限として復号・転送し、デコーダ終端（`decoded == 0`）または部分書き込み（`written < decoded`）で停止します。
  * デコード失敗時は [map_codec_error](./types/CodecError.md#map_codec_error) で `AudioError` へ変換して返します。

### fill_stream_from_decoder

[コード例を見る](../../examples/codec/DecoderStreamBridge.md#fill_stream_from_decoder)

```rust
pub fn fill_stream_from_decoder(
    decoder: &mut dyn AudioDecoder,
    stream: &mut AudioOutputStream,
    target_buffered_frames: usize,
) -> Result<usize, AudioError>
```

* **引数：**
  * `decoder: &mut dyn AudioDecoder` — 復号元デコーダ
  * `stream: &mut AudioOutputStream` — 補充先の出力ストリーム
  * `target_buffered_frames: usize` — 維持したい目標滞留フレーム数
* **戻り値：** 補充されたフレーム数
* **挙動・失敗条件：**
  * チャンネル数不一致時は `AudioErrorKind::InvalidChannelCount` を返します。
  * `stream.buffered_frames() >= target_buffered_frames` であれば何もせず `Ok(0)` を返します。
  * 不足分 `target_buffered_frames.saturating_sub(buffered)` を `pump_decoder_to_stream` で補充します。
