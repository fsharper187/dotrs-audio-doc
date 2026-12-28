[仕様トップ](../index.md) > [codec_ogg](./index.md) > OggProbeAndHelpers ｜ [この型のコード例一覧へ](../../examples/codec_ogg/OggProbeAndHelpers.md)

# OggProbeAndHelpers

Ogg コンテナのプローブ・一括デマルチプレクス・一括マルチプレクス・BOS 識別／解析ヘルパー、および `dotrs-audio` クレート側の `AudioQuota` / `AudioError` ブリッジ関数の全 16 シンボルをまとめます。

- 所属クレート：
  - `dotrs-audio-codec`（`probe.rs` 4 件・`ogg/mod.rs` 4 件・`ogg/page.rs` 2 件）
  - `dotrs-audio`（`codec_bridge.rs` 6 件、`dotrs_audio::codec::*` および `dotrs_audio::codec_bridge::*` で再エクスポート）
- ライセンス：`MITNC-1.0 OR Commercial`

## 関連型

- [OggBosInfo](./types/OggBosInfo.md) / `OggStreamCodec`
- [OggPacket](./types/OggPacket.md)
- [OggDemuxOptions](./types/OggDemuxOptions.md) / [OggMuxOptions](./types/OggMuxOptions.md)
- [core ドメイン](../core/index.md)（`AudioQuota` / `AudioError`）
- [codec ドメイン](../codec/index.md)（`CodecQuota` / `CodecReadSeek` / `CodecResult`）

## 収録関数一覧（全 16 件）

**プローブ系（6 件）**

| 関数名 | クレート | Feature 条件 | 定義元 |
| :--- | :--- | :--- | :--- |
| `probe_ogg_header_codec` | `dotrs-audio-codec` | `ogg` | `probe.rs` |
| `probe_ogg_stream` | `dotrs-audio-codec` | `ogg` | `probe.rs` |
| `probe_ogg_bytes` | `dotrs-audio-codec` | `ogg` | `probe.rs` |
| `probe_ogg_file` | `dotrs-audio-codec` | `all(feature = "ogg", feature = "fs")` | `probe.rs` |
| `probe_ogg_bytes_with_quota` | `dotrs-audio` | `codec-ogg` | `codec_bridge.rs` |
| `probe_ogg_file_with_quota` | `dotrs-audio` | `all(feature = "codec-ogg", feature = "fs")` | `codec_bridge.rs` |

**デマルチプレクス系（4 件）**

| 関数名 | クレート | Feature 条件 | 定義元 |
| :--- | :--- | :--- | :--- |
| `demux_ogg_bytes` | `dotrs-audio-codec` | `ogg` | `ogg/mod.rs` |
| `demux_ogg_file` | `dotrs-audio-codec` | `all(feature = "ogg", feature = "fs")` | `ogg/mod.rs` |
| `demux_ogg_bytes_with_quota` | `dotrs-audio` | `codec-ogg` | `codec_bridge.rs` |
| `demux_ogg_file_with_quota` | `dotrs-audio` | `all(feature = "codec-ogg", feature = "fs")` | `codec_bridge.rs` |

**マルチプレクス系（4 件）**

| 関数名 | クレート | Feature 条件 | 定義元 |
| :--- | :--- | :--- | :--- |
| `mux_ogg_bytes` | `dotrs-audio-codec` | `ogg` | `ogg/mod.rs` |
| `write_ogg_file` | `dotrs-audio-codec` | `all(feature = "ogg", feature = "fs")` | `ogg/mod.rs` |
| `mux_ogg_bytes_with_options` | `dotrs-audio` | `codec-ogg` | `codec_bridge.rs` |
| `write_ogg_file_with_options` | `dotrs-audio` | `all(feature = "codec-ogg", feature = "fs")` | `codec_bridge.rs` |

**BOS 識別・解析ヘルパー（2 件）**

| 関数名 | クレート | Feature 条件 | 定義元 |
| :--- | :--- | :--- | :--- |
| `identify_ogg_bos_payload` | `dotrs-audio-codec` | `ogg` | `ogg/page.rs` |
| `parse_ogg_bos_info` | `dotrs-audio-codec` | `ogg` | `ogg/page.rs` |

---

## 1. プローブ系

### probe_ogg_header_codec

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#probe_ogg_header_codec)

```rust
#[cfg(feature = "ogg")]
pub fn probe_ogg_header_codec(header: &[u8]) -> OggStreamCodec
```

短尺の先頭バイトスライスから BOS ページ内の格納コーデック種別を判別します。27 バイト未満、先頭 4 バイトが `"OggS"` でない、または `27 + page_segments` バイト未満の場合は `OggStreamCodec::Unknown` を返します（CRC 検証は行いません）。

