[仕様トップ](../../index.md) > [codec_wav](../index.md) > Wave64Guids ｜ [この型のコード例一覧へ](../../../examples/codec_wav/types/Wave64Guids.md)

# Wave64Guids

Sony Wave64（`.w64`）コンテナ識別に使用する公開 16 バイト GUID 定数（2 件）です。

* **ファサード公開パス：** `dotrs_audio::codec::{GUID_W64_RIFF, GUID_W64_WAVE}`
* **基盤クレート公開パス：** `dotrs_audio_codec::{GUID_W64_RIFF, GUID_W64_WAVE}`
* **必要な Cargo Feature：** **`dotrs-audio` は `feature = "codec"` のみで常時公開**（`codec-wav` / `wav` 不要。`dotrs-audio-codec` クレートでは feature なしで常時公開）
* **主な利用先：** [probe_container](../../codec/ContainerProbe.md#probe_container) / [WavEncoder](../WavEncoder.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

> [!NOTE]
> `dotrs_audio_codec::wav::container` 内部の `GUID_W64_FMT`、`GUID_W64_FACT`、`GUID_W64_DATA`、`GUID_W64_JUNK` はファサード未再公開のため、公開定数リファレンスの対象外です。

---

## 定数定義

### GUID_W64_RIFF

```rust
pub const GUID_W64_RIFF: [u8; 16] = [
    0x72, 0x69, 0x66, 0x66, 0x2E, 0x91, 0xCF, 0x11,
    0xA5, 0xD6, 0x28, 0xDB, 0x04, 0xC1, 0x00, 0x00,
];
```

Sony Wave64 最上位 `riff` チャンク識別 GUID です。`probe_container` では先頭バイト `0..16` を照合し、`WavEncoder` の Wave64 ヘッダ先頭へ書き出されます。

### GUID_W64_WAVE

```rust
pub const GUID_W64_WAVE: [u8; 16] = [
    0x77, 0x61, 0x76, 0x65, 0xF3, 0xAC, 0xD3, 0x11,
    0x8C, 0xD1, 0x00, 0xC0, 0x4F, 0x8E, 0xDB, 0x8A,
];
```

Sony Wave64 `wave` フォーム識別 GUID です。`probe_container` ではバイト `24..40` を照合し、`WavEncoder` の Wave64 ヘッダ内へ書き出されます。
