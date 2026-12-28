[サンプル集トップ](../../index.md) > [codec_mp3](../index.md) > Mp3SideInfo ｜ [仕様リファレンスへ戻る](../../../docs/codec_mp3/types/Mp3SideInfo.md)

# Mp3SideInfo コード例

本ページは `MITNC-1.0 OR Commercial` ライセンス下で提供される Panic-Free な利用例です。

## mp3sideinfo_granule

[仕様を見る](../../../docs/codec_mp3/types/Mp3SideInfo.md#mp3sideinfo_granule)

```rust
use dotrs_audio_codec::{GranuleInfo, Mp3SideInfo};

fn first_granule_left(side_info: &Mp3SideInfo) -> Option<&GranuleInfo> {
    side_info.granule(0, 0)
}
```

## granuleinfo_zeroed

[仕様を見る](../../../docs/codec_mp3/types/Mp3SideInfo.md#granuleinfo_zeroed)

```rust
use dotrs_audio_codec::GranuleInfo;

fn empty_granule() -> GranuleInfo {
    GranuleInfo::zeroed()
}
```

## scalefactors_zeroed

[仕様を見る](../../../docs/codec_mp3/types/Mp3SideInfo.md#scalefactors_zeroed)

```rust
use dotrs_audio_codec::ScaleFactors;

fn empty_scalefactors() -> ScaleFactors {
    ScaleFactors::zeroed()
}
```

## scalefactors_clear_all

[仕様を見る](../../../docs/codec_mp3/types/Mp3SideInfo.md#scalefactors_clear_all)

```rust
use dotrs_audio_codec::ScaleFactors;

fn reset_scalefactors(sf: &mut ScaleFactors) {
    sf.clear_all();
}
```
