[サンプル集トップ](../index.md) > [codec](./index.md) > DecoderStreamBridge ｜ [仕様リファレンスへ戻る](../../docs/codec/DecoderStreamBridge.md)

# DecoderStreamBridge コード例

* **ライセンス：** `MITNC-1.0 OR Commercial`

## pump_decoder_to_stream

[仕様を見る](../../docs/codec/DecoderStreamBridge.md#pump_decoder_to_stream)

```rust
use dotrs_audio::codec::{AudioDecoder, pump_decoder_to_stream};
use dotrs_audio::{AudioError, AudioOutputStream};

fn push_step(
    decoder: &mut dyn AudioDecoder,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    pump_decoder_to_stream(decoder, stream, 1_024)
}
```

## fill_stream_from_decoder

[仕様を見る](../../docs/codec/DecoderStreamBridge.md#fill_stream_from_decoder)

```rust
use dotrs_audio::codec::{AudioDecoder, fill_stream_from_decoder};
use dotrs_audio::{AudioError, AudioOutputStream};

fn keep_buffered(
    decoder: &mut dyn AudioDecoder,
    stream: &mut AudioOutputStream,
) -> Result<usize, AudioError> {
    fill_stream_from_decoder(decoder, stream, 4_096)
}
```
