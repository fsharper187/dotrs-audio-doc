[仕様トップ](../index.md) > [codec](./index.md) > ContainerProbe ｜ [この型のコード例一覧へ](../../examples/codec/ContainerProbe.md)

# ContainerProbe

マジックバイトからの O(1) コンテナ判定、ストリーム／バイト列／ファイルのフォーマット解析、自動判別デコーダオープン、一括復号ヘルパ関数群（計 14 シンボル）をまとめます。

* **ファサード公開パス：** `dotrs_audio::codec::{probe_container, probe_stream, probe_bytes, probe_file, open_decoder, open_decoder_from_bytes, open_decoder_from_file, decode_bytes_to_f32, decode_bytes_to_f64, decode_bytes_to_i16, decode_bytes_to_i32, decode_file_to_f32, decode_audio_bytes_to_f32, decode_audio_file_to_f32}`
* **基盤クレート公開パス：** 1〜12 は `dotrs_audio_codec` で公開、13〜14 は `dotrs-audio` 固有ブリッジ（`dotrs_audio::codec` / `dotrs_audio::codec_bridge`）
* **関連参照：**
  * Ogg 内部判定：`probe_ogg_header_codec` / `probe_ogg_stream` / `probe_ogg_bytes` / `probe_ogg_file` は [codec_ogg ドメイン](../codec_ogg/index.md) を参照
  * 個別デコーダ：[WavDecoder](../codec_wav/WavDecoder.md)、[AiffDecoder](../codec_aiff_au/index.md)、[AuDecoder](../codec_aiff_au/index.md)、[FlacDecoder](../codec_flac/index.md)、[Mp3Decoder](../codec_mp3/index.md)、[OpusDecoder](../codec_opus/index.md)、[QoaDecoder](../codec_qoa/index.md)、[SmfDecoder](../codec_smf/index.md)、[VorbisDecoder](../codec_vorbis/index.md)、[WavPackDecoder](../codec_wavpack/index.md)、`CafDecoder` / `M4aDecoder`（[codec_alac ドメイン](../codec_alac/index.md)）
  * `AsPath`：`dotrs::System::IO::AsPath`（`dotrs-doc` の `System_IO` ドメイン参照）
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> `probe_stream` / `open_decoder` の分岐では、`dotrs-audio-codec` の個別 Feature（`aiff` / `alac` / `au` / `flac` / `mp3` / `ogg` / `opus` / `qoa` / `smf` / `vorbis` / `wav` / `wavpack`）が有効な形式のみ開き、無効な形式は `CodecErrorKind::UnsupportedContainer` を返します。

---

## API 一覧

| 関数 | `dotrs-audio` Feature | `codec` クレート Feature | 概要 |
| :--- | :--- | :--- | :--- |
| `probe_container` | `codec` | 常時 | 先頭バイト列から `ContainerFormat` を O(1) 判定 |
| `probe_stream` | `codec` | 常時 | シーク可能ストリームの形式情報を解析（位置復元） |
| `probe_bytes` | `codec` | 常時 | バイト列の形式情報を解析 |
| `probe_file` | `codec` + `fs` | `fs` | ファイルの形式情報を解析 |
| `open_decoder` | `codec` | 常時 | 自動判別で対応 `AudioDecoder` を構築 |
| `open_decoder_from_bytes` | `codec` | 常時 | バイト列から自動判別でデコーダを構築 |
| `open_decoder_from_file` | `codec` + `fs` | `fs` | ファイルから自動判別でデコーダを構築 |
| `decode_bytes_to_f32` | `codec` | 常時 | バイト列を `Vec<f32>` へ一括復号 |
| `decode_bytes_to_f64` | `codec` | 常時 | バイト列を `Vec<f64>` へ一括復号 |
| `decode_bytes_to_i16` | `codec` | 常時 | バイト列を `Vec<i16>` へ一括復号 |
| `decode_bytes_to_i32` | `codec` | 常時 | バイト列を左詰め `Vec<i32>` へ一括復号 |
| `decode_file_to_f32` | `codec` + `fs` | `fs` | ファイルを `Vec<f32>` へ一括復号 |
| `decode_audio_bytes_to_f32` | `codec` | ブリッジ固有 | `AudioQuota` / `AudioError` 版のバイト列一括復号 |
| `decode_audio_file_to_f32` | `codec` + `fs` | ブリッジ固有 | `AudioQuota` / `AudioError` 版のファイル一括復号 |

---

## API リファレンス

### probe_container

