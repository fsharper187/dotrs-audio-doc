[仕様トップ](../../index.md) > [codec_mp3](../index.md) > Mp3TagTypes ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/Mp3TagTypes.md)

# Mp3TagTypes

先頭 ID3v2 タグ群スキップ処理の結果型 `Id3v2SkipResult` および `iTunSMPB` コメントフレーム解析結果型 `ItunSmpbInfo` を定義します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/tags.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 構造体 `ItunSmpbInfo`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct ItunSmpbInfo {
    pub encoder_delay: u16,
    pub encoder_padding: u16,
    pub valid_pcm_frames: Option<u64>,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

| フィールド | 型 | 用途 |
| :--- | :--- | :--- |
| `encoder_delay` | `u16` | エンコーダ先頭遅延（サンプルフレーム数）。 |
| `encoder_padding` | `u16` | エンコーダ末尾パディング（サンプルフレーム数）。 |
| `valid_pcm_frames` | `Option<u64>` | 有効 PCM サンプルフレーム数（記載時）。 |

## 構造体 `Id3v2SkipResult`

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct Id3v2SkipResult {
    pub audio_start_offset: u64,
    pub itun_smpb: Option<ItunSmpbInfo>,
    pub tag_count: usize,
}
```

- **導出トレイト：** `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

| フィールド | 型 | 用途 |
| :--- | :--- | :--- |
| `audio_start_offset` | `u64` | ID3v2 群およびゼロパディングスキップ後の音声探索開始オフセット。 |
| `itun_smpb` | `Option<ItunSmpbInfo>` | 検出された `iTunSMPB` ギャップレス情報（未検出時は `None`）。 |
| `tag_count` | `usize` | スキップした連続 ID3v2 タグの個数。 |

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/Mp3TagTypes.md)
- [Mp3TagsAndGapless](../Mp3TagsAndGapless.md)
- [Mp3GaplessInfo](./Mp3GaplessInfo.md)
