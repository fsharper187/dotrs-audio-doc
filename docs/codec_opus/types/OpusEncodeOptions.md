[仕様トップ](../../index.md) > [codec_opus](../index.md) > OpusEncodeOptions ｜ [この型のコード例一覧へ](../../../examples/codec_opus/types/OpusEncodeOptions.md)

# OpusEncodeOptions

パケットレベル符号化オプション `OpusEncodeOptions` とコンテナレベル符号化オプション `OggOpusEncodeOptions` のリファレンスです。2 型間で `new` が衝突するため、全メソッドアンカーに `<lowercasetypename>_<method_name>` 形式を採用しています。

- **クレート／モジュール：** `dotrs_audio_codec::opus::enc_types`
- **必要な Cargo Feature：** `opus`
- **関連補助型：** [OpusEncoderEnums](./OpusEncoderEnums.md), [OpusModeEnums](./OpusModeEnums.md)

## 型 1：`OpusEncodeOptions`

`OpusPacketEncoder` および `OpusMultistreamEncoder` の設定オプションです。`Default`（`Self::new()`）を実装します。

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct OpusEncodeOptions {
    pub application: OpusApplication,
    pub mode_policy: OpusModePolicy,
    pub bitrate_mode: OpusBitrateMode,
    pub bitrate_bps: u32,
    pub max_bandwidth: Option<OpusBandwidth>,
    pub frame_duration: OpusFrameDuration,
    pub complexity: u8,
    pub enable_inband_fec: bool,
    pub packet_loss_perc: u8,
    pub enable_dtx: bool,
}
```

| 公開フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `application` | `OpusApplication` | `Audio` | 用途別プロファイル |
| `mode_policy` | `OpusModePolicy` | `Auto` | 動作モード選択ポリシー |
| `bitrate_mode` | `OpusBitrateMode` | `Cvbr` | ビットレート制御方式 |
| `bitrate_bps` | `u32` | `0` | 目標ビットレート（bps、`0` は自動既定） |
| `max_bandwidth` | `Option<OpusBandwidth>` | `None` | 最大帯域幅（`None` は自動決定） |
| `frame_duration` | `OpusFrameDuration` | `Ms20` | 1 フレーム長 |
| `complexity` | `u8` | `5` | 探索計算量（`0..=10`） |
| `enable_inband_fec` | `bool` | `false` | SILK / Hybrid In-band FEC（LBRR）有効化 |
| `packet_loss_perc` | `u8` | `0` | 想定パケット損失率（`0..=100` %） |
| `enable_dtx` | `bool` | `false` | DTX（不連続送信）有効化 |

### opusencodeoptions_new

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_new)

```rust
pub const fn new() -> Self
```

既定設定を構築します（失敗しません）。

### opusencodeoptions_with_application

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_application)

```rust
pub const fn with_application(mut self, application: OpusApplication) -> Self
```

用途プロファイルを設定します。

### opusencodeoptions_with_mode_policy

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_mode_policy)

```rust
pub const fn with_mode_policy(mut self, mode_policy: OpusModePolicy) -> Self
```

動作モード選択ポリシーを設定します。

### opusencodeoptions_with_bitrate_mode

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_bitrate_mode)

```rust
pub const fn with_bitrate_mode(mut self, bitrate_mode: OpusBitrateMode) -> Self
```

ビットレート制御方式（`Vbr` / `Cvbr` / `Cbr`）を設定します。

### opusencodeoptions_with_bitrate_bps

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_bitrate_bps)

```rust
pub const fn with_bitrate_bps(mut self, bitrate_bps: u32) -> Self
```

目標ビットレート（`6_000..=510_000` bps、`0` は自動既定）を設定します。

### opusencodeoptions_with_max_bandwidth

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_max_bandwidth)

```rust
pub const fn with_max_bandwidth(mut self, max_bandwidth: Option<OpusBandwidth>) -> Self
```

最大帯域幅を設定します。

### opusencodeoptions_with_frame_duration

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_frame_duration)

```rust
pub const fn with_frame_duration(mut self, frame_duration: OpusFrameDuration) -> Self
```

1 フレーム長を設定します。

### opusencodeoptions_with_complexity

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_complexity)

```rust
pub const fn with_complexity(mut self, complexity: u8) -> Self
```

探索計算量（`0..=10`）を設定します。

### opusencodeoptions_with_inband_fec

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_inband_fec)

```rust
pub const fn with_inband_fec(mut self, enable_inband_fec: bool) -> Self
```

In-band FEC（LBRR）の有効・無効を設定します。

### opusencodeoptions_with_packet_loss_perc

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_packet_loss_perc)

```rust
pub const fn with_packet_loss_perc(mut self, packet_loss_perc: u8) -> Self
```

想定パケット損失率（`0..=100` %）を設定します。

### opusencodeoptions_with_dtx

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_with_dtx)

```rust
pub const fn with_dtx(mut self, enable_dtx: bool) -> Self
```

DTX（不連続送信）の有効・無効を設定します。

### opusencodeoptions_resolve_bitrate_bps

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_resolve_bitrate_bps)

```rust
pub const fn resolve_bitrate_bps(&self, channels: u8) -> CodecResult<u32>
```

`complexity`（`0..=10`）・`packet_loss_perc`（`0..=100`）・`bitrate_bps`（`0` または `6_000..=510_000`）を検証し、実効ビットレート（bps）を返します。

### opusencodeoptions_recommended_pre_skip_48k

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#opusencodeoptions_recommended_pre_skip_48k)

```rust
pub const fn recommended_pre_skip_48k(&self) -> u16
```

`LowDelay` または `ForceCelt` 時は `120`（`OPUS_LOWDELAY_PRESKIP_48K`）、それ以外は `312`（`OPUS_DEFAULT_PRESKIP_48K`）を返します。

---

## 型 2：`OggOpusEncodeOptions`

`OggOpusEncoder` 用のエンコード・コンテナオプションです。`Default`（`Self::new()`）を実装します。

```rust
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct OggOpusEncodeOptions {
    pub packet_options: OpusEncodeOptions,
    pub output_gain_q8: i16,
    pub serial_number: u32,
    pub vendor: Option<String>,
    pub comments: Vec<(String, String)>,
    pub loop_start: Option<u64>,
    pub loop_length: Option<u64>,
    pub loop_end: Option<u64>,
    pub mapping_family_override: Option<u8>,
    pub max_page_payload_bytes: usize,
}
```

| 公開フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `packet_options` | `OpusEncodeOptions` | `OpusEncodeOptions::new()` | パケットエンコーダ設定 |
| `output_gain_q8` | `i16` | `0` | `OpusHead` Q7.8 出力ゲイン |
| `serial_number` | `u32` | `DEFAULT_OGG_STREAM_SERIAL` | Ogg 論理ストリームシリアル番号 |
| `vendor` | `Option<String>` | `None` | `OpusTags` ベンダ文字列（`None` 時は `OPUS_DEFAULT_VENDOR_STRING`） |
| `comments` | `Vec<(String, String)>` | 空 `Vec` | `OpusTags` ユーザーコメント一覧 |
| `loop_start` | `Option<u64>` | `None` | ループ開始フレーム（`LOOPSTART`） |
| `loop_length` | `Option<u64>` | `None` | ループ長フレーム（`LOOPLENGTH`） |
| `loop_end` | `Option<u64>` | `None` | ループ終端フレーム（`LOOPEND`） |
| `mapping_family_override` | `Option<u8>` | `None` | `mapping_family` 明示指定（`0` / `1` / `255`） |
| `max_page_payload_bytes` | `usize` | `DEFAULT_OGG_MAX_PAGE_PAYLOAD_BYTES` | Ogg 1 ページあたりの最大ペイロードバイト長 |

### oggopusencodeoptions_new

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_new)

```rust
pub const fn new() -> Self
```

既定設定を構築します（失敗しません）。

### oggopusencodeoptions_with_packet_options

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_packet_options)

```rust
pub const fn with_packet_options(mut self, packet_options: OpusEncodeOptions) -> Self
```

パケットエンコーダオプションを設定します。

### oggopusencodeoptions_with_output_gain_q8

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_output_gain_q8)

```rust
pub const fn with_output_gain_q8(mut self, output_gain_q8: i16) -> Self
```

`OpusHead` Q7.8 出力ゲインを設定します。

### oggopusencodeoptions_with_serial_number

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_serial_number)

```rust
pub const fn with_serial_number(mut self, serial_number: u32) -> Self
```

Ogg 論理ストリームシリアル番号を設定します。

### oggopusencodeoptions_with_vendor

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_vendor)

```rust
pub fn with_vendor(mut self, vendor: impl Into<String>) -> Self
```

`OpusTags` ベンダ文字列を設定します。

### oggopusencodeoptions_with_comment

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_comment)

```rust
pub fn with_comment(mut self, key: impl Into<String>, value: impl Into<String>) -> Self
```

`OpusTags` ユーザーコメント（`KEY=VALUE`）を 1 件追加します。

### oggopusencodeoptions_with_loop_start

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_loop_start)

```rust
pub const fn with_loop_start(mut self, loop_start: u64) -> Self
```

ループ開始フレーム（`LOOPSTART`、48 kHz 基準）を設定します。

### oggopusencodeoptions_with_loop_length

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_loop_length)

```rust
pub const fn with_loop_length(mut self, loop_length: u64) -> Self
```

ループ長フレーム（`LOOPLENGTH`、48 kHz 基準）を設定します。

### oggopusencodeoptions_with_loop_end

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_loop_end)

```rust
pub const fn with_loop_end(mut self, loop_end: u64) -> Self
```

ループ終端フレーム（`LOOPEND`、48 kHz 基準）を設定します。

### oggopusencodeoptions_with_mapping_family_override

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_mapping_family_override)

```rust
pub const fn with_mapping_family_override(mut self, family: u8) -> Self
```

`mapping_family`（`0` / `1` / `255`）を明示指定します。

### oggopusencodeoptions_with_max_page_payload_bytes

[コード例を見る](../../../examples/codec_opus/types/OpusEncodeOptions.md#oggopusencodeoptions_with_max_page_payload_bytes)

```rust
pub const fn with_max_page_payload_bytes(mut self, max_bytes: usize) -> Self
```

Ogg 1 ページあたりの最大ペイロード長（バイト）を設定します。
