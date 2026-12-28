[仕様トップ](../../index.md) > [codec_smf](../index.md) > SmfLoopInfo ｜ [この型のコード例一覧へ](../../../examples/codec_smf/types/SmfLoopInfo.md)

# `SmfLoopInfo`

- クレート／公開経路：`dotrs_audio_codec::SmfLoopInfo` / `dotrs_audio::codec::SmfLoopInfo`
- Feature 条件：`dotrs-audio-codec` では `smf`（`dep:dotrs-audio-synth` を有効化）／ `dotrs-audio` では `codec-smf`（`codec`・`synth`・`dotrs-audio-codec/smf` を有効化）
- 定義元：`crates/dotrs-audio-codec/src/smf/events.rs`

SMF 内のゲーム BGM ループタグ（`CC 111` または `"loopStart"` / `"loop_start"` / `"loopEnd"` / `"loop_end"` マーカー）から抽出されたループ位置情報を保持する構造体です。

## 定義 / シグネチャ

```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub struct SmfLoopInfo {
    pub loop_start_tick: Option<u64>,
    pub loop_end_tick: Option<u64>,
    pub loop_start_frame: Option<u64>,
    pub loop_end_frame: Option<u64>,
}
```

## 関連定数・トレイト実装

- 導出トレイト：`Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## API 一覧

### has_loop

- シグネチャ：`pub const fn has_loop(&self) -> bool`
- Feature 条件：`smf`（`dotrs-audio` では `codec-smf`）
- 動作：有効なループ開始フレームが検出されたかどうか（`self.loop_start_frame.is_some()`）を返します。
- [コード例へ](../../../examples/codec_smf/types/SmfLoopInfo.md#has_loop)

## 関連リンク

- [SmfDecoder](../SmfDecoder.md)
- [SmfTimelineBuilder](../SmfTimelineBuilder.md)
- [SmfTimelineTypes](./SmfTimelineTypes.md)
