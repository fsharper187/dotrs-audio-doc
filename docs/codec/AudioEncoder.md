[仕様トップ](../index.md) > [codec](./index.md) > AudioEncoder ｜ [この型のコード例一覧へ](../../examples/codec/AudioEncoder.md)

# AudioEncoder

全コンテナ共通のストリーミング符号化トレイト `AudioEncoder` です。インターリーブサンプル列の逐次書き込み、無音フレームの分割書き込み、コンテナヘッダ確定（`finalize`）を統一インターフェースで提供します。

* **ファサード公開パス：** `dotrs_audio::codec::AudioEncoder`
* **基盤クレート公開パス：** `dotrs_audio_codec::AudioEncoder`
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`dotrs-audio-codec` は常時公開）
* **関連型：** [AudioStreamInfo](./types/AudioStreamInfo.md) / [CodecError](./types/CodecError.md) / [WavEncoder](../codec_wav/WavEncoder.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## トレイト定義

```rust
pub trait AudioEncoder {
    fn stream_info(&self) -> &AudioStreamInfo;
    fn written_frames(&self) -> u64;
    fn is_finalized(&self) -> bool;
    fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>;
    fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>;
    fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>;
    fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>;
    fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>;
    fn finalize(&mut self) -> CodecResult<AudioStreamInfo>;
}
```

> [!NOTE]
> `encode_silence_frames` の既定実装は内部定数 `SILENCE_CHUNK_SAMPLES = 1_024` のゼロ埋め `i16` スタック配列を `encode_frames_i16` へ分割供給します。各エンコーダ実装（例：[WavEncoder](../codec_wav/WavEncoder.md)）では、形式に応じてゼロバイト直接書き込みなどの高速経路で上書きされる場合があります。

---

## API リファレンス

### stream_info

[コード例を見る](../../examples/codec/AudioEncoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo;
```

* **引数：** なし（`&self`）
* **戻り値：** 出力ストリームの [AudioStreamInfo](./types/AudioStreamInfo.md) 参照
* **備考：** 必須メソッドです。

### written_frames

[コード例を見る](../../examples/codec/AudioEncoder.md#written_frames)

```rust
fn written_frames(&self) -> u64;
```

* **引数：** なし（`&self`）
* **戻り値：** これまでに書き込んだ総フレーム数
* **備考：** 必須メソッドです。

### is_finalized

[コード例を見る](../../examples/codec/AudioEncoder.md#is_finalized)

```rust
fn is_finalized(&self) -> bool;
```

* **引数：** なし（`&self`）
* **戻り値：** `finalize` が完了済みであれば `true`
* **備考：** 必須メソッドです。

### encode_frames_f32

[コード例を見る](../../examples/codec/AudioEncoder.md#encode_frames_f32)

```rust
fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>;
```

* **引数：** `interleaved: &[f32]` — 符号化するインターリーブ `f32` サンプル列
* **戻り値：** 書き込んだフレーム数
* **失敗条件：** 長さがチャンネル数の倍数でない場合は `InvalidDataLength`、確定済みは `AlreadyFinalized`、クォータ超過は `QuotaExceeded` などを返します。

### encode_frames_i16

[コード例を見る](../../examples/codec/AudioEncoder.md#encode_frames_i16)

```rust
fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>;
```

* **引数：** `interleaved: &[i16]` — 符号化するインターリーブ `i16` サンプル列
* **戻り値：** 書き込んだフレーム数
* **失敗条件：** `encode_frames_f32` に準拠します。

### encode_frames_i32

[コード例を見る](../../examples/codec/AudioEncoder.md#encode_frames_i32)

```rust
fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>;
```

* **引数：** `interleaved: &[i32]` — 左詰めフルスケール `i32` インターリーブサンプル列
* **戻り値：** 書き込んだフレーム数
* **失敗条件：** `encode_frames_f32` に準拠します。

### encode_frames_f64

[コード例を見る](../../examples/codec/AudioEncoder.md#encode_frames_f64)

```rust
fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>;
```

* **引数：** `interleaved: &[f64]` — 符号化するインターリーブ `f64` サンプル列
* **戻り値：** 書き込んだフレーム数
* **失敗条件：** `encode_frames_f32` に準拠します。

### encode_silence_frames

[コード例を見る](../../examples/codec/AudioEncoder.md#encode_silence_frames)

```rust
fn encode_silence_frames(&mut self, frames: u64) -> CodecResult<u64>
```

* **引数：** `frames: u64` — 書き込む無音フレーム数
* **戻り値：** 実際に書き込んだ無音フレーム数
* **既定実装：** 1,024 サンプルのゼロ `i16` スタック配列を `encode_frames_i16` へ分割供給します。
* **失敗条件：** `channels == 0` は `InvalidChannelCount`、`1_024 / channels == 0`（1,024 ch 超）は `QuotaExceeded`、その他は内部書き込みエラーを返します。

### finalize

[コード例を見る](../../examples/codec/AudioEncoder.md#finalize)

```rust
fn finalize(&mut self) -> CodecResult<AudioStreamInfo>;
```

* **引数：** なし（`&mut self`）
* **戻り値：** 最終的な総フレーム数・データサイズを反映した [AudioStreamInfo](./types/AudioStreamInfo.md)
* **失敗条件：** 確定済みの再呼び出しは `AlreadyFinalized`、コンテナ上限超過は `ContainerSizeOverflow` などを返します。