### probe_ogg_stream

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#probe_ogg_stream)

```rust
#[cfg(feature = "ogg")]
pub fn probe_ogg_stream(
    reader: &mut dyn CodecReadSeek,
    quota: &CodecQuota,
) -> CodecResult<OggBosInfo>
```

シーク可能な Ogg ストリームの初期 BOS ページ群を `OggDemuxer::open` で検査し、主論理ストリームの [OggBosInfo](./types/OggBosInfo.md) を返します。成否に関わらず検査後にリーダー位置を元の位置へ復帰させます。

- **主なエラー**：`CorruptHeader`（先頭 BOS 不在）、`InvalidMagic` / `ChecksumMismatch` / `QuotaExceeded`

### probe_ogg_bytes

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#probe_ogg_bytes)

```rust
#[cfg(feature = "ogg")]
pub fn probe_ogg_bytes(data: &[u8], quota: &CodecQuota) -> CodecResult<OggBosInfo>
```

バイトスライスを `SliceReader` で包み、`probe_ogg_stream` によって主 BOS 情報を検査して返します。

### probe_ogg_file

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#probe_ogg_file)

```rust
#[cfg(all(feature = "ogg", feature = "fs"))]
pub fn probe_ogg_file(path: impl AsPath, quota: &CodecQuota) -> CodecResult<OggBosInfo>
```

`dotrs::System::IO::AsPath` で指定された `.ogg` ファイルを `FileReader` で開き、主 BOS 情報を検査して返します。

### probe_ogg_bytes_with_quota

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#probe_ogg_bytes_with_quota)

```rust
#[cfg(feature = "codec-ogg")]
pub fn probe_ogg_bytes_with_quota(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<OggBosInfo, AudioError>
```

`dotrs-audio` のブリッジ関数です。`quota_to_codec_quota(quota)` を用いて `probe_ogg_bytes` を呼び出し、`CodecError` を日本語メッセージ保持のまま `AudioError` へ変換して返します。

### probe_ogg_file_with_quota

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#probe_ogg_file_with_quota)

```rust
#[cfg(all(feature = "codec-ogg", feature = "fs"))]
pub fn probe_ogg_file_with_quota(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<OggBosInfo, AudioError>
```

`dotrs-audio` のファイルブリッジ関数です。`probe_ogg_file` を `AudioQuota` 防御付きで呼び出し、エラーを `AudioError` へ変換します。

---

## 2. デマルチプレクス系

### demux_ogg_bytes

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#demux_ogg_bytes)

```rust
#[cfg(feature = "ogg")]
pub fn demux_ogg_bytes(
    data: &[u8],
    options: &OggDemuxOptions,
) -> CodecResult<(OggBosInfo, Vec<OggPacket>)>
```

インメモリ Ogg バイト列を最後までデマルチプレクスし、主 [OggBosInfo](./types/OggBosInfo.md) と全 [OggPacket](./types/OggPacket.md) の組を返します。BOS 情報が存在しない空入力などの場合は `OggBosInfo::unknown(0, OggStreamCodec::Unknown)` を返します。

### demux_ogg_file

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#demux_ogg_file)

```rust
#[cfg(all(feature = "ogg", feature = "fs"))]
pub fn demux_ogg_file(
    path: impl AsPath,
    options: &OggDemuxOptions,
) -> CodecResult<(OggBosInfo, Vec<OggPacket>)>
```

`.ogg` ファイルを `FileReader` で開き、主 BOS 情報と全パケット列を抽出します。

### demux_ogg_bytes_with_quota

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#demux_ogg_bytes_with_quota)

```rust
#[cfg(feature = "codec-ogg")]
pub fn demux_ogg_bytes_with_quota(
    data: &[u8],
    quota: &AudioQuota,
) -> Result<(OggBosInfo, Vec<OggPacket>), AudioError>
```

`OggDemuxOptions::new().with_quota(quota_to_codec_quota(quota))` を組み立てて `demux_ogg_bytes` を呼び出し、エラーを `AudioError` へ変換します。

### demux_ogg_file_with_quota

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#demux_ogg_file_with_quota)

```rust
#[cfg(all(feature = "codec-ogg", feature = "fs"))]
pub fn demux_ogg_file_with_quota(
    path: impl AsPath,
    quota: &AudioQuota,
) -> Result<(OggBosInfo, Vec<OggPacket>), AudioError>
```

`OggDemuxOptions::new().with_quota(quota_to_codec_quota(quota))` を組み立てて `demux_ogg_file` を呼び出し、エラーを `AudioError` へ変換します。

---

## 3. マルチプレクス系

### mux_ogg_bytes

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#mux_ogg_bytes)

