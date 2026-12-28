[仕様トップ](../index.md) > [codec_flac](./index.md) > FlacEncoder ｜ [この型のコード例一覧へ](../../examples/codec_flac/FlacEncoder.md)

# FlacEncoder

IETF RFC 9639 標準準拠の FLAC 可逆ストリーミングエンコーダです。

* **所属クレート / モジュール：** `dotrs_audio_codec::FlacEncoder`（定義：`dotrs_audio_codec::flac::encoder::FlacEncoder`）
* **Feature 条件：** `#[cfg(feature = "flac")]`
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 概要と特徴

* **初期メタデータ出力と後段パッチ書き戻し：** `create` 時点で全オプションを検証し、`fLaC` マーカ・`STREAMINFO` プレースホルダ・任意の `SEEKTABLE` プレースホルダ・`VORBIS_COMMENT`・`PADDING` を書き出します。`finalize` で端数フレームをフラッシュし、確定した MD5・`min_frame_size`・`max_frame_size`・`total_samples` を `STREAMINFO` へパッチ書き戻し、`SEEKTABLE` 実エントリと残スロットのプレースホルダを更新します。
* **36-bit 上限保護：** `STREAMINFO.total_samples` の 36-bit 上限（`(1u64 << 36) - 1`）を超えるフレーム書き込みは `CodecErrorKind::ContainerSizeOverflow` を返します。
* **右詰め生真値と左詰め入力の使い分け：** `encode_i32` / `write_frames_i32` は宣言ビット深度の右詰め生真値 `i32` を受け取り、`bits_per_sample < 32` 時に範囲外値が含まれると `CodecErrorKind::InvalidParameter` を返します。一方、`AudioEncoder::encode_frames_i32` は左詰めフルスケール `i32` を受け取り `32 - bits_per_sample` ビット算術右シフトします。
* **決定論的浮動小数点量子化：** `f32` / `f64` 入力は `sanitize_f32` / `sanitize_f64` を経て `dotrs::System::Math::round` で対象ビット深度へ決定論的に量子化されます。
* **自己復号照合モード：** `options.verify() == true` の場合、各フレーム出力直後にインメモリ自己復号照合を実行して可逆性をその場で検証します。

---

## 関連補助型

* [FlacEncodeOptions](./types/FlacEncodeOptions.md) — エンコードパラメータ・タグ・クォータ設定
* [FlacCompressionLevel](./types/FlacCompressionLevel.md) — 圧縮レベル `Level0`〜`Level8`
* [FlacStereoMode](./types/FlacStereoMode.md) — 2ch ステレオ相関除去モード
* [FlacStreamInfo](./types/FlacStreamInfo.md) — 確定後の `STREAMINFO` 構造体

---

## 型定義・実装トレイト

```rust
pub struct FlacEncoder<W> { /* 内部フィールド非公開 */ }
```

| トレイト | 条件 | 備考 |
| :--- | :--- | :--- |
| `AudioEncoder` | `W: CodecWriteSeek` | 共通エンコード・ファイナライズ API |

---

## メソッド一覧

