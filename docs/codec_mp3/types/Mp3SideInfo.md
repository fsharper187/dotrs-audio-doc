[仕様トップ](../../index.md) > [codec_mp3](../index.md) > Mp3SideInfo ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/Mp3SideInfo.md)

# Mp3SideInfo

MP3 Layer III フレームのサイド情報構造体 `Mp3SideInfo`、グラニュール × チャンネル単位の情報 `GranuleInfo`、および復号済みスケールファクタ `ScaleFactors` を定義します。

- **再公開パス：** `dotrs_audio_codec::*` / `dotrs_audio::codec::*`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/side_info.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 構造体定義

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct GranuleInfo {
    pub part2_3_length: u16,
    pub big_values: u16,
    pub global_gain: u8,
    pub scalefac_compress: u16,
    pub window_switching_flag: bool,
    pub block_type: u8,
    pub mixed_block_flag: bool,
    pub table_select: [u8; 3],
    pub subblock_gain: [u8; 3],
    pub region0_count: u8,
    pub region1_count: u8,
    pub preflag: bool,
    pub scalefac_scale: bool,
    pub count1table_select: bool,
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct Mp3SideInfo {
    pub main_data_begin: u16,
    pub scfsi: [[bool; 4]; 2],
    pub granules: [[GranuleInfo; 2]; 2],
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct ScaleFactors {
    pub long: [u8; 22],
    pub short: [[u8; 3]; 13],
    pub illegal_is_long: [u8; 22],
    pub illegal_is_short: [[u8; 3]; 13],
    pub is_scale: bool,
    pub implicit_preflag: bool,
}
```

- `GranuleInfo` および `ScaleFactors` は `Default` を実装します（それぞれ `zeroed()` に委譲）。

## メソッド一覧

| アンカー | 対象型 | シグネチャ | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `mp3sideinfo_granule` | `Mp3SideInfo` | `pub fn granule(&self, gr: usize, ch: usize) -> Option<&GranuleInfo>` | 指定グラニュール・チャンネル情報の参照を返す | [例](../../../examples/codec_mp3/types/Mp3SideInfo.md#mp3sideinfo_granule) |
| `granuleinfo_zeroed` | `GranuleInfo` | `pub const fn zeroed() -> Self` | 全フィールドをゼロ / `false` 初期化 | [例](../../../examples/codec_mp3/types/Mp3SideInfo.md#granuleinfo_zeroed) |
| `scalefactors_zeroed` | `ScaleFactors` | `pub const fn zeroed() -> Self` | `long`/`short` を `0`、`illegal_is_*` を `0xFF` 初期化 | [例](../../../examples/codec_mp3/types/Mp3SideInfo.md#scalefactors_zeroed) |
| `scalefactors_clear_all` | `ScaleFactors` | `pub fn clear_all(&mut self)` | 全フィールドを `zeroed()` 相当へリセット | [例](../../../examples/codec_mp3/types/Mp3SideInfo.md#scalefactors_clear_all) |

## メソッド詳細

### mp3sideinfo_granule

[コード例を見る](../../../examples/codec_mp3/types/Mp3SideInfo.md#mp3sideinfo_granule)

```rust
pub fn granule(&self, gr: usize, ch: usize) -> Option<&GranuleInfo>
```

指定されたグラニュール番号 `gr` およびチャンネル番号 `ch` の `GranuleInfo` 参照を境界安全に取得します。

### granuleinfo_zeroed

[コード例を見る](../../../examples/codec_mp3/types/Mp3SideInfo.md#granuleinfo_zeroed)

```rust
pub const fn zeroed() -> Self
```

すべての数値フィールドを `0`、真偽値フィールドを `false` で初期化した `GranuleInfo` を返します。

### scalefactors_zeroed

[コード例を見る](../../../examples/codec_mp3/types/Mp3SideInfo.md#scalefactors_zeroed)

```rust
pub const fn zeroed() -> Self
```

`long` と `short` を `0`、`illegal_is_long` と `illegal_is_short` を `0xFF`、`is_scale` と `implicit_preflag` を `false` で初期化した `ScaleFactors` を返します。

### scalefactors_clear_all

[コード例を見る](../../../examples/codec_mp3/types/Mp3SideInfo.md#scalefactors_clear_all)

```rust
pub fn clear_all(&mut self)
```

全フィールドを `zeroed()` 相当へリセットします。MPEG-1 で `scfsi` による Long 値共有を行う場合は、Long スケールファクタを維持するため本メソッドを無条件に呼ばないよう注意してください。

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/Mp3SideInfo.md)
- [Mp3HuffmanAndRequant](../Mp3HuffmanAndRequant.md)
