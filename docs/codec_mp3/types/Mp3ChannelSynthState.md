[仕様トップ](../../index.md) > [codec_mp3](../index.md) > Mp3ChannelSynthState ｜ [この型のコード例一覧へ](../../../examples/codec_mp3/types/Mp3ChannelSynthState.md)

# Mp3ChannelSynthState

1 チャンネル分の MP3 ハイブリッド IMDCT オーバーラップ履歴（`prev_blck`）および 32 帯域ポリフェーズ合成フィルタバンク用 FIFO（`v_fifo`）を保持する状態構造体です。

- **再公開パス：** `dotrs_audio_codec::Mp3ChannelSynthState` / `dotrs_audio::codec::Mp3ChannelSynthState`
- **定義元：** `crates/dotrs-audio-codec/src/mp3/synth.rs`
- **必要 Feature：** `mp3`（`dotrs-audio` 経由は `codec-mp3`）
- **ライセンス：** `MITNC-1.0 OR Commercial`

## 構造体定義

```rust
pub struct Mp3ChannelSynthState {
    pub prev_blck: [[f32; 18]; 32],
    pub v_fifo: [f32; 1_024],
}
```

- **トレイト実装：** `Default`（`Self::new()` に委譲）

| フィールド | 型 | 用途 |
| :--- | :--- | :--- |
| `prev_blck` | `[[f32; 18]; 32]` | 32 サブバンド × 18 サンプルの IMDCT Overlap-Add 履歴。 |
| `v_fifo` | `[f32; 1_024]` | 32 帯域ポリフェーズ合成フィルタバンクの遅延線バッファ。 |

## メソッド詳細

### new

[コード例を見る](../../../examples/codec_mp3/types/Mp3ChannelSynthState.md#new)

```rust
pub const fn new() -> Self
```

`prev_blck` および `v_fifo` をすべて `0.0f32` で初期化した合成状態を生成します。

### reset

[コード例を見る](../../../examples/codec_mp3/types/Mp3ChannelSynthState.md#reset)

```rust
pub fn reset(&mut self)
```

`prev_blck` と `v_fifo` の全要素を `0.0f32` にゼロクリアします（シーク後のウォームアップ開始前などに使用します）。

## 関連リンク

- [コード例へ移動](../../../examples/codec_mp3/types/Mp3ChannelSynthState.md)
- [Mp3SynthAndTables](../Mp3SynthAndTables.md)
