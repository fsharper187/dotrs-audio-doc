[仕様トップ](../index.md) > [codec_wav](./index.md) > WavEncoder ｜ [この型のコード例一覧へ](../../examples/codec_wav/WavEncoder.md)

# WavEncoder

WAV（RIFF）、RF64、`AutoRf64`（4 GiB 到達時の自動昇格）、および Sony Wave64（`.w64`）に対応するストリーミングエンコーダと、ADPCM 既定定数群です。

* **ファサード公開パス：** `dotrs_audio::codec::{WavEncoder, DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK, DEFAULT_MS_ADPCM_COEFFS, DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK}`
* **基盤クレート公開パス：** `dotrs_audio_codec::{WavEncoder, DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK, DEFAULT_MS_ADPCM_COEFFS, DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK}`
* **必要な Cargo Feature：** `dotrs-audio` は `codec-wav`、`dotrs-audio-codec` は `wav`
* **関連参照：** [AudioEncoder](../codec/AudioEncoder.md) / [CodecWriteSeek](../codec/types/CodecIoTraits.md) / [WavEncodeOptions](./WavEncodeOptions.md) / [WavContainerMode](./types/WavContainerMode.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## API リファレンス

### create

[コード例を見る](../../examples/codec_wav/WavEncoder.md#create)

```rust
pub struct WavEncoder<'a> { /* 内部フィールド非公開 */ }

impl<'a> WavEncoder<'a> {
    pub fn create(
        writer: Box<dyn CodecWriteSeek + 'a>,
        options: &WavEncodeOptions,
    ) -> CodecResult<Self>
}

impl AudioEncoder for WavEncoder<'_> { /* AudioEncoder 実装 */ }
```

* **引数：**
  * `writer: Box<dyn CodecWriteSeek + 'a>` — シーク可能な出力ストリーム（ヘッダサイズ書き戻しに必須）
  * `options: &WavEncodeOptions` — コンテナモード・符号化形式・クォータなどのエンコード設定
* **戻り値：** 予約ヘッダ書き出し済みの `WavEncoder<'a>`
* **検証・挙動詳細：**
  * 非 WAV 対応符号化を指定した場合は `UnsupportedEncoding` を返します。
  * `valid_bits == 0 || valid_bits > bits_per_sample` は `InvalidBitsPerSample` を返します。
  * `LpcmI32Le` で `valid_bits < 32` の場合、または非 ADPCM 形式で `channel_mask` を明示指定した場合は、自動で `WAVEFORMATEXTENSIBLE`（`0xFFFE`）が有効化されます。
  * `encode_silence_frames` は非圧縮 16/24/32-bit LPCM および IEEE Float で `write_zero_bytes` による高速ゼロ書き込み経路を使用します。
  * `finalize` では端数 ADPCM ブロックの無音パディング・書き出し、境界パディング整合（RIFF は 2 バイト境界、Wave64 は 8 バイト境界）、およびサイズヘッダの書き戻しを実行します。
  * `WavContainerMode::Wav` 固定モードで `u32::MAX` 到達時は `ContainerSizeOverflow` を返します。
  * `WavContainerMode::AutoRf64` では 4 GiB 到達時に先頭予約 `JUNK` 領域を `ds64` へ差し替えて RF64 へ自動昇格します。
  * 確定（`finalize`）後の書き込み・再確定呼び出しは `AlreadyFinalized` を返します。

### DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK

[コード例を見る](../../examples/codec_wav/WavEncoder.md#default_ima_adpcm_samples_per_block)

```rust
pub const DEFAULT_IMA_ADPCM_SAMPLES_PER_BLOCK: u16 = 505;
```

既定の IMA ADPCM ブロックあたりサンプルフレーム数です（1 ch 時 256 バイト、2 ch 時 512 バイト）。

### DEFAULT_MS_ADPCM_COEFFS

[コード例を見る](../../examples/codec_wav/WavEncoder.md#default_ms_adpcm_coeffs)

```rust
pub const DEFAULT_MS_ADPCM_COEFFS: [(i16, i16); 7] = [
    (256, 0),
    (512, -256),
    (0, 0),
    (192, 64),
    (240, 0),
    (460, -208),
    (392, -232),
];
```

Microsoft ADPCM 標準の 7 予測係数ペアです（`fmt ` チャンクおよびエンコーダの係数探索で使用します）。

### DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK

[コード例を見る](../../examples/codec_wav/WavEncoder.md#default_ms_adpcm_samples_per_block)

```rust
pub const DEFAULT_MS_ADPCM_SAMPLES_PER_BLOCK: u16 = 500;
```

既定の Microsoft ADPCM ブロックあたりサンプルフレーム数です（1 ch 時 256 バイト、2 ch 時 512 バイト）。