```rust
#[cfg(feature = "ogg")]
pub fn mux_ogg_bytes(
    bos_payload: &[u8],
    header_packets: &[&[u8]],
    data_packets: &[(&[u8], i64)],
    options: &OggMuxOptions,
) -> CodecResult<Vec<u8>>
```

BOS・ヘッダパケット群・`(ペイロード, granule_position)` データパケット列をインメモリ Ogg バイト列へ一括マルチプレクスします。`header_packets` と `data_packets` がともに空の場合は `BOS | EOS` の 1 ページで確定します。出力サイズ上限には `options.quota().max_memory_encode_bytes()` が適用されます。

### write_ogg_file

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#write_ogg_file)

```rust
#[cfg(all(feature = "ogg", feature = "fs"))]
pub fn write_ogg_file(
    path: impl AsPath,
    bos_payload: &[u8],
    header_packets: &[&[u8]],
    data_packets: &[(&[u8], i64)],
    options: &OggMuxOptions,
) -> CodecResult<()>
```

BOS・ヘッダパケット群・データパケット列を `FileWriter` 経由で `.ogg` ファイルへ書き出します。`header_packets` と `data_packets` がともに空の場合は `BOS | EOS` の 1 ページで確定します。

### mux_ogg_bytes_with_options

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#mux_ogg_bytes_with_options)

```rust
#[cfg(feature = "codec-ogg")]
pub fn mux_ogg_bytes_with_options(
    bos_payload: &[u8],
    header_packets: &[&[u8]],
    data_packets: &[(&[u8], i64)],
    options: &OggMuxOptions,
) -> Result<Vec<u8>, AudioError>
```

`dotrs-audio` のブリッジ関数です。`mux_ogg_bytes` を呼び出し、エラーを `AudioError` へ変換して返します。

### write_ogg_file_with_options

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#write_ogg_file_with_options)

```rust
#[cfg(all(feature = "codec-ogg", feature = "fs"))]
pub fn write_ogg_file_with_options(
    path: impl AsPath,
    bos_payload: &[u8],
    header_packets: &[&[u8]],
    data_packets: &[(&[u8], i64)],
    options: &OggMuxOptions,
) -> Result<(), AudioError>
```

`dotrs-audio` のファイルブリッジ関数です。`write_ogg_file` を呼び出し、エラーを `AudioError` へ変換して返します。

---

## 4. BOS 識別・解析ヘルパー

### identify_ogg_bos_payload

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#identify_ogg_bos_payload)

```rust
#[cfg(feature = "ogg")]
pub fn identify_ogg_bos_payload(payload: &[u8]) -> OggStreamCodec
```

BOS パケット先頭バイト列のマジックを照合して格納コーデック種別を判別します。

| マジックバイト列 | 最小長 | 返却バリアント |
| :--- | ---: | :--- |
| `b"OpusHead"` | 8 | `OggStreamCodec::Opus` |
| `b"Speex   "` | 8 | `OggStreamCodec::Speex` |
| `b"fishead\0"` | 8 | `OggStreamCodec::Skeleton` |
| `[0x01, b'v', b'o', b'r', b'b', b'i', b's']` | 7 | `OggStreamCodec::Vorbis` |
| `[0x80, b't', b'h', b'e', b'o', b'r', b'a']` | 7 | `OggStreamCodec::Theora` |
| `[0x7F, b'F', b'L', b'A', b'C']` | 5 | `OggStreamCodec::Flac` |
| 上記以外 | 0 | `OggStreamCodec::Unknown` |

### parse_ogg_bos_info

[コード例を見る](../../examples/codec_ogg/OggProbeAndHelpers.md#parse_ogg_bos_info)

```rust
#[cfg(feature = "ogg")]
pub fn parse_ogg_bos_info(stream_serial: u32, payload: &[u8]) -> OggBosInfo
```

BOS パケットを解析し、コーデック種別および利用可能な基本ストリーム属性を [OggBosInfo](./types/OggBosInfo.md) へ抽出します。

- **Vorbis**（30 バイト以上・version `0`・framing bit `0x01`）：`codec_version`, `channels`, `sample_rate`
- **Opus**（19 バイト以上）：`codec_version`, `channels`, `pre_skip`, `input_sample_rate`, `sample_rate = Some(48_000)`, `output_gain`, `mapping_family`
- **Ogg FLAC**（51 バイト以上・version `1.0`・`fLaC`・`STREAMINFO` 長 34 バイト）：`codec_version`, `flac_header_packets`, `sample_rate`, `channels`, `bits_per_sample`, `total_samples`
- **Speex / Theora / Skeleton / Unknown**：`OggBosInfo::unknown(stream_serial, codec)` を返却

関連：[codec_opus](../codec_opus/index.md)、[codec_vorbis](../codec_vorbis/index.md)、[codec_flac](../codec_flac/index.md)