| メソッド | 境界・区分 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `create` | `W: CodecWriteSeek` | オプション検証と初期メタデータ書出を行い生成 | [例](../../examples/codec_flac/FlacEncoder.md#create) |
| `encode_i32` | `W: CodecWriteSeek` | 右詰め生真値 `i32` を可逆書込 | [例](../../examples/codec_flac/FlacEncoder.md#encode_i32) |
| `write_frames_i32` | `W: CodecWriteSeek` | `encode_i32` の別名 | [例](../../examples/codec_flac/FlacEncoder.md#write_frames_i32) |
| `flac_stream_info` | `W: CodecWriteSeek` | 現在の `STREAMINFO` 参照を返却（確定は `finalize` 後） | [例](../../examples/codec_flac/FlacEncoder.md#flac_stream_info) |
| `into_inner` | `W: CodecWriteSeek` | 内部ライターを取り出し | [例](../../examples/codec_flac/FlacEncoder.md#into_inner) |
| `stream_info` | `AudioEncoder` | 共通 `AudioStreamInfo` 参照を返却 | [例](../../examples/codec_flac/FlacEncoder.md#stream_info) |
| `written_frames` | `AudioEncoder` | 書き込み済み累計フレーム数を返却 | [例](../../examples/codec_flac/FlacEncoder.md#written_frames) |
| `is_finalized` | `AudioEncoder` | `finalize` 済みか判定 | [例](../../examples/codec_flac/FlacEncoder.md#is_finalized) |
| `encode_frames_f32` | `AudioEncoder` | 正規化 `f32` サンプル列を量子化・符号化 | [例](../../examples/codec_flac/FlacEncoder.md#encode_frames_f32) |
| `encode_frames_i16` | `AudioEncoder` | `i16` サンプル列をビット深度調整して符号化 | [例](../../examples/codec_flac/FlacEncoder.md#encode_frames_i16) |
| `encode_frames_i32` | `AudioEncoder` | 左詰めフルスケール `i32` 列をシフト・符号化 | [例](../../examples/codec_flac/FlacEncoder.md#encode_frames_i32) |
| `encode_frames_f64` | `AudioEncoder` | 正規化 `f64` サンプル列を量子化・符号化 | [例](../../examples/codec_flac/FlacEncoder.md#encode_frames_f64) |
| `finalize` | `AudioEncoder` | 端数フラッシュとヘッダ書き戻しを行い確定 | [例](../../examples/codec_flac/FlacEncoder.md#finalize) |

---

## メソッド詳細

### create

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#create)

```rust
pub fn create(mut writer: W, options: &FlacEncodeOptions) -> CodecResult<Self>
```

シーク可能なライター `writer` に `fLaC` マーカと初期メタデータブロック（`STREAMINFO` およびオプション指定された `SEEKTABLE`・`VORBIS_COMMENT`・`PADDING`）を書き出してエンコーダを作成します。

* **境界：** `impl<W: CodecWriteSeek>`
* **エラー条件：** チャンネル数／サンプルレート／ビット深度／ブロックサイズ／LPC 次数／Rice パーティション次数／QLP 精度／`VORBIS_COMMENT` キー不正（`InvalidChannelCount` / `InvalidSampleRate` / `InvalidBitsPerSample` / `InvalidParameter`）、ブロック長 24-bit 超過（`ContainerSizeOverflow`）、クォータ超過（`QuotaExceeded`）。

### encode_i32

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#encode_i32)

```rust
pub fn encode_i32(&mut self, interleaved_samples: &[i32]) -> CodecResult<usize>
```

宣言ビット深度（`4..=32`-bit）の右詰め符号付き真値 `i32` を完全可逆書き込みし、受け入れたフレーム数を返します。

* **境界：** `impl<W: CodecWriteSeek>`
* **エラー条件：** `finalize` 後は `AlreadyFinalized`、チャンネル数の倍数でない場合は `InvalidDataLength`、`bits_per_sample < 32` 時に範囲外値を含む場合は `InvalidParameter`、クォータ超過は `QuotaExceeded`、36-bit 総フレーム上限超過は `ContainerSizeOverflow`。

### write_frames_i32

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#write_frames_i32)

```rust
pub fn write_frames_i32(&mut self, interleaved_samples: &[i32]) -> CodecResult<usize>
```

`encode_i32` の別名メソッドです。引数・挙動・エラー条件は [encode_i32](#encode_i32) と完全に同一です。

### flac_stream_info

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#flac_stream_info)

```rust
pub const fn flac_stream_info(&self) -> &FlacStreamInfo
```

現在の [FlacStreamInfo](./types/FlacStreamInfo.md) への参照を返します。`min_frame_size`・`max_frame_size`・`total_samples`・`md5_signature` は `finalize()` 完了後に確定値へ更新されます。

### into_inner

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

エンコーダを消費し、内部ライター `W` を取り出します。`finalize()` 前に呼び出すと `STREAMINFO` のパッチ書き戻しが行われないため、通常は `finalize()` 完了後に呼び出してください。

### stream_info

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#stream_info)

```rust
fn stream_info(&self) -> &AudioStreamInfo
```

`AudioEncoder` トレイト実装。共通 `AudioStreamInfo` への参照を返します。

### written_frames

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#written_frames)

```rust
fn written_frames(&self) -> u64
```

`AudioEncoder` トレイト実装。これまでに受け付けた累計サンプルフレーム数を返します。

### is_finalized

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#is_finalized)

```rust
fn is_finalized(&self) -> bool
```

`AudioEncoder` トレイト実装。`finalize()` が正常完了している場合に `true` を返します。

### encode_frames_f32

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#encode_frames_f32)

```rust
fn encode_frames_f32(&mut self, interleaved: &[f32]) -> CodecResult<usize>
```

`AudioEncoder` トレイト実装。各 `f32` サンプルを `sanitize_f32` でサニタイズした後、`f64` 経由で `dotrs::System::Math::round` による決定論的量子化を行って符号化します。

### encode_frames_i16

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#encode_frames_i16)

```rust
fn encode_frames_i16(&mut self, interleaved: &[i16]) -> CodecResult<usize>
```

`AudioEncoder` トレイト実装。`bits_per_sample == 16` の場合はそのまま、`> 16` の場合は左シフト（`bps - 16`）、`< 16` の場合は算術右シフト（`16 - bps`）して符号化します。

### encode_frames_i32

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#encode_frames_i32)

```rust
fn encode_frames_i32(&mut self, interleaved: &[i32]) -> CodecResult<usize>
```

`AudioEncoder` トレイト実装。左詰めフルスケール `i32` 入力を `32 - bits_per_sample` ビット算術右シフトして符号化します。

> [!IMPORTANT]
> ビットシフトせずに右詰め生真値 `i32` を可逆書き込みしたい場合は、[encode_i32](#encode_i32) または [write_frames_i32](#write_frames_i32) を使用してください。

### encode_frames_f64

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#encode_frames_f64)

```rust
fn encode_frames_f64(&mut self, interleaved: &[f64]) -> CodecResult<usize>
```

`AudioEncoder` トレイト実装。各 `f64` サンプルを `sanitize_f64` と `dotrs::System::Math::round` で対象ビット深度へ決定論的に量子化して符号化します。

### finalize

[コード例を見る](../../examples/codec_flac/FlacEncoder.md#finalize)

```rust
fn finalize(&mut self) -> CodecResult<AudioStreamInfo>
```

`AudioEncoder` トレイト実装。未出力の端数フレームをフラッシュし、`STREAMINFO`（フレームサイズ範囲・総フレーム数・MD5 署名）および `SEEKTABLE`（実エントリと残スロットのプレースホルダ）を先頭領域へシークして書き戻し、フラッシュ後に確定 `AudioStreamInfo` を返します。

* **エラー条件：** 2 回目以降の呼び出しは `AlreadyFinalized`。書き込み総フレーム数が 0 の場合、`min_frame_size = 0`・`max_frame_size = 0`・`md5_signature = [0u8; 16]` で確定されます。
