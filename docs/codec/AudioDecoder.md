[仕様トップ](../index.md) > [codec](./index.md) > AudioDecoder ｜ [この型のコード例一覧へ](../../examples/codec/AudioDecoder.md)

# AudioDecoder

全コンテナ共通のストリーミング復号トレイト `AudioDecoder` と、クォータ防御付きで残り全フレームを安全に一括復号する `decode_all_*` 関数群です。

* **ファサード公開パス：** `dotrs_audio::codec::{AudioDecoder, decode_all_f32, decode_all_f64, decode_all_i16, decode_all_i32}`
* **基盤クレート公開パス：** `dotrs_audio_codec::{AudioDecoder, decode_all_f32, decode_all_f64, decode_all_i16, decode_all_i32}`
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`dotrs-audio-codec` は常時公開）
* **関連型：** [AudioStreamInfo](./types/AudioStreamInfo.md) / [CodecQuota](./CodecQuota.md) / [CodecError](./types/CodecError.md) / [ContainerProbe](./ContainerProbe.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 収録シンボル概要

| シンボル | 種別 | 説明 | コード例 |
| :--- | :--- | :--- | :--- |
| `AudioDecoder` | trait | オーディオデコーダ共通ストリーミングトレイト | [例](../../examples/codec/AudioDecoder.md#decode_frames_f32) |
| `decode_all_f32` | fn | 残り全フレームを `Vec<f32>`（4 B/sample）へ一括復号 | [例](../../examples/codec/AudioDecoder.md#decode_all_f32) |
| `decode_all_f64` | fn | 残り全フレームを `Vec<f64>`（8 B/sample）へ一括復号 | [例](../../examples/codec/AudioDecoder.md#decode_all_f64) |
| `decode_all_i16` | fn | 残り全フレームを `Vec<i16>`（2 B/sample）へ一括復号 | [例](../../examples/codec/AudioDecoder.md#decode_all_i16) |
| `decode_all_i32` | fn | 残り全フレームを左詰め `Vec<i32>`（4 B/sample）へ一括復号 | [例](../../examples/codec/AudioDecoder.md#decode_all_i32) |

---

## トレイト定義

```rust
pub trait AudioDecoder {
    fn stream_info(&self) -> &AudioStreamInfo;
    fn position_frames(&self) -> u64;
    fn remaining_frames(&self) -> Option<u64>;
    fn is_finished(&self) -> bool;
    fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>;
    fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>;
    fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>;
    fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>;
    fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>;
    fn reset(&mut self) -> CodecResult<()> {
        let _ = self.seek_to_frame(0)?;
        Ok(())
    }
}
```

> [!NOTE]
> `decode_all_*` は内部で `DECODE_CHUNK_SAMPLES = 1_024` サンプルの固定長スタックバッファを用いてチャンク単位に復号します。また、不正ヘッダによる巨大事前確保を防ぐため、`remaining_frames()` が判明していても `Vec::with_capacity` の初期予約上限は `MAX_INITIAL_SAMPLES_CAP = 65_536` サンプルに制限されます。

---

## API リファレンス

### stream_info

[コード例を見る](../../examples/codec/AudioDecoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo;
```

* **引数：** なし（`&self`）
* **戻り値：** デコード対象ストリームの [AudioStreamInfo](./types/AudioStreamInfo.md) 参照
* **備考：** 必須メソッドです。

### position_frames

[コード例を見る](../../examples/codec/AudioDecoder.md#position_frames)

```rust
fn position_frames(&self) -> u64;
```

* **引数：** なし（`&self`）
* **戻り値：** 現在の再生位置（サンプルフレーム単位）
* **備考：** 必須メソッドです。

### remaining_frames

[コード例を見る](../../examples/codec/AudioDecoder.md#remaining_frames)

```rust
fn remaining_frames(&self) -> Option<u64>;
```

* **引数：** なし（`&self`）
* **戻り値：** 残りフレーム数（総長が不明なストリームでは `None`）
* **備考：** 必須メソッドです。

### is_finished

[コード例を見る](../../examples/codec/AudioDecoder.md#is_finished)

```rust
fn is_finished(&self) -> bool;
```

* **引数：** なし（`&self`）
* **戻り値：** 終端へ到達している場合は `true`
* **備考：** 必須メソッドです。

### decode_frames_f32

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_frames_f32)

```rust
fn decode_frames_f32(&mut self, out_interleaved: &mut [f32]) -> CodecResult<usize>;
```

* **引数：** `out_interleaved: &mut [f32]` — 出力先インターリーブバッファ（長さはチャンネル数の倍数）
* **戻り値：** 実際に書き込んだフレーム数（終端では `Ok(0)`）
* **失敗条件：** 各デコーダ仕様に準拠（長さ不一致時は `InvalidDataLength` など）。出力値はサニタイズ済みの `[-1.0, 1.0]` 範囲です。

### decode_frames_i16

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_frames_i16)

```rust
fn decode_frames_i16(&mut self, out_interleaved: &mut [i16]) -> CodecResult<usize>;
```

* **引数：** `out_interleaved: &mut [i16]` — 出力先インターリーブバッファ
* **戻り値：** 実際に書き込んだフレーム数（終端では `Ok(0)`）
* **失敗条件：** 各デコーダ仕様に準拠します。

### decode_frames_i32

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_frames_i32)

```rust
fn decode_frames_i32(&mut self, out_interleaved: &mut [i32]) -> CodecResult<usize>;
```

* **引数：** `out_interleaved: &mut [i32]` — 出力先インターリーブバッファ
* **戻り値：** 実際に書き込んだフレーム数（終端では `Ok(0)`）
* **備考：** 左詰めフルスケール `i32` 形式で出力されます。

### decode_frames_f64

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_frames_f64)

```rust
fn decode_frames_f64(&mut self, out_interleaved: &mut [f64]) -> CodecResult<usize>;
```

* **引数：** `out_interleaved: &mut [f64]` — 出力先インターリーブバッファ
* **戻り値：** 実際に書き込んだフレーム数（終端では `Ok(0)`）
* **失敗条件：** 各デコーダ仕様に準拠します。

### seek_to_frame

[コード例を見る](../../examples/codec/AudioDecoder.md#seek_to_frame)

```rust
fn seek_to_frame(&mut self, target_frame: u64) -> CodecResult<u64>;
```

* **引数：** `target_frame: u64` — 移動先のサンプルフレーム位置
* **戻り値：** 実際の移動先フレーム位置（終端超過時はクランプされることがあります）
* **失敗条件：** シーク不可・範囲外・I/O 失敗時は `CodecError` を返します。

### reset

[コード例を見る](../../examples/codec/AudioDecoder.md#reset)

```rust
fn reset(&mut self) -> CodecResult<()>
```

* **引数：** なし（`&mut self`）
* **戻り値：** `Ok(())`
* **既定実装：** `let _ = self.seek_to_frame(0)?; Ok(())`
* **失敗条件：** `seek_to_frame(0)` の失敗をそのまま返します。

### decode_all_f32

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_all_f32)

```rust
pub fn decode_all_f32(decoder: &mut dyn AudioDecoder, quota: &CodecQuota) -> CodecResult<Vec<f32>>
```

* **引数：**
  * `decoder: &mut dyn AudioDecoder` — 復号元デコーダ
  * `quota: &CodecQuota` — フレーム数・確保バイト数上限クォータ
* **戻り値：** 残り全フレームをインターリーブ格納した `Vec<f32>`（4 B/sample）
* **失敗条件：** `channels == 0` は `InvalidChannelCount`、フレーム数・確保バイト数のクォータ超過または `1_024 / channels == 0`（1,024 ch 超）は `QuotaExceeded`、加算・乗算桁あふれは `ArithmeticOverflow` を返します。

### decode_all_f64

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_all_f64)

```rust
pub fn decode_all_f64(decoder: &mut dyn AudioDecoder, quota: &CodecQuota) -> CodecResult<Vec<f64>>
```

* **引数：** `decoder: &mut dyn AudioDecoder`, `quota: &CodecQuota`
* **戻り値：** 残り全フレームをインターリーブ格納した `Vec<f64>`（8 B/sample）
* **失敗条件：** `decode_all_f32` と共通です。

### decode_all_i16

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_all_i16)

```rust
pub fn decode_all_i16(decoder: &mut dyn AudioDecoder, quota: &CodecQuota) -> CodecResult<Vec<i16>>
```

* **引数：** `decoder: &mut dyn AudioDecoder`, `quota: &CodecQuota`
* **戻り値：** 残り全フレームをインターリーブ格納した `Vec<i16>`（2 B/sample）
* **失敗条件：** `decode_all_f32` と共通です。

### decode_all_i32

[コード例を見る](../../examples/codec/AudioDecoder.md#decode_all_i32)

```rust
pub fn decode_all_i32(decoder: &mut dyn AudioDecoder, quota: &CodecQuota) -> CodecResult<Vec<i32>>
```

* **引数：** `decoder: &mut dyn AudioDecoder`, `quota: &CodecQuota`
* **戻り値：** 残り全フレームを左詰めフルスケールで格納した `Vec<i32>`（4 B/sample）
* **失敗条件：** `decode_all_f32` と共通です。
