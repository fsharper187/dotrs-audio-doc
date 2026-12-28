[仕様トップ](../../index.md) > [codec](../index.md) > AudioStreamInfo ｜ [この型のコード例一覧へ](../../../examples/codec/types/AudioStreamInfo.md)

# AudioStreamInfo

プローブ結果やデコーダ・エンコーダが保持するオーディオストリームのフォーマット・フレーム数メタ情報構造体です。

* **ファサード公開パス：** `dotrs_audio::codec::AudioStreamInfo`
* **基盤クレート公開パス：** `dotrs_audio_codec::AudioStreamInfo`
* **必要な Cargo Feature：** `dotrs-audio` は `codec`（`dotrs-audio-codec` は常時公開）
* **関連型：** [ContainerFormat](./ContainerFormat.md) / [WaveSampleEncoding](./WaveSampleEncoding.md)
* **ライセンス：** `MITNC-1.0 OR Commercial`

---

## 型定義・公開フィールド

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct AudioStreamInfo {
    pub container: ContainerFormat,
    pub encoding: WaveSampleEncoding,
    pub sample_rate: u32,
    pub channels: u16,
    pub bits_per_sample: u16,
    pub valid_bits_per_sample: u16,
    pub channel_mask: u32,
    pub block_align: u32,
    pub samples_per_block: u32,
    pub total_frames: Option<u64>,
    pub data_byte_len: u64,
    pub is_extensible: bool,
}
```

| # | フィールド | 型 | 意味 |
| ---: | :--- | :--- | :--- |
| 1 | `container` | `ContainerFormat` | コンテナ形式識別子 |
| 2 | `encoding` | `WaveSampleEncoding` | サンプル符号化形式 |
| 3 | `sample_rate` | `u32` | サンプルレート（Hz） |
| 4 | `channels` | `u16` | チャンネル数 |
| 5 | `bits_per_sample` | `u16` | 1 サンプルあたり格納ビット深度 |
| 6 | `valid_bits_per_sample` | `u16` | 有効ビット深度（`WAVEFORMATEXTENSIBLE` など） |
| 7 | `channel_mask` | `u32` | スピーカー配置ビットマスク |
| 8 | `block_align` | `u32` | 1 フレーム（または ADPCM 1 ブロック）のバイト長 |
| 9 | `samples_per_block` | `u32` | 1 ブロックあたりサンプルフレーム数（非 ADPCM は通常 `1`） |
| 10 | `total_frames` | `Option<u64>` | 総フレーム数（不明時は `None`） |
| 11 | `data_byte_len` | `u64` | 音声データ部のバイト長 |
| 12 | `is_extensible` | `bool` | `WAVEFORMATEXTENSIBLE`（`0xFFFE`）ヘッダ有無 |

---

## 関連関数

### default_channel_mask

```rust
pub const fn default_channel_mask(channels: u16) -> u32
```

チャンネル数に応じた既定のスピーカー配置ビットマスクを返します。

| `channels` | 戻り値 |
| ---: | :--- |
| `1` | `0x0000_0004` |
| `2` | `0x0000_0003` |
| `3` | `0x0000_0007` |
| `4` | `0x0000_0033` |
| `5` | `0x0000_0037` |
| `6` | `0x0000_003F` |
| `7` | `0x0000_013F` |
| `8` | `0x0000_063F` |
| その他 | `0` |
