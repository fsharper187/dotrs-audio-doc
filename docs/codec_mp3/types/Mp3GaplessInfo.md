[仕様トップ](../../index.md) > [codec_mp3](../index.md) > Mp3GaplessInfo ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/Mp3GaplessInfo.md)

# Mp3GaplessInfo

MP3 のギャップレス再生情報構造体 `Mp3GaplessInfo`、VBR / メタデータヘッダ種別 `Mp3VbrHeaderKind`、およびフレーム解析結果 `VbrTagParseResult` を定義します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/tags.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 列挙型 `Mp3VbrHeaderKind`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum Mp3VbrHeaderKind {
    Info,
    None,
    Vbri,
    Xing,
}
```

## 構造体 `Mp3GaplessInfo`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct Mp3GaplessInfo {
    pub vbr_header: Mp3VbrHeaderKind,
    pub has_gapless_tag: bool,
    pub encoder_delay: u16,
    pub encoder_padding: u16,
    pub decoder_delay: u16,
    pub lead_in_trim_frames: u32,
    pub tail_trim_frames: u32,
    pub vbr_frames: Option<u32>,
    pub vbr_bytes: Option<u32>,
    pub valid_pcm_frames: Option<u64>,
}
```

## 構造体 `VbrTagParseResult`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct VbrTagParseResult {
    pub kind: Mp3VbrHeaderKind,
    pub vbr_frames: Option<u32>,
    pub vbr_bytes: Option<u32>,
    pub quality: Option<u32>,
    pub has_lame_tag: bool,
    pub encoder_delay: u16,
    pub encoder_padding: u16,
    pub toc: Option<[u8; 100]>,
}
```

## `Mp3GaplessInfo` メソッド詳細

### mp3gaplessinfo_empty

[コード例を見る](../../../examples/codec_mp3/types/Mp3GaplessInfo.md#mp3gaplessinfo_empty)

```rust
pub const fn empty() -> Self
```

`vbr_header: Mp3VbrHeaderKind::None`、`has_gapless_tag: false`、`decoder_delay: MP3_DECODER_DELAY`（`529`）、その他フィールドが `0` または `None` の既定値を返します。

### mp3gaplessinfo_compute_trim

[コード例を見る](../../../examples/codec_mp3/types/Mp3GaplessInfo.md#mp3gaplessinfo_compute_trim)

```rust
pub fn compute_trim(&mut self)
```

`decoder_delay` を `529` に設定し、`has_gapless_tag` が `true` のときに `lead_in_trim_frames = encoder_delay + 529` および `tail_trim_frames = encoder_padding.saturating_sub(529)` を再計算します。`false` のときは両トリム量を `0` にします。

### mp3gaplessinfo_effective_total_frames

[コード例を見る](../../../examples/codec_mp3/types/Mp3GaplessInfo.md#mp3gaplessinfo_effective_total_frames)

```rust
pub fn effective_total_frames(&self, raw_pcm_frames: u64, apply_trim: bool) -> u64
```

生 PCM フレーム数とトリム適用フラグから論理出力フレーム数を算出します。`apply_trim && self.has_gapless_tag` が `true` の場合、`valid_pcm_frames` が存在すれば `valid.min(max_after_lead)` を優先採用し、存在しなければ `max_after_lead.saturating_sub(tail_trim_frames)` を返します。

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/Mp3GaplessInfo.md)
- [Mp3TagsAndGapless](../Mp3TagsAndGapless.md)
- [Mp3Decoder](../Mp3Decoder.md)
- [Mp3DecodeOptions](./Mp3DecodeOptions.md)