[コード例を見る](../../examples/codec/ContainerProbe.md#probe_container)

```rust
pub fn probe_container(header: &[u8]) -> ContainerFormat
```

先頭最大 40 バイト推奨のヘッダスライスから、Wave64 GUID、RIFF/RF64/BW64 WAVE、FORM AIFF/AIFC、`ftyp`（ISO-BMFF）、`caff\0\x01`、`.snd`、`qoaf`、`fLaC`、`OggS`、`wvpk`、`MThd`、ID3v2、MPEG Layer III sync を O(1) で判定します。

* **戻り値：** 判定された [ContainerFormat](./types/ContainerFormat.md)（非一致時は `ContainerFormat::Unknown`）

### probe_stream

[コード例を見る](../../examples/codec/ContainerProbe.md#probe_stream)

```rust
pub fn probe_stream(
    reader: &mut dyn CodecReadSeek,
    quota: &CodecQuota,
) -> CodecResult<AudioStreamInfo>
```

先頭を読み取って形式解析を行い、終了時に解析前のシーク位置を復元します。

* **失敗条件：** 対応 Feature 無効時は `UnsupportedContainer`、MPEG Layer I / II は `UnsupportedEncoding`、未知マジックは `InvalidMagic` を返します。

### probe_bytes

[コード例を見る](../../examples/codec/ContainerProbe.md#probe_bytes)

```rust
pub fn probe_bytes(data: &[u8], quota: &CodecQuota) -> CodecResult<AudioStreamInfo>
```

`SliceReader::new(data)` 経由で `probe_stream` を呼び出します。

### probe_file

[コード例を見る](../../examples/codec/ContainerProbe.md#probe_file)

```rust
pub fn probe_file(path: impl AsPath, quota: &CodecQuota) -> CodecResult<AudioStreamInfo>
```

`FileReader::open(path)` 経由で `probe_stream` を呼び出します（`fs` Feature 必須）。

### open_decoder

[コード例を見る](../../examples/codec/ContainerProbe.md#open_decoder)

```rust
pub fn open_decoder<'a>(
    reader: Box<dyn CodecReadSeek + 'a>,
    quota: &CodecQuota,
) -> CodecResult<Box<dyn AudioDecoder + 'a>>
```

マジック判別後、対応するデコーダを構築して返します。Ogg コンテナは BOS 検査（`probe_ogg_stream`）により Vorbis / Opus へ自動振り分けされます。

* **失敗条件：** 無効 Feature は `UnsupportedContainer`、MPEG Layer I / II は `UnsupportedEncoding`、未知マジックは `InvalidMagic` を返します。

### open_decoder_from_bytes

[コード例を見る](../../examples/codec/ContainerProbe.md#open_decoder_from_bytes)

```rust
pub fn open_decoder_from_bytes<'a>(
    data: &'a [u8],
    quota: &CodecQuota,
) -> CodecResult<Box<dyn AudioDecoder + 'a>>
```

`Box::new(SliceReader::new(data))` 経由で `open_decoder` を呼び出します。

### open_decoder_from_file

[コード例を見る](../../examples/codec/ContainerProbe.md#open_decoder_from_file)

```rust
pub fn open_decoder_from_file(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<Box<dyn AudioDecoder>>
```

`FileReader::open(path)` 経由で `open_decoder` を呼び出します（`fs` Feature 必須）。

### decode_bytes_to_f32

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_bytes_to_f32)

```rust
pub fn decode_bytes_to_f32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

`open_decoder_from_bytes` と `decode_all_f32` を連結したワンショット復号関数です。

### decode_bytes_to_f64

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_bytes_to_f64)

```rust
pub fn decode_bytes_to_f64(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f64>)>
```

`open_decoder_from_bytes` と `decode_all_f64` を連結したワンショット復号関数です。

### decode_bytes_to_i16

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_bytes_to_i16)

```rust
pub fn decode_bytes_to_i16(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i16>)>
```

`open_decoder_from_bytes` と `decode_all_i16` を連結したワンショット復号関数です。

### decode_bytes_to_i32

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_bytes_to_i32)

```rust
pub fn decode_bytes_to_i32(
    data: &[u8],
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<i32>)>
```

`open_decoder_from_bytes` と `decode_all_i32` を連結したワンショット復号関数です（左詰めフルスケール `i32`）。

### decode_file_to_f32

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_file_to_f32)

```rust
pub fn decode_file_to_f32(
    path: impl AsPath,
    quota: &CodecQuota,
) -> CodecResult<(AudioStreamInfo, Vec<f32>)>
```

`open_decoder_from_file` と `decode_all_f32` を連結したファイル復号関数です（`fs` Feature 必須）。

### decode_audio_bytes_to_f32

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_audio_bytes_to_f32)

```rust
pub fn decode_audio_bytes_to_f32(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`quota_to_codec_quota` と `map_codec_error` を適用して `decode_bytes_to_f32` を呼び出す `dotrs-audio` ブリッジ関数です。

### decode_audio_file_to_f32

[コード例を見る](../../examples/codec/ContainerProbe.md#decode_audio_file_to_f32)

```rust
pub fn decode_audio_file_to_f32(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(AudioStreamInfo, Vec<f32>), AudioError>
```

`quota_to_codec_quota` と `map_codec_error` を適用して `decode_file_to_f32` を呼び出す `dotrs-audio` ブリッジ関数です（`codec` + `fs` Feature 必須）。
